# 1. Load Libraries
library(tidyverse)
library(lubridate)
library(cluster)
library(factoextra)

# 2. Load the Data
# Make sure your working directory is set to where the CSVs are saved
orders <- read.csv("orders.csv")
order_items <- read.csv("order_items.csv")

# 3. Join the Tables
# We match them using the 'order_id' column that exists in both files
# Note: Check your exact column names. They might be 'order_id' and 'user_id'
df <- orders %>%
  inner_join(order_items, by = "order_id")


# --- 1. CLEAN THE DATA (Corrected Date parsing) ---
df_clean <- df %>%
  # parse_date_time automatically guesses the date format!
  mutate(order_time = parse_date_time(order_time, orders = c("ymd HMS", "ymd", "mdy HMS", "mdy", "dmy HMS", "dmy"))) %>% 
  # Remove missing user IDs
  filter(!is.na(customer_id))

# --- 2. CALCULATE RFM METRICS ---
# Set a snapshot date (one day after the very last transaction)
snapshot_date <- max(df_clean$order_time, na.rm = TRUE) + days(1)

# Compress the dataset
rfm_data <- df_clean %>%
  group_by(customer_id) %>%
  summarise(
    Recency = as.numeric(difftime(snapshot_date, max(order_time), units = "days")),
    Frequency = n_distinct(order_id),
    Monetary = sum(line_total_usd, na.rm = TRUE)
  ) %>%
  filter(Monetary > 0) # Remove anyone who spent $0

print("RFM Calculation Successful! Here is the preview:")
head(rfm_data)


# --- 3. K-MEANS CLUSTERING ---

# 1. Scale the RFM metrics (Crucial for Machine Learning!)
# We only scale columns 2, 3, and 4 (Recency, Frequency, Monetary)
rfm_scaled <- scale(rfm_data[, c("Recency", "Frequency", "Monetary")])

# 2. Determine Optimal Clusters (The Elbow Method)
# This will plot a graph in your 'Plots' pane. We usually look for the "bend".
print("Generating Elbow Plot...")
fviz_nbclust(rfm_scaled, kmeans, method = "wss") +
  labs(title = "Elbow Method for Optimal K",
       subtitle = "Looking for the 'bend' in the curve")

# 3. Run K-Means with 4 Clusters (Standard for RFM analysis)
set.seed(123) # This ensures you get the exact same results every time you run it
km_res <- kmeans(rfm_scaled, centers = 4, nstart = 25)

# 4. Attach the Cluster assignments back to our customer data
rfm_data$Cluster <- as.factor(km_res$cluster)

# 5. Profile the clusters to understand who is in them
cluster_summary <- rfm_data %>%
  group_by(Cluster) %>%
  summarise(
    Customer_Count = n(),
    Avg_Recency = round(mean(Recency), 0),
    Avg_Frequency = round(mean(Frequency), 1),
    Avg_Monetary = round(mean(Monetary), 2)
  ) %>%
  arrange(desc(Avg_Monetary)) # Sort by highest spenders first

print("Clustering Complete! Here is the profile of each segment:")
print(cluster_summary)


# 1. Load the extra library needed for formatting money ($)
library(scales)

# 2. FIX: Add the missing 'Segment' column
rfm_data <- rfm_data %>%
  mutate(Segment = case_when(
    Cluster == "1" ~ "Champions",
    Cluster == "3" ~ "Loyalists",
    Cluster == "2" ~ "Promising / Low Value",
    Cluster == "4" ~ "Lost Customers"
  ))

print("Segment column added successfully! Now saving images to your folder...")

# 3. PLOT 1: ELBOW METHOD (Saving directly to file)
png("1_Elbow_Method.png", width = 800, height = 600, res = 100)
elbow_plot <- fviz_nbclust(rfm_scaled, kmeans, method = "wss") +
  labs(title = "Elbow Method for Optimal K",
       subtitle = "Minimizing Within-Cluster Sum of Squares (WSS)",
       x = "Number of Clusters (K)", y = "Total WSS") +
  theme_minimal(base_size = 14) +
  theme(plot.title = element_text(face = "bold", color = "#2C3E50"))
print(elbow_plot)
dev.off() # This closes the file and saves it

# 4. PLOT 2: SCATTER PLOT (Saving directly to file)
png("2_Segment_Scatter.png", width = 800, height = 600, res = 100)
scatter_plot <- ggplot(rfm_data, aes(x = Frequency, y = Monetary, color = Segment)) +
  geom_point(alpha = 0.7, size = 3) +
  scale_y_log10(labels = scales::dollar_format()) + 
  scale_x_log10() +
  scale_color_manual(values = c("Champions" = "#27AE60", 
                                "Loyalists" = "#2980B9", 
                                "Promising / Low Value" = "#F39C12", 
                                "Lost Customers" = "#E74C3C")) +
  labs(title = "Customer Segmentation: Spend vs. Frequency",
       subtitle = "K-Means Clustering of E-commerce Transactions",
       x = "Number of Purchases (Log Scale)", y = "Total Spent (Log Scale)") +
  theme_minimal(base_size = 14) +
  theme(plot.title = element_text(face = "bold"),
        legend.position = "bottom", legend.title = element_blank())
print(scatter_plot)
dev.off()

# 5. PLOT 3: BAR CHART (Saving directly to file)
png("3_Segment_BarChart.png", width = 800, height = 600, res = 100)
segment_summary <- rfm_data %>% group_by(Segment) %>% summarise(Customer_Count = n())

bar_plot <- ggplot(segment_summary, aes(x = reorder(Segment, -Customer_Count), y = Customer_Count, fill = Segment)) +
  geom_bar(stat = "identity", color = "black", alpha = 0.8) +
  geom_text(aes(label = Customer_Count), vjust = -0.5, fontface = "bold", size = 5) +
  scale_fill_manual(values = c("Champions" = "#27AE60", 
                               "Loyalists" = "#2980B9", 
                               "Promising / Low Value" = "#F39C12", 
                               "Lost Customers" = "#E74C3C")) +
  labs(title = "Customer Distribution by Segment",
       subtitle = "Identifying where the majority of the user base sits",
       x = "Customer Segment", y = "Number of Customers") +
  theme_minimal(base_size = 14) +
  theme(plot.title = element_text(face = "bold"),
        legend.position = "none", panel.grid.major.x = element_blank())
print(bar_plot)
dev.off()


# --- 4. COHORT RETENTION ANALYSIS ---

# 1. Find the First Purchase Month (Acquisition Month) for each customer
cohort_data <- df_clean %>%
  group_by(customer_id) %>%
  mutate(CohortMonth = floor_date(min(order_time), "month")) %>%
  ungroup() %>%
  mutate(OrderMonth = floor_date(order_time, "month"))

# 2. Calculate the Month Index (How many months have passed since first purchase)
cohort_data <- cohort_data %>%
  mutate(MonthIndex = interval(CohortMonth, OrderMonth) %/% months(1))

# 3. Create the Retention Table (Count active users per cohort per month)
cohort_counts <- cohort_data %>%
  group_by(CohortMonth, MonthIndex) %>%
  summarise(ActiveUsers = n_distinct(customer_id), .groups = 'drop')

# 4. Calculate Retention Percentage (%)
# Find out how many people started in Month 0
cohort_sizes <- cohort_counts %>%
  filter(MonthIndex == 0) %>%
  select(CohortMonth, CohortSize = ActiveUsers)

# Calculate the percentage of people who returned
retention_table <- cohort_counts %>%
  left_join(cohort_sizes, by = "CohortMonth") %>%
  mutate(RetentionPct = round((ActiveUsers / CohortSize) * 100, 1)) %>%
  # Filter out Month 0 (which is always 100%) to make the heatmap look better
  filter(MonthIndex > 0)


# --- PLOT 4: COHORT RETENTION HEATMAP (Saving directly to file) ---
print("Generating and saving Cohort Heatmap for LinkedIn...")

png("4_Cohort_Retention_Heatmap.png", width = 1000, height = 700, res = 100)

heatmap_plot <- ggplot(retention_table, aes(x = factor(MonthIndex), y = as.factor(as.Date(CohortMonth)), fill = RetentionPct)) +
  geom_tile(color = "white", linewidth = 0.5) +
  geom_text(aes(label = paste0(RetentionPct, "%")), color = "white", size = 4, fontface = "bold") +
  # Use a professional dark blue gradient for the heatmap
  scale_fill_gradient(low = "#85C1E9", high = "#1B4F72", na.value = "white") +
  labs(title = "Customer Cohort Retention Heatmap",
       subtitle = "Percentage of customers returning in subsequent months",
       x = "Months Since First Purchase",
       y = "Cohort (Month of First Purchase)",
       fill = "Retention %") +
  theme_minimal(base_size = 14) +
  theme(plot.title = element_text(face = "bold", color = "#2C3E50"),
        axis.text.y = element_text(size = 10),
        panel.grid = element_blank()) # Removes gridlines for a cleaner look

print(heatmap_plot)
dev.off()


# --- 5. EXPORT DATA FOR POWER BI ---
print("Exporting final datasets to CSV...")
write.csv(rfm_data, "RFM_Segmented_Customers.csv", row.names = FALSE)
write.csv(retention_table, "Cohort_Retention_Data.csv", row.names = FALSE)

print("SUCCESS! R Analysis is 100% complete.")
