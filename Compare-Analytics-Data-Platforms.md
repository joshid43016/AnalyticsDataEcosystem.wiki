There is a plethora of data platforms today and new are coming. Making a decision on what works is difficult is dependent on individual situations as each platform has differentiators. The table below is to assist with this decision making. 

Integration with object data is key component and NO longer a differentiator. Also keeping data on AWS S3 is NOT a sufficient solution for data platform (immutable data store, concurrent workload, optimal file size). While AWS Athena is great tool for interactive queries, it is NOT a data platform solution and I understand, this space is changing with introduction of AWS Lake formation which is still at its infancy. 

NI - No information 

|Description |Teradata | AWS | Snowflake | Databricks |
| --- | ----------- |-----| ---| ---| 
| | Vantage  | RedShift  | Snowflake | Delta |
|Cost | Predictable & tunable | Predictable & tunable| Variable & less tunable |  Variable & less tunable |
|Query Response time Performance | Indexes | Indexes | Increase cluster size |  Increase cluster size |
|Workload management | mature TASM | WLM | Isolate workload | NI | 
