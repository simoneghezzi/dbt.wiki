### dbt notes

dbt is often associated with Snowflake and I decided to study both together.  
It's a tool that allows analytics teams to perform data transformations, in SQL, in the (cloud) data warehouse.  
I like the idea of exploring a modern tool to perform that task, since in my 25 years of data analytics I have always missed a tool that allowed me to create my own data pipelines. I'm figuring out that this tool will not solve my problem, as it essentially does what data engineers normally do, and have access to do.  
However, the semantic layer (we'll see it later) seems like a cool idea worth exploring.  
  
So what does dbt do?  
As mentioned, it allows SQL data transformation within the DWH (see the T in ELT or in ETLT).  
It does so by connecting to cloud datawarehouses (i.e. the big 4, Snowflake, BigQuery, Redshift, Synapse, and others) and using it to store data and execute transformations.  
dbt also connects to GitHib/GitLab, where the code is saved and versioned.  
**So data sits in the data warehouse and code sits in git.** dbt sits in-between, offers a coding UI, similar to vscode / github / gitlab.  
It organizes sql files into **models** and models into **projects**.  
  
**A model is essentially the sql code to define a table or a view**.  
  
The last thing worth mentioning in the core functionalities of dbt, is the junja piece:  
**Jinja behaves similarly to Python's f-strings, allowing you dynamic components in an SQL code.**  
  
i.e. `SELECT * FROM {{ ref('my_table')}}`  
  
### Semantic Layer  
This was not in the original dbt product, but I find this innovation maybe the most interesting: dbt is working to build a semantic layer, that essentially allows you to create data models, metrics (= define KPIs) through .yaml files.  
A data model is essentially a table, from which a user can play like in Tableau or in Excel pivot tables.  
i.e. in the .yaml file, you configure the instructions to calculate revenues, or monthly active users. you then connect the dbt semantic layer to Excel, Tableau, Power BI or others, and the end user can slice and dice data independently, or a data analyst can build a new analysis, that will have revenues or active users consistent with the official definition and the official numbers.  
This is a big deal, as I've seen many good analyses fail just because some misalignment with the official definition caused mistrust in the whole work.  




   