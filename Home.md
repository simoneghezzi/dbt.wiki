### dbt notes

dbt is a self-service data engineering tool for data analysts/ data scientists.
It works with cloud data warehouses, so now that I've explored Snowflake, it seems the logical next step.

It's a tool that allows analytics teams to perform data transformations, **in SQL or Python**, in the (cloud) data warehouse.  
I like the idea of exploring a modern tool to perform that task, since in my 25 years of data analytics I have always missed a tool that allowed me to create my own data pipelines. I'm figuring out that this tool will not solve my problem, as it essentially does what data engineers normally do, and have access to do.  
However, the semantic layer (we'll see it later) seems like a cool idea worth exploring.  
  
  ###

  ### Certification and Courses:  
  - [dbt certified developer](https://learn.getdbt.com/learning-paths/dbt-certified-developer)  
  
Courses:  
  - [dbt fundamentals](https://learn.getdbt.com/courses/dbt-fundamentals)  
  - [semantic layer](https://learn.getdbt.com/learn/course/semantic-layer/)  
  - [Jinja macros and packages](https://learn.getdbt.com/learn/course/jinja-macros-and-packages/welcome-5min/welcome) 
  - [Materialization fundamentals](https://learn.getdbt.com/courses/materializations-fundamentals)
  - Advanced
  - Exposure
  - Snapshot 
  - [Analyses and seeds](https://learn.getdbt.com/courses/analyses-and-seeds)
  - [Refactoring SQL for modularity](https://learn.getdbt.com/courses/refactoring-sql-for-modularity)
  
  
### So what does dbt do?  
As mentioned, it allows SQL data transformation within the DWH (see the T in ELT or in ETLT).  
It does so by connecting to cloud datawarehouses (i.e. the big 4, Snowflake, BigQuery, Redshift, Synapse, and others), or to cloud storage (S3, etc.) and using it to store data and execute transformations.  
dbt also connects to GitHub/GitLab, where the code is saved and versioned.  
**So data sits in the data warehouse or cloud storage, and code sits in git.** dbt sits in-between, offers a coding UI, similar to vscode / github / gitlab.  
It organizes sql files into **models** and models into **projects**.  
  
**A model is essentially the sql code to define a table or a view**.  
  
The last thing worth mentioning in the core functionalities of dbt, is the jinja piece:  
**Jinja behaves similarly to Python's f-strings, allowing you dynamic components in an SQL code.**  
  
i.e.  
- `SELECT * FROM {{ ref('my_model')}}`  
- `SELECT * FROM {{ source('my_source', 'my_table')}}`  
  
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/f0062aa7-787a-4f86-97b9-478ddfb17f9b" />
 
    
These *ref* and *source* functions also allow to keep track of **lineage**, as well as make my code portable, since if someone else will run it, *ref* will take their account name, database name, etc. while *source* allows you, if database, schema or table names change, to change it only in one place in a YAML file.
  
<img width="480" height="270" alt="image" src="https://github.com/user-attachments/assets/2b6c3aad-308a-4449-a725-2a435423725c" />


  
### Semantic Layer  
By definition, dbt uses YAML to configure a bunch of stuff, including metadata. A full semantic layer seems like the logical next step.  
dbt is working to build a semantic layer, that essentially allows you to create data models (=multi-table datasets that can be queried by the end user i.e. in Tableau), metrics (= define KPIs) through .yaml files.  
i.e. in the .yaml file, you configure the instructions to calculate revenues, or monthly active users. you then connect the dbt semantic layer to Excel, Tableau, Power BI or others, and the end user can slice and dice data independently, or a data analyst can build a new analysis, that will have revenues or active users consistent with the official definition and the official numbers.  
This is a big deal, as I've seen many good analyses fail just because some misalignment with the official definition caused mistrust in the whole work.  

### Under the hood: data warehouse 
Essentially dbt is designed to generate views and tables in the cloud datawarehouse in a simple way for the user.  
By default, it will create a database called analytics, a schema that will be some sort of name of your account, and inside that, each model name will be the name of the view or table. By default, dbt creates views, but you can create tables by changing the settings, typically you change the dbt_project.yaml file, as in the example below:  
  
<img width="432" height="187" alt="image" src="https://github.com/user-attachments/assets/b2caa93c-0e22-420c-8fdc-43579445c081" />  
  
so in your dbt project, if you run the command `dbt run --select <your_model.sql>` or `dbt run -m <your_model.sql>`, it will actually create a view in Snowflake.  
In case you want to materialize a model and all its downstream models: `dbt run --select dim_customers+`  
  
Note how this fits in the whole data warehouse structure: it is a datamart *Analytics*, with one schema per analyst, and no ETL needed (at least if you only use views): these tables are not refreshed every night as part of the official ETL process, but can be processed later or optionally run after the official ETL has completed. So this can stay out of the ETL issues that cause the process to fail or give errors.  
  

### Under the hood: git  
  
In git, you can choose to host it on dbt or on github/gitlab.  
It starts from the main branch, and if you want to make changes, it requires you to create a new branch. Once your branch is ready, you can merge to main and then deployed.  
  
### Tips and Tricks  
- In the file (SQL or YAML) if you type __ (2 times underscore) you can access a bunch of shortcuts
- use dbt documentation by searching *dbt docs <your topic>* on google to access it. i.e. *dbt docs sources* withh give you documentation pages about sources.
- YAML files are easy to read for a human, but not easy to write, because of strict indentation + key-value pair rules. Send to chatgpt for easy corrections.

### Best practices  
When you acquire data to the data warehouse (or from the data warehouse to dbt):
- you first want to build **stage tables**, which are:
  - 1:1 with the source table
  - have minimal transformation, i.e. change feet to meters, rename columns, change data format, but no more than that
  - these should normally be materialized as **views**
- then you have **intermediate tables**, which you want to hide from end users; here is where the bulk of the logic is; no indication from the course, but I would say, also **views**.
- finally, you have the **end table** (typically **fact or dimension**), which will be shared with the end user. these could be **tables**, as much smaller data, and the user gets a nice experience since results come back very fast.  
  
<img width="220" height="130" alt="image" src="https://github.com/user-attachments/assets/0ef9b358-71d7-4240-9dd2-dd4ad8229f60" />
  

### Naming convention and Data Model Layers in dbt
- **Sources (`src`)**
  Refer to the raw table data that have been built in the warehouse through a loading process.  
  This is a **YAML file** (not a SQL file like all other cases below) as it declares where the source tables are (database, schema, table names).
- **Staging (`stg`)**
  Models that are built directly on top of sources.  
  - One-to-one relationship with source tables  
  - Used for very light transformations to shape the data  
  - Clean and standardize data before downstream transformations  
  - *Typically materialized as views*
- **Intermediate (`int`)**  
  Models that exist between final fact and dimension tables.  
  - Should be built on staging models (not directly on sources)  
- **Fact (`fct`)**  
- **Dimension (`dim`)**  
  These are the final tables or also the tables that represent Lego blocks that you or someone else can re-use, similar to code snippets.  
  
Also, it is best practice to organize models into folders:
- `staging` or `bronze` for staging files
- `intermediate` or `silver`
- `marts` or `gold` for fact and dimension tables


### Sources ([docs](https://docs.getdbt.com/docs/build/sources))  
  
In the same way that one wants to encapsulate the models' names using the *ref* function, we also want the same with source tables, i.e. those tables that we take as an input from the data warehouse. So in case the database, schema or table name gets changed, we only need to change the reference once. We do that using the **source function**.   
One side effect of this practice, is that **dbt can read the YAML file and create a lineage of your data**, which would not be possible otherwise (i.e. because dbt cannot read SQL code well enough).  
Sources are defined in a YAML file, which is usually in the staging folder. It is best practice to put an underscore before the same, so the file appears at the top of all other models, and to start with *src*: i.e. `_src_jaffle_shop.yaml`  

<img width="310" height="340" alt="image" src="https://github.com/user-attachments/assets/6c88cc98-b920-4b73-8b9a-c26d143e5b17" />  
  
For small projects, you can write the YAML file manually, but for most projects this would not be realistic. There are packages that help automating this job:
- Go to [hub.getdbt.com](https://hub.getdbt.com) and find a package called **codegen**
- Create a packages.yml file in your project and populate it with the text provided
- Run the install command provided (`dbt deps` in this case)
- you now can use several commands indicated in the package page, i.e. `{{ codegen.generate_source(schema_name= 'jaffle_shop', database_name= 'raw') }}`
- Click *Compile*, it will generate the YAML text that you can then copy to the YAML _src file of your project.   
  
From the source files, you can click on the `Generate model` buttons, which will automatically generate the staging files with the same charachteristics as those that we have created in the previous exercises. The only thing to add is the transformations that might be needed.


You can also configure checks for the **freshness** of your data sources, assuming they contain a column like "created_at" or similar, telling when the table or column was last updated.  
  
### Tests  
You can run tests on your **models** and also on your **sources**.  
dbt has 2 types of tests, that you can call by running command `dbt test`:  
- **Generic tests**: 4 built-in, broad usage, can be mentioned in the YAML file:
  - `unique`
  - `not_null`
  - `accepted_values`: list of accepted discrete values, i.e. "cash", "credit card" etc.
  - `relationships`: checks referential integrity = checks if values in a column have corresponding value in corresponding dim table
  
These tests can be configured by adding a YAML file in the folder where my models sit. Remember to always name such YAML files with an underscore first, in order to be easily found: i.e. *_stg_jaffle_shop.yml*  
  
<img width="443" height="400" alt="image" src="https://github.com/user-attachments/assets/199f6f6e-8837-4afd-a36b-e3c3f974b3af" />
  
dbt recommends to have unique and not_null for all primary keys.  
  
- **Singular**: 
  - can be written in a separate sql file saved in the tests folder, or taken from package [dbt_utils](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/) and [dbt_expectations](https://hub.getdbt.com/metaplane/dbt_expectations/latest/). i.e. validate phone numbers or emails.  
  - The way to write a test is to find rows that *violate*  your test. if the test query returns any row, the test fails.
  - Course *Advanced testing with Junja and macros* covers this topic.

dbt commands:  

- Execute `dbt test` to run all generic and singular tests in your project
- Execute i.e. `dbt test --select assert_positive_total_for_payments' to run only tests related to a single model or test file
- Execute `dbt test --select test_type:generic` to run only generic tests in your project
- Execute `dbt test --select test_type:singular` to run only singular tests in your project
- Execute `dbt test --select source:*` to run tests on your sources

So we know that  
- `dbt run` creates the models  
- `dbt test` tests them  
  
but we want to test each step before building the whole pipeline.  
- `dbt build` does exactly that: it test sources, then runs the first step, i.e. staging, test it, then the second step, test it, etc.  
It also does `dbt seed` and `dbt snapshot`, which we'll see later.  
  
`dbt build` = `dbt run` + `dbt test`  
  
As a conclusion, tests, like sources, are defined through dedicated YAML files. In these same YAML files, we will also write the documentation of our project.  
  
### Documentation  
  
- We saw how dbt builds a lineage DAG based on `{{ ref() }}` and `{{ source () }}` macros
- You can also add descriptions in your YAML files, at 3 levels:
  - model description, i.e. purpose, granularity
  - source description, same but for sources
  - column description, i.e. what the column represents, explain calculations, and what specific values represent
  
Finally, for longer descriptions, where you would make the YAML file difficult to read, you have the option to reference a docs markdown file, as follows:

- You create a docs markdown file in the same folder as your model, i.e. *jaffle_shop_docs.md*  
- You name a specific doc using this synthax below:  
   
<img width="605" height="287" alt="image" src="https://github.com/user-attachments/assets/46285242-d0e0-445b-8030-e75cebcdde63" />  
  
- You reference it as follows:  
  
<img width="436" height="237" alt="image" src="https://github.com/user-attachments/assets/814d32c8-e31d-4531-8deb-7a383bf84900" />
  
- This will make the content **readable in the catalog file**  
  
The same you can do for sources, where you can describe database, schema, tables and columns.
One best practice here is to indicate **"raw"** for all tables that represent the initial state of a table or a concept (customers, orders, etc) **before any transformation** is applied by your model.  
  
dbt Copilot can help you by generating automatic documentation, which is decent, not bad, especially for obvious documentation like:   
- first_name --> first name of the customer
- but more useful: **if I describe a column in the source or staging model, it will also describe it in downstream models**, and possible the other way around, if I describe a column in the final model, it might describe it upstream.   
  
### Deployment  
  
So far we've developed, now we start with the Ops part. Deployment allows you to run your project automatically on a schedule that you define.
1. Orchestration --> Environments --> Create Environment --> Deployment (name it i.e. 'Production') --> using i.e. your Snowflake account  
2. Orchestration --> Jobs --> Deploy job (name it i.e. 'Daily run', or indicate what is running if a subset only) --> dbt build  
You also define the schedule and other details.  
When finished, you can test-run manually and read the logs with the results.  
The best place to monitor your automations is the **dbt catalog**: it shows you all your projects, models, lineage, stats un last runs, documentation, recommendations, stats, etc.  
One cool feature is that it tells you which models have been consumed the most, i.e. tracks Snowflake queries using your output tables, + tracks exposure of your models, i.e. in dashboards.  
   
 







 
  


  
 