# Welcome to the AnalyticsDataEcosystem wiki!

In the modern analytics software stack, object store is the standard and we have multiple compute engines to process the data. Ability to streamline the data pipeline is important and we should lean towards reducing data movements. Illustration below shows how the data flows from data producers (transactional systems) to consumers for insights using analytics. 

![](https://github.com/joshid43016/AnalyticsDataEcosystem/blob/main/DataPipeLine.jpg)

This is a complicated domain with multiple technology stacks. Our success depends on how well we simplify these steps in each one of these steps. I plan to share my thoughts and ideas on many of these technologies and document best practices that have survived test of time. 

Data Collection or acquisition covers following topics 
- [ ] Will source systems push the data or do we have to pull it 
- [ ]How long do we have to retain this data in staging 
- [ ]Who will need access to this data 
- [ ]Will we have privileged service accounts to manage the acquisition process 

Analytics Data store has couple of options. Object data store is a necessary component in any modern analytics stack  
* [Snowflake](https://github.com/Joshiwdeepak/snowflake/wiki)
* [Teradata](https://github.com/Joshiwdeepak/teradata/wiki)

Process/Analyze step involve steps in data integration (cleanse, standardize - layout and values, conform/harmonize, metric derivation)  


In the Consume step, we look at Business Intelligence tools  
