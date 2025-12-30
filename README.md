# ELK-Kibana

This repository contains data and configuration files for setting up a web analytics dashboard in Kibana using the ELK stack.

## Files:

- `export.ndjson`: This file contains saved Kibana objects (dashboards, visualizations, index patterns, etc.) that can be imported directly into Kibana.
- `Web Analytic_Dataset.csv`: This CSV file contains the raw web analytics data that can be ingested into Elasticsearch.

## How to use in Kibana ELK:

### 1. Import Web Analytic_Dataset.csv into Elasticsearch:

You can use a tool like Logstash, Filebeat, or Kibana's Data Visualizer to import the `Web Analytic_Dataset.csv` into Elasticsearch.

**Using Kibana's File Data Visualizer:**
   a. Open Kibana and navigate to "Machine Learning" -> "Data Visualizer".
   b. Upload the `Web Analytic_Dataset.csv` file.
   c. Kibana will analyze the file and suggest an index pattern and mappings. Review and import the data. Make sure to note down the index name created (e.g., `web_analytics-*`).

### 2. Import Kibana Objects (export.ndjson):

   a. In Kibana, go to "Stack Management" -> "Saved Objects".
   b. Click on "Import" and select the `export.ndjson` file.
   c. When prompted, ensure to re-map the index patterns if necessary to match the index name you created in step 1 (e.g., `web_analytics-*`).

### 3. Explore the Dashboard:

   Once both files are imported, you should be able to see the pre-configured dashboards and visualizations in Kibana based on your `web_analytics` data.
