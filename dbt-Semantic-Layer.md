The **semantic layer** is an abstraction sitting on top of the data warehouse. It allows to centrally define metric logic and make it available to any analytical tool connected to dbt.  
The cool part is that it allows to give instructions on how to join tables, so that from excel or tableau, you can query in a simple way and with no sql, not just a single table, but a set of tables for example.  
  
A **semantic model** is where you’ll define everything you’ll need to construct your metrics.  
It is made of 3 components:  
- **entities** = business things, like customers, orders, etc.   
- **dimensions** = categorical attributes of the entities, which can be GROUPed BY; can be time (datetime) or categorical (everything else); you can also use simple expressions, like case when... 
- **measures** = numbers to sum, average, count, etc.    


```
semantic_models:
  - name: fct_orders   # your preferred alias
    model: ref('fct_orders')  # refer to the fct.orders.sql model in this case
    entities:
      - name: order_id # column name in your model
        type: primary
    dimensions:  
      - name: is_drink_order_yn # your preferred alias
        type: categorical # can be time or categorical
        
        # you can use existing columns and make them dimensions, or create new columns, in which case you use "SQL code" in double quotes
        expr: "case when product_cat like '%drink%' then 'y' else 'n' end"
    measures:
      - name: order_count # you assign a name to the measure
        agg: count_distinct # can be sum, count, count_distinct, min, max, etc.
        expr: order_id  # column name in your model


# note how metrics and semantic models stay separate
metrics:
  - name: order_count
    type: simple
    type_params:
      measure: order_count

  - name: order_amount
    type: simple
    type_params:
      measure: order_amount

  - name: average_order_value
    label: Average Order Value
    type: ratio
    type_params:
      numerator: order_amount  # this is the metric name, not the measure and not the column name in the model
      denominator: order_count  # this is the metric name, not the measure and not the column name in the model
```



Moreover, a semantic model:  
- has a 1:1 relationship with a dbt model, so one table  
- has 0 or 1 primary entity = primary key  
- can have 0 or more foreign entities = foreign keys to other entities  
  

Measures are simple aggregations, like sum, etc.
If you want something more elaborate, like i.e. a ratio between 2 measures, you need to create a **metric**.

Metrics are the things your business clients want to monitor: ratios, sales, revenues, new users, etc.
Note how **only metrics are visible to the end user, not the semantic model**. What you build in the semantic model is like back-end LEGO bricks that you use to build fron-end interfaces. This distinction is very important, and explains the duplication of a measure and a simple metric.

Technically, mertrics are an aggregation over a column, filtered by some dimensions.
Can be of the following types:  
- Simple: a measure, optionally filtered by some dimension  
- Ratio: a ratio of 2 metrics (attention, not of 2 measures)
- Cumulative: aggregation over a period (window) of time, i.e. by calendar month, or running average of the last 3 days  
- Derived: a combination of other metrics, which is not a ratio, but something else, i.e. revenue - costs  







