---
layout: blog
title: Updated ADBC drivers for Apache Spark, BigQuery, Databricks, DuckDB Quack, MySQL, and Oracle Database
author: ADBC Drivers Contributors
---

Today the ADBC Drivers Contributors released updates to drivers for Apache Spark, BigQuery, Databricks, DuckDB Quack, MySQL, and Oracle Database. All are available now via [dbc](https://docs.columnar.tech/dbc/).

## Updated Drivers

**[Apache Spark driver](https://github.com/adbc-drivers/spark) version [0.1.0-alpha.3](https://docs.adbc-drivers.org/drivers/spark/v0.1.0-alpha.3)**

- Improved compatibility for both Spark Connect and Apache Livy on Amazon EMR
- Added the `spark.ingest.location` option to specify the LOCATION clause in CREATE TABLE in bulk ingest
- Properly release Spark Connect sessions on disconnect
- Accept `auth_type=none` for Apache Livy and Spark Connect connections without authentication

**[BigQuery driver](https://github.com/adbc-drivers/bigquery) version [1.12.1](https://docs.adbc-drivers.org/drivers/bigquery/v1.12.1)**

- Bumped Go version to address security vulnerabilities

**[Databricks driver](https://github.com/adbc-drivers/databricks) version [0.1.3](https://docs.adbc-drivers.org/drivers/databricks/v0.1.3)**

- Bumped Go version to address security vulnerabilities

**[DuckDB Quack driver](https://github.com/adbc-drivers/quack) version [0.1.0-alpha.2](https://docs.adbc-drivers.org/drivers/quack/v0.1.0-alpha.2)**

- Bumped DuckDB from 1.5.3 to 1.5.4

**[MySQL driver](https://github.com/adbc-drivers/mysql) version [0.5.0](https://docs.adbc-drivers.org/drivers/mysql/v0.5.0)**

- Added an option to control how dates and datetimes with zero components (e.g. `0000-00-00`) are handled: either raise an error (the default) or treat the value as NULL

**[Oracle Database driver](https://github.com/adbc-drivers/oracle) version [0.6.1](https://docs.columnar.tech/drivers/oracle/v0.6.1)**

- Bumped Go version and dependencies to address security vulnerabilities

To learn more about any of these drivers, check out the [documentation](https://docs.adbc-drivers.org/) and [quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

Bug reports and feature requests are welcome at the repositories linked above. You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
