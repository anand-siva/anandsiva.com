+++
title = "Index"
date = "2026-11-18T18:35:00-05:00"
#dateFormat = "2006-01-02" # This value can be configured for per-post date formatting
author = ""
authorTwitter = "" #do not include @
cover = ""
tags = ["", ""]
keywords = ["", ""]
description = ""
showFullContent = false
readingTime = false
hideComments = false
+++

## ETL then and now

I would like to consider myself a SQL expert. I have been running SQL queries since I was 19. I spent many years being a database developer. Working with Oracle databases and PL/SQL. If you have never heard of PL/SQL, I would say it was data engineering before data engineering was cool. Along the way, I also did ETL work as an Informatica developer. Informatica PowerCenter was an interesting piece of software since it was a graphical interface for creating ETL workflows. Simply put, it was moving data from the Oracle transactional business system to the Oracle Business Intelligence system. It was bulky, and you had to take some classes to really master it. I do remember that I wished I could just do this in SQL. I would be so much more efficient using SQL. 

Now my wish has been granted. In my few years out of data engineering, the field has changed so much. I discussed that in some of my other articles. I was amazed by how many more tools there were to take care of ETL. I just realized not everyone might know what that is; it stands for extract, transform, and load.

```text
+----------------+  Extract  +----------+  Transform  +------------+  Load  +----------------+
| Source systems | --------> | Raw data | ----------> | Clean data | -----> | Data warehouse |
+----------------+           +----------+             +------------+        +----------------+
```

| Tool | Type | Description |
| --- | --- | --- |
| Informatica PowerCenter | ETL | Traditional enterprise data integration platform. |
| IBM DataStage | ETL | Enterprise-scale data integration and transformation. |
| Talend | ETL / ELT | Data integration and transformation platform. |
| AWS Glue | ETL / ELT | Serverless data integration service built around Apache Spark and other runtimes. |
| Apache NiFi | ETL | Visual, flow-based data processing and movement. |
| Microsoft SSIS | ETL | Microsoft SQL Server Integration Services. |
| Pentaho Data Integration | ETL | Visual data integration and transformation tool. |
| Apache Spark | ETL / ELT | Distributed data processing framework commonly used to build ETL pipelines. |
| Fivetran | EL / ELT | Automated data extraction and loading. |
| Airbyte | EL / ELT | Open-source data integration platform. |
| Matillion | ETL / ELT | Cloud-native data integration and transformation. |
| dbt | T | SQL-based data transformation framework. |

As you can see, there are Informatica PowerCenter and Microsoft SSIS in this table. But over time the tides have turned. The problem with traditional ETL is that you would need to load the data into an intermediate server, transform the data, and then load it into your warehouse. Then a new trend emerged. Why not use the power of your database engine to transform your data? The main reason for this shift was that data warehouses became powerful enough to handle transformations themselves, removing the need for a separate processing layer in many use cases.

This article will be talking about the T in ETL. The one tool that keeps getting brought up is DBT. And what do you know, it uses SQL-based transformations. You ask and you shall receive.

## What is DBT?

First, the title of this article is therapy for your datasets because when I first saw DBT, I thought they were talking about Dialectical behavior therapy, which I heard was very efficient. Small plug here to share my experience with CBT (Cognitive behavioral therapy). Several years ago I was diagnosed with OCD (Obsessive-compulsive disorder), and my therapist and CBT helped me regain control of my life. Sorry for the detour, but DBT in this case stands for .... Data Build Tool.

Ha, I don't know why I thought it would stand for something more substantial. Very on the nose name for this tool. But it makes sense to me; it really is just a tool that can help you build data.

dbt (Data Build Tool) is a data transformation framework that allows you to transform raw data into structured, analytics-ready datasets using SQL directly within your data warehouse. It brings software engineering practices such as modularity, testing, version control, documentation, and dependency management to the world of data transformation.

Honestly, I got that explanation from ChatGPT. The problem with these definitions is that I have no idea what that means. As usual, the only way I will really understand what that means is to run through a tutorial. I just got back from a long vacation, so it is going to be a shorter one.

## Let's create some data magic

If you want to follow along, the repo is here:

https://github.com/anand-siva/dbt_tutorial

I will be using DuckDB in this tutorial. If you want to know more about that, I wrote an article a while back: 

https://anandsiva.com/posts/no_docs_given/what_the_duck/

Along with its sample repo - 

https://github.com/anand-siva/duckdb_exmaple

### Create the sample data

The first thing that I will do is load some records into DuckDB. I am going to create a fun dataset: 

This creates `data/funny_food_truck.duckdb` with one table: `raw_snack_sales`.

The table includes useful dbt practice fields such as `sold_at`, `planet`, `employee`, `snack`, `quantity`, `gross_revenue`, `tip_amount`, and the highly scientific `chaos_score`.

Let's look at a sample of this data:

```
python seed.py

Requirement already satisfied: duckdb<2,>=1.4 in ./.venv/lib/python3.14/site-packages (from -r requirements.txt (line 1)) (1.5.6)

[notice] A new release of pip is available: 26.1.2 -> 26.3
[notice] To update, run: pip install --upgrade pip
Created /Users/amoney/dbt_tutorial/data/funny_food_truck.duckdb
Loaded 1,000 sales (3,064 snacks)
Total gross revenue: $14,664.25
```

```
python sample_data.py

Sample sales from /Users/amoney/dbt_tutorial/data/funny_food_truck.duckdb:

┌────────────┬─────────────────────┬────────────┬────────────────────┬──────────┬───────────────┬─────────────┐
│  sale_id   │       sold_at       │   planet   │       snack        │ quantity │ gross_revenue │ chaos_score │
│  varchar   │      timestamp      │  varchar   │      varchar       │  int32   │ decimal(10,2) │    int32    │
├────────────┼─────────────────────┼────────────┼────────────────────┼──────────┼───────────────┼─────────────┤
│ SALE-00001 │ 2026-01-01 08:00:00 │ Mars       │ Moon Taco          │        1 │          4.50 │           0 │
│ SALE-00541 │ 2026-01-01 08:01:02 │ Pluto      │ Quantum Pretzel    │        3 │          9.75 │           2 │
│ SALE-00631 │ 2026-01-01 08:56:01 │ The Moon   │ Black Hole Brownie │        2 │         10.00 │           8 │
│ SALE-00991 │ 2026-01-01 09:31:42 │ Pluto      │ Moon Taco          │        2 │          9.00 │           3 │
│ SALE-00361 │ 2026-01-01 10:20:00 │ The Moon   │ Moon Taco          │        4 │         18.00 │           4 │
│ SALE-00901 │ 2026-01-01 11:38:20 │ Saturn     │ Comet Corn Dog     │        4 │         17.00 │           4 │
│ SALE-00271 │ 2026-01-01 12:25:20 │ Mars       │ Moon Taco          │        4 │         18.00 │           0 │
│ SALE-00451 │ 2026-01-01 12:30:57 │ Pluto      │ Comet Corn Dog     │        1 │          4.25 │           0 │
│ SALE-00091 │ 2026-01-01 12:53:10 │ Mars       │ Comet Corn Dog     │        1 │          4.25 │           6 │
│ SALE-00811 │ 2026-01-01 13:50:36 │ New Jersey │ Quantum Pretzel    │        5 │         16.25 │           4 │
└────────────┴─────────────────────┴────────────┴────────────────────┴──────────┴───────────────┴─────────────┘
  10 rows                                                                                           7 columns
```
This is a silly dataset, but it mimics some real data points that we can aggregate. Traditionally I would just create a Python script that read the data in and then loaded it back into the data warehouse. The problem with that is that it is not really versionable, and building on it requires more Python code and scripts.

### Install dbt and dbt-duckdb

Next we have to install dbt in this project, but instead of just installing dbt, we can install dbt-duckdb. dbt-duckdb installs the compatible dbt-core dependency, so you don’t need to install both separately.


```
python -m pip install dbt-duckdb

 dbt -v
Core:
  - installed: 1.12.7
  - latest:    1.12.7 - Up to date!

Plugins:
  - duckdb: 1.11.1 - Up to date!
```

## Configure the project

### Set up dbt_project.yml

The first file to create is dbt_project.yml. Like any other software, it is the config file for where things are located. 

```
cat dbt_project.yml
name: dbt_tutorial
version: 1.0.0
config-version: 2

# This name must match the profile we create in profiles.yml next.
profile: dbt_tutorial

model-paths:
  - models

clean-targets:
  - target
  - dbt_packages

models:
  dbt_tutorial:
    +materialized: view
```

The only thing I understand here is profile because it has a comment. What do model-paths, clean-targets, and models mean?

model-paths: Specifies the directories where dbt looks for SQL models.
clean-targets: Specifies the directories that are deleted when running the dbt clean command, typically containing generated files and installed packages.
models: Defines the default configuration for your models. In our example, +materialized: view tells dbt to create database views rather than physical tables when executing our SQL models.

We will get back to explaining these more later in the article. 

### Connect dbt to DuckDB

The next file is profiles.yml.

```
cat profiles.yml

dbt_tutorial:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: data/funny_food_truck.duckdb
      schema: analytics
      threads: 4
```

This makes more sense since it is the path to the DuckDB database and the schema in which to create objects.

### Verify the connection

Let's confirm this works with this command:

```
dbt debug --profiles-dir .

00:19:58  Running with dbt=1.12.7
00:19:58  dbt version: 1.12.7
00:19:58  python version: 3.14.6
00:19:58  python path: /Users/amoney/dbt_tutorial/.venv/bin/python
00:19:58  os info: macOS-15.2-arm64-arm-64bit-Mach-O
00:19:58  Using profiles dir at .
00:19:58  Using profiles.yml file at ./profiles.yml
00:19:58  Using dbt_project.yml file at /Users/amoney/dbt_tutorial/dbt_project.yml
00:19:58  adapter type: duckdb
00:19:58  adapter version: 1.11.1
00:19:58  Configuration:
00:19:58    profiles.yml file [OK found and valid]
00:19:58    dbt_project.yml file [OK found and valid]
00:19:58  Required dependencies:
00:19:58   - git [OK found]

00:19:58  Connection:
00:19:58    database: funny_food_truck
00:19:58    schema: analytics
00:19:58    path: data/funny_food_truck.duckdb
00:19:58    config_options: None
00:19:58    extensions: None
00:19:58    settings: {}
00:19:58    external_root: .
00:19:58    use_credential_provider: None
00:19:58    attach: None
00:19:58    filesystems: None
00:19:58    remote: None
00:19:58    plugins: None
00:19:58    disable_transactions: False
00:19:58  Registered adapter: duckdb=1.11.1
00:19:58    Connection test: [OK connection ok]

00:19:58  All checks passed!
```

Looks good to me!!

## Build the models

### Define the raw source

Now let's get to models; they are just SQL files!! Love it. Here are the models in my tutorial:

```
cat models/sources.yml

version: 2

sources:
  - name: raw
    schema: main
    tables:
      - name: snack_sales
        identifier: raw_snack_sales
```
Straightforward here. It is almost like those config files for a bunch of other software. In my mental picture, it is mapping the snack_sales table to a variable raw_snack_sales.

It exposes the existing main.raw_snack_sales table to dbt as:
{{ source('raw', 'snack_sales') }}

### Create the staging model

Let's create the staging model next: 

```
cat models/staging/stg_snack_sales.sql

select
    sale_id,
    sold_at,
    cast(sold_at as date) as sale_date,
    planet,
    employee,
    snack,
    customer_mood,
    quantity,
    unit_price,
    gross_revenue,
    tip_amount,
    chaos_score,
    employee_wore_human_costume
from {{ source('raw', 'snack_sales') }}
```

The model preserves all raw columns and adds sale_date. Its SQL was validated successfully against DuckDB. Because the project default is a view, dbt will build it as analytics.stg_snack_sales.
Again, love to see the sweet sweet select from SQL statement. So far so good.

### Create the planet summary

Let's transform it: 

```
cat models/marts/snack_sales_by_planet.sql

select
    planet,
    count(*) as order_count,
    sum(quantity) as snacks_sold,
    sum(gross_revenue) as gross_revenue,
    sum(tip_amount) as tip_amount,
    round(avg(chaos_score), 2) as average_chaos_score
from {{ ref('stg_snack_sales') }}
group by planet
```

## Document and test the models

Now let's look at the `models/schema.yml` file that documents and tests these models:

```yaml
version: 2

models:
  - name: stg_snack_sales
    description: Cleaned intergalactic food-truck sales from the raw source.
    columns:
      - name: sale_id
        description: Unique identifier for a sale.
        data_tests:
          - unique
          - not_null

      - name: sold_at
        description: Date and time when the sale occurred.
        data_tests:
          - not_null

      - name: planet
        description: Planet where the sale occurred.
        data_tests:
          - not_null

      - name: gross_revenue
        description: Revenue before tips for the sale.
        data_tests:
          - not_null

  - name: snack_sales_by_planet
    description: Sales, revenue, tips, and chaos summarized by planet.
    columns:
      - name: planet
        description: Planet represented by this aggregate row.
        data_tests:
          - unique
          - not_null

      - name: order_count
        description: Number of orders placed on the planet.
        data_tests:
          - not_null

      - name: gross_revenue
        description: Total revenue before tips on the planet.
        data_tests:
          - not_null
```

At first I was confused about what this file was doing. It is not transforming any data. The SQL files build the datasets, while this YAML file documents them and tells dbt what should be true about the results.

```text
stg_snack_sales.sql ----------> schema.yml: stg_snack_sales
snack_sales_by_planet.sql ----> schema.yml: snack_sales_by_planet

SQL builds the data             YAML documents and tests it
```

The name of each model in the YAML file matches the name of its SQL file without the `.sql` extension. The `description` values become documentation, and `columns` describes the important columns produced by the model. Listing a column here does not create it or change its data type. The column still has to come from the SQL query.

The interesting part is `data_tests`. These are rules that dbt checks by generating validation queries. For example, `sale_id` has both `unique` and `not_null`, so every sale must have an ID and no two sales can share the same one. In `snack_sales_by_planet`, `planet` has the same tests because the model groups the data into one row per planet.

Running this command executes the nine tests defined in the file:

```bash
dbt test
```

Each test looks for records that violate its rule. If a test query returns zero rows, the test passes. If it finds any bad rows, the test fails. Running `dbt build` goes a step further: it builds the SQL models and runs their tests in dependency order.

```text
Build stg_snack_sales
          |
          v
Test stg_snack_sales
          |
          v
Build snack_sales_by_planet
          |
          v
Test snack_sales_by_planet
```

This order comes from the `{{ ref('stg_snack_sales') }}` call inside `snack_sales_by_planet.sql`. It tells dbt that the planet summary depends on the staging model. If a staging test fails during `dbt build`, dbt can skip the downstream model instead of building it from data that failed our checks.

```text
.sql file = how to build the dataset
.yml file = what the dataset means and what must be true about it
```

One important detail is that these tests only check the rules we actually wrote. For example, `not_null` on `gross_revenue` makes sure a value exists, but it does not make sure that the value is positive. We would need another test if that was one of our requirements.

### Run the tests by themselves

Lol, I just tried to run tests alone, and this is what I got:

```
dbt test

00:45:30
00:45:30    compiled code at target/compiled/dbt_tutorial/models/schema.yml/not_null_stg_snack_sales_sold_at.sql
00:45:30
00:45:30  [ERROR]: in test unique_stg_snack_sales_sale_id (models/schema.yml)
00:45:30    Runtime Error in test unique_stg_snack_sales_sale_id (models/schema.yml)
  Catalog Error: Table with name "analytics.stg_snack_sales" does not exist because schema "analytics" does not exist.

  LINE 19: from "funny_food_truck"."analytics"."stg_snack_sales"
                ^
00:45:30
00:45:30    compiled code at target/compiled/dbt_tutorial/models/schema.yml/unique_stg_snack_sales_sale_id.sql
00:45:30
00:45:30  Done. PASS=0 WARN=0 ERROR=9 SKIP=0 NO-OP=0 REUSED=0 TOTAL=9
```

### Build and test everything together

Let's go for the whole shebang; let's run build.

```
dbt build

00:47:15  Running with dbt=1.12.7
00:47:15  Registered adapter: duckdb=1.11.1
00:47:15  Found 2 models, 9 data tests, 1 source, 512 macros
00:47:15
00:47:15  Concurrency: 4 threads (target='dev')
00:47:15
00:47:15  1 of 11 START sql view model analytics.stg_snack_sales ......................... [RUN]
00:47:15  1 of 11 OK created sql view model analytics.stg_snack_sales .................... [OK in 0.03s]
00:47:15  5 of 11 START test not_null_stg_snack_sales_sold_at ............................ [RUN]
00:47:15  4 of 11 START test not_null_stg_snack_sales_sale_id ............................ [RUN]
00:47:15  2 of 11 START test not_null_stg_snack_sales_gross_revenue ...................... [RUN]
00:47:15  3 of 11 START test not_null_stg_snack_sales_planet ............................. [RUN]
00:47:15  3 of 11 PASS not_null_stg_snack_sales_planet ................................... [PASS in 0.02s]
00:47:15  6 of 11 START test unique_stg_snack_sales_sale_id .............................. [RUN]
00:47:15  2 of 11 PASS not_null_stg_snack_sales_gross_revenue ............................ [PASS in 0.03s]
00:47:15  4 of 11 PASS not_null_stg_snack_sales_sale_id .................................. [PASS in 0.03s]
00:47:15  5 of 11 PASS not_null_stg_snack_sales_sold_at .................................. [PASS in 0.03s]
00:47:15  6 of 11 PASS unique_stg_snack_sales_sale_id .................................... [PASS in 0.01s]
00:47:15  7 of 11 START sql view model analytics.snack_sales_by_planet ................... [RUN]
00:47:15  7 of 11 OK created sql view model analytics.snack_sales_by_planet .............. [OK in 0.01s]
00:47:15  10 of 11 START test not_null_snack_sales_by_planet_planet ...................... [RUN]
00:47:15  9 of 11 START test not_null_snack_sales_by_planet_order_count .................. [RUN]
00:47:15  11 of 11 START test unique_snack_sales_by_planet_planet ........................ [RUN]
00:47:15  8 of 11 START test not_null_snack_sales_by_planet_gross_revenue ................ [RUN]
00:47:15  10 of 11 PASS not_null_snack_sales_by_planet_planet ............................ [PASS in 0.02s]
00:47:15  11 of 11 PASS unique_snack_sales_by_planet_planet .............................. [PASS in 0.02s]
00:47:15  9 of 11 PASS not_null_snack_sales_by_planet_order_count ........................ [PASS in 0.02s]
00:47:15  8 of 11 PASS not_null_snack_sales_by_planet_gross_revenue ...................... [PASS in 0.02s]
00:47:15
00:47:15  Finished running 9 data tests, 2 view models in 0 hours 0 minutes and 0.15 seconds (0.15s).
00:47:15
00:47:15  Completed successfully
00:47:15
00:47:15  Done. PASS=11 WARN=0 ERROR=0 SKIP=0 NO-OP=0 REUSED=0 TOTAL=11
```

## Look at the results

Let's sample these views: 

```
analytics.stg_snack_sales

┌────────────┬─────────────────────┬────────────┬────────────┬────────────────┬───┬──────────┬──────────────┬───────────────┬───────────────┬─────────────┬─────────────────────────────┐
│  sale_id   │       sold_at       │ sale_date  │   planet   │    employee    │ … │ quantity │  unit_price  │ gross_revenue │  tip_amount   │ chaos_score │ employee_wore_human_costume │
│  varchar   │      timestamp      │    date    │  varchar   │    varchar     │ … │  int32   │ decimal(8,2) │ decimal(10,2) │ decimal(10,2) │    int32    │           boolean           │
├────────────┼─────────────────────┼────────────┼────────────┼────────────────┼───┼──────────┼──────────────┼───────────────┼───────────────┼─────────────┼─────────────────────────────┤
│ SALE-00001 │ 2026-01-01 08:00:00 │ 2026-01-01 │ Mars       │ Zorp           │ … │        1 │         4.50 │          4.50 │          0.00 │           0 │ true                        │
│ SALE-00541 │ 2026-01-01 08:01:02 │ 2026-01-01 │ Pluto      │ Gary           │ … │        3 │         3.25 │          9.75 │          2.44 │           2 │ false                       │
│ SALE-00631 │ 2026-01-01 08:56:01 │ 2026-01-01 │ The Moon   │ Captain Crumbs │ … │        2 │         5.00 │         10.00 │          0.80 │           8 │ false                       │
│ SALE-00991 │ 2026-01-01 09:31:42 │ 2026-01-01 │ Pluto      │ Captain Crumbs │ … │        2 │         4.50 │          9.00 │          1.44 │           3 │ true                        │
│ SALE-00361 │ 2026-01-01 10:20:00 │ 2026-01-01 │ The Moon   │ Zorp           │ … │        4 │         4.50 │         18.00 │          2.88 │           4 │ false                       │
│ SALE-00901 │ 2026-01-01 11:38:20 │ 2026-01-01 │ Saturn     │ Gary           │ … │        4 │         4.25 │         17.00 │          2.72 │           4 │ false                       │
│ SALE-00271 │ 2026-01-01 12:25:20 │ 2026-01-01 │ Mars       │ Captain Crumbs │ … │        4 │         4.50 │         18.00 │          4.50 │           0 │ false                       │
│ SALE-00451 │ 2026-01-01 12:30:57 │ 2026-01-01 │ Pluto      │ Gary           │ … │        1 │         4.25 │          4.25 │          0.72 │           0 │ false                       │
│ SALE-00091 │ 2026-01-01 12:53:10 │ 2026-01-01 │ Mars       │ Zorp           │ … │        1 │         4.25 │          4.25 │          0.00 │           6 │ false                       │
│ SALE-00811 │ 2026-01-01 13:50:36 │ 2026-01-01 │ New Jersey │ Gary           │ … │        5 │         3.25 │         16.25 │          1.14 │           4 │ false                       │
└────────────┴─────────────────────┴────────────┴────────────┴────────────────┴───┴──────────┴──────────────┴───────────────┴───────────────┴─────────────┴─────────────────────────────┘
  10 rows                                                                                                                                                         13 columns (11 shown)

analytics.snack_sales_by_planet

┌────────────┬─────────────┬─────────────┬───────────────┬───────────────┬─────────────────────┐
│   planet   │ order_count │ snacks_sold │ gross_revenue │  tip_amount   │ average_chaos_score │
│  varchar   │    int64    │   int128    │ decimal(38,2) │ decimal(38,2) │       double        │
├────────────┼─────────────┼─────────────┼───────────────┼───────────────┼─────────────────────┤
│ Mars       │         233 │         719 │       3432.50 │        413.50 │                 4.8 │
│ New Jersey │         201 │         616 │       2872.00 │        355.70 │                4.96 │
│ Pluto      │         200 │         599 │       2871.25 │        337.20 │                4.94 │
│ The Moon   │         186 │         572 │       2817.00 │        363.43 │                4.87 │
│ Saturn     │         180 │         558 │       2671.50 │        319.85 │                5.06 │
└────────────┴─────────────┴─────────────┴───────────────┴───────────────┴─────────────────────┘

```

## Choose a materialization

Now these are views because I stated them here:

```
cat dbt_project.yml

models:
  dbt_tutorial:
    +materialized: view

```
There are other types as well.

| Materialization | Description |
| --- | --- |
| `view` | Creates a database view. The underlying query executes when the view is queried. |
| `table` | Creates a physical table that is rebuilt each time the model runs. |
| `incremental` | Processes new or modified records instead of rebuilding the entire table, based on configured logic. |
| `ephemeral` | Injects the SQL as a Common Table Expression (CTE) into dependent models without creating a database object. |
| `materialized_view` | Creates a database-managed materialized view, where supported by the database adapter. |

## Final thoughts

The thing that is interesting about DBT to me is that it feels so familiar but got a Gen Z upgrade. Honestly, this really harkens back to my PL/SQL days and makes me feel alive again!! This is a very simple example, and I am sure it just gets more complicated from here. But try it out yourself. You can mess with other materialization types. There are different needs for different use cases.

This era of data engineering really excites me: so many fun tools that I have had a blast writing articles about. I hope to one day put all these together into one big project and show it off. Until then, happy querying!!
