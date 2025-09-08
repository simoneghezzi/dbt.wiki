The semantic layer is an abstraction sitting on top of the data warehouse. It allows to centrally define metric logic and make it available to any analytical tool connected to dbt.  
The cool part is that it allows to give instructions on how to join tables, so that from excel or tableau, you can query in a simple way and with no sql, not just a single table, but a set of tables for example.  

A semantic model is made of 3 components:  
- entities = business things, like customers, orders, etc.   
- dimensions =   
- measures =   

Moreover, a semantic model:  
- has a 1:1 relationship with a dbt model, so one table  
- has 0 or 1 primary entity = primary key  
- can have 0 or more foreign entities = foreign keys to other entities  
  