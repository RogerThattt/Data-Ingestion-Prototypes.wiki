Problem: Ingest real-time sensor data from Kafka or Event Hubs, process it in near-real-time, and trigger alerts if anomalies are detected.

Solution Approach:

Streaming Ingestion: Set up a structured streaming read from Kafka (or Event Hubs).

Data Processing and Anomaly Detection: Parse the JSON and calculate the temperature mean. Trigger alerts if any temperature reading exceeds a threshold.

Fault Tolerance: Leverage Databricks’ automatic checkpointing to ensure that the pipeline can resume in case of failure.
