---
layout: blog
title: Updated ADBC driver for Apache Spark
author: ADBC Drivers Contributors
---

Today the ADBC Drivers Contributors released an updated driver for Apache Spark, version 0.1.0, available immediately via [dbc](https://docs.columnar.tech/dbc/). To update, just `dbc install spark` to get the latest version — no `--pre` flag needed, as this is the driver's first release out of alpha/beta.

Version 0.1.0 implements GetTableSchema and adds an option to set the catalog on initial connect. It also guards against a panic in Livy.

For more details, see the [full changelog](https://docs.adbc-drivers.org/drivers/spark/changelog#v0-1-0-2026-07-20). To learn more about how to use the driver, check out the [documentation](https://docs.adbc-drivers.org/drivers/spark/v0.1.0) and [quickstarts](https://github.com/columnar-tech/adbc-quickstarts).

Bug reports and feature requests are welcome through GitHub Issues in the [`adbc-drivers/spark` repository](https://github.com/adbc-drivers/spark). You can also start a [Discussion](https://github.com/orgs/adbc-drivers/discussions) on GitHub or join the [Columnar Community Slack](https://join.slack.com/t/columnar-community/shared_invite/zt-3gt5cb69i-KRjJj~mjUZv5doVmpcVa4w).
