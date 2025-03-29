Welcome to the Data-Ingestion-Prototypes wiki!


Data Split in a Petabyte-Scale Application
Streaming Data:

Approximate Proportion: 30% to 50%

Description: In petabyte-scale applications, streaming data tends to be highly dynamic and time-sensitive. Industries like IoT (Internet of Things), finance (for real-time transactions), e-commerce (real-time user activity), and social media generate massive volumes of streaming data that need to be processed in real time. This data typically includes logs, real-time sensor data, or live transaction feeds.

Examples:

Sensor data from manufacturing machines.

Clickstream data from user activity on e-commerce sites.

Stock market transactions.

Real-time log data from applications.

Batch Data:

Approximate Proportion: 20% to 40%

Description: Batch processing is used for large historical datasets or large, periodic data loads. These are typically scheduled, such as nightly ETL (Extract, Transform, Load) processes, and are not as time-sensitive as streaming data. Batch data is often ingested from sources like data lakes, relational databases, or file systems.

Examples:

Daily sales data dumps.

Monthly financial reports.

Backup data from legacy systems.

Semi-Structured Data:

Approximate Proportion: 10% to 30%

Description: Semi-structured data is increasingly prevalent in petabyte-scale systems due to the variety of formats like JSON, XML, or Avro. It is highly flexible, allowing for schema-less or semi-schema-less structures that can evolve over time. This data is typically ingested from logs, APIs, and various other sources.

Examples:

JSON payloads from web services.

Log files from cloud applications.

Sensor data in JSON format.

Customer or product metadata from NoSQL databases.
