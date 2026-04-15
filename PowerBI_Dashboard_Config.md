# Power BI Dashboard Configuration for Chatbot Dataset

## Overview
This configuration file outlines the setup for a comprehensive Power BI dashboard using the Chatbot dataset found in the `swatiabhatt-blip/Chatbot-DATASET` repository.

## Visualization Specifications
1. **Main Dashboard Page**
   - **Title**: Chatbot Dashboard
   - **Layout**: 4 tiles in a 2x2 grid
   
   ### Tile 1: Total Chats
   - **Type**: Card
   - **Data Source**: Count of all chat entries
   - **Color**: Blue

   ### Tile 2: User Engagement
   - **Type**: Line Chart
   - **Data Source**: Number of chats over time
   - **X-axis**: Date
   - **Y-axis**: Number of Chats
   - **Line Color**: Green

   ### Tile 3: Satisfaction Score
   - **Type**: Gauge
   - **Data Source**: Average satisfaction score from responses
   - **Range**: 0 to 100
   - **Color**: Red

   ### Tile 4: Common Queries
   - **Type**: Bar Chart
   - **Data Source**: Top N common queries
   - **X-axis**: Queries
   - **Y-axis**: Frequency
   - **Bar Color**: Orange

2. **Detail Page**
   - **Title**: Detailed Chat Analysis
   - **Layout**: Single page with filters
   - **Filter Options**: Date Range, User IDs, Query Types
   
   ### Visualization Elements
   - **Table**: Detailed chat logs with filters applied
   - **Pie Chart**: Distribution of user query types
   
## Page Layouts
- **Page 1**: Main Dashboard
  - Position tiles as follows:
    - Tile 1 (Total Chats) - Top-left
    - Tile 2 (User Engagement) - Top-right
    - Tile 3 (Satisfaction Score) - Bottom-left
    - Tile 4 (Common Queries) - Bottom-right

- **Page 2**: Detailed Chat Analysis
  - Include filters at the top of the page
  - Display the detailed chat log below filters

## Setup Instructions
1. **Data Import**:
   - Connect Power BI to the [Chatbot-DATASET](https://github.com/swatiabhatt-blip/Chatbot-DATASET) repository.
   - Use the appropriate dataset for your dashboard.

2. **Create the Main Dashboard Page**:
   - Add a new report in Power BI.
   - Configure the layout as specified.
   - Set up each visualization based on the specifications.

3. **Create the Detail Analysis Page**:
   - Add a new page and configure the layout.
   - Set up the filters and detailed visualizations accordingly.

4. **Final Touches**:
   - Review each visualization and ensure data connections are correct.
   - Apply themes and formatting preferences.

## Conclusion
This Power BI dashboard configuration provides a comprehensive analysis of the chatbot dataset, allowing for insightful visualizations and engaging data exploration.