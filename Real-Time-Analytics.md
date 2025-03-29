5. Real-Time Analytics
Problem: Implement real-time aggregation for temperature data and visualize it in a dashboard.

Solution Approach:

Real-Time Aggregation: Use Spark Structured Streaming to aggregate data by region and calculate the average temperature.

python
Copy
region_avg_temp_df = processed_df.groupBy("region").agg({"temperature": "avg"}).withColumnRenamed("avg(temperature)", "avg_temperature")

region_avg_temp_df.writeStream.outputMode("complete").format("delta").option("checkpointLocation", "/mnt/checkpoints/region_avg_temp").start("/mnt/delta/region_avg_temp")
Dashboard: Integrate Databricks SQL Analytics with a visualization tool like Power BI or Tableau to show real-time averages per region.