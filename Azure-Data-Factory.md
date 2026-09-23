# 🏭 Azure Data Factory

![Azure Data Factory pipeline concepts](assets/azure-data-factory-pipeline.svg)

![Azure](https://img.shields.io/badge/Azure-Data%20Factory-0078D4?logo=microsoftazure&logoColor=white)
![Topic](https://img.shields.io/badge/Topic-Data%20Integration-0B7285)

## 📌 Intent

Azure Data Factory (ADF) is a managed data-integration service for building, scheduling, and monitoring pipelines. It is particularly useful when a solution must move data between many systems and coordinate transformations without embedding orchestration logic in application code.

ADF pipelines are built from activities. A pipeline can run activities sequentially or in parallel, branch on conditions, wait for dependencies, and invoke external compute such as Azure Databricks. Triggers start a published pipeline manually, on a schedule, or in response to storage and Event Grid events.

## 🧪 Lab: Creating a Data Pipeline

This hands-on lab creates an Azure Data Factory instance, a sample Azure SQL Database, and a Blob Storage account. It then builds and runs a pipeline that copies product data, calls a web endpoint, deletes an input blob, and handles success, failure, and skipped dependencies.

![Azure Data Factory pipeline lab overview](assets/azure-data-factory-pipeline-lab.svg)

### 1. Prepare the Environment

Use an incognito or private browser window and sign in to the Azure portal with the lab account. Use the provided subscription and resource group for each resource.

- **Data Factory:** Create a V2 factory in **East US**, leave Git configuration for later, use a public endpoint, and create the resource after validation passes.
- **Azure SQL Database:** Create a unique database and server in **East US** with SQL authentication. Choose the Development workload, Basic DTU-based compute with a 0.5-GB data limit, locally redundant backup storage, public connectivity, and the AdventureWorksLT sample database. Allow Azure services and the current client IP to access the server.
- **Blob Storage:** Create a unique Standard storage account in **East US** with locally redundant storage and public network access. Allow anonymous access on individual containers, create a `delete` container with container-level anonymous read access, and upload `AdventureWorks Sales-2.xlsx` from the lab materials.

Keep the SQL administrator credentials available for creating the linked service. Do not commit lab credentials or passwords to the wiki.

### 2. Build the Copy Activity

Open the new factory in **Azure Data Factory Studio**, choose **Author**, and create a pipeline. Add a Copy data activity and rename it `SQL DB`.

Configure the source as an Azure SQL Database linked service and select the `SalesLT.Product` table from the sample database. Import the schema and preview the data to verify the selected object. Configure an Azure SQL Database sink using the created linked service, enter `SalesLT.Product2` as the table, disable schema import, and enable **Auto create table**.

### 3. Add Dependencies and Cleanup

Add a Web activity and a Delete activity after the copy activity:

- Connect `SQL DB` to the Web activity with a **Completion** dependency. Configure a `GET` request to the lab endpoint supplied in the exercise.
- Connect `SQL DB` to the Delete activity with a **Success** dependency. Configure the Delete activity to remove files from the Blob Storage `delete` container and disable logging for this lab.
- Connect the Delete activity's **Skipped** output to a Fail activity. Use a clear failure message such as `The Delete Activity Failed to Run` and a lab-specific error code.
- Connect the Delete activity's **Failure** output to a second Web activity. Configure a `GET` request to the failure-notification endpoint supplied in the exercise.

The resulting flow demonstrates that a single activity can have separate completion, success, skipped, and failure paths:

```text
SQL DB Copy
       |-- completion --> Web notification
       |-- success -----> Delete blob
                                                         |-- skipped --> Fail
                                                         `-- failure --> Web error notification
```

### 4. Validate, Debug, and Monitor

Select **Validate** and confirm that the pipeline reports no errors. Run **Debug** to execute the unpublished design and inspect each activity in the monitor view. The expected lab result is that the Copy data and Delete activities succeed while the Web activity fails, demonstrating the configured dependency paths and failure handling.

This lab reinforces the main ADF workflow: provision connected services, define datasets, compose activities, make dependencies explicit, and use monitoring to verify both the normal and exceptional paths.

## 🛒 Real-World Scenario: E-Commerce Order Ingestion

An online retailer receives orders in an Azure SQL Database and product feeds as files in Blob Storage. The analytics team needs a reliable daily data set in Azure Data Lake Storage Gen2 for reporting and forecasting.

A pipeline can:

1. Start from a schedule or when a new product-feed file arrives.
2. Copy orders and reference data from Azure SQL and Blob Storage.
3. Validate file names and row counts with lookup and control-flow activities.
4. Invoke an Azure Databricks notebook to standardize currencies and calculate order totals.
5. Write curated Parquet files to the data lake and notify monitoring systems on failure.

The business workflow remains visible in ADF, while the transformation logic stays in the compute platform that is best suited to it.

## 🧱 Core Components

| Component | Purpose |
| --- | --- |
| **Pipeline** | Defines a repeatable workflow and its dependencies. |
| **Activity** | Performs one operation, such as copying data, calling a notebook, or evaluating a condition. |
| **Linked service** | Stores connection information for a source, destination, or external compute service. Keep secrets in Key Vault or use managed identity rather than embedding credentials. |
| **Dataset** | Describes the structure or location of data used by an activity, such as a SQL table or a delimited file. |
| **Trigger** | Starts a pipeline manually, on a schedule, for a tumbling window, or after a storage/Event Grid event. |
| **Integration runtime** | Provides the execution infrastructure and network boundary used to move or access data. |

## 🔁 Copy Activity: Moving Data

The Copy activity reads from a source and writes to a sink. For example, an Azure SQL linked service and dataset can be used as the source, while an ADLS Gen2 linked service and Parquet dataset can be used as the sink.

The activity can import source schema and map columns explicitly. Explicit mappings are preferable when the contract matters because they make renames, type changes, and unexpected columns visible during review. Parameterized datasets allow one pipeline to process multiple tables, folders, or partitions.

Common sources and sinks include:

- Azure SQL Database and SQL Server
- Azure Blob Storage and ADLS Gen2
- REST, SaaS, and other supported connectors
- Data warehouses and lakehouse platforms

## 💻 Pipeline Shape

The following example shows the conceptual order of activities. It is not an ADF JSON definition; it is a compact representation of the workflow that should be implemented in the ADF authoring experience or infrastructure-as-code templates.

```text
Schedule trigger
       |
       v
Copy orders and product feeds
       |
       v
Validate files and row counts ---- on failure ----> Alert and stop
       |
       v
Run Databricks transformation
       |
       v
Publish curated data to ADLS Gen2
```

Use a Databricks Notebook activity when the pipeline should dispatch transformation code to a notebook. Use a Databricks Job activity when a reusable job definition owns the compute and task orchestration. A job cluster is generally a better production default than an always-on interactive cluster because its lifecycle and cost are tied to the run.

## ⏱️ Triggers and Scheduling

- **Schedule trigger:** starts a pipeline at a clock-based interval. It does not backfill missed dates automatically.
- **Tumbling window trigger:** processes fixed, contiguous time windows and maintains state, which makes it suitable for controlled backfills.
- **Storage event trigger:** starts a pipeline when a blob is created or deleted.
- **Custom event trigger:** starts a pipeline when an event is published through Azure Event Grid.

Debug runs use the current unpublished design. Triggers run the published version, so publishing is a required release step. Pipeline parameters and trigger metadata can pass dates, file paths, and correlation identifiers into activities.

## 🛡️ Security and Reliability

- Prefer managed identity and Microsoft Entra ID authentication where the connector supports it.
- Store unavoidable secrets in Azure Key Vault and restrict access through least-privilege roles.
- Use private endpoints, managed virtual networks, and self-hosted integration runtimes when network isolation is required.
- Make writes idempotent by partitioning data, using deterministic paths, or recording processed input files.
- Configure retry policies and failure paths deliberately; retries should not duplicate non-idempotent side effects.
- Capture pipeline run IDs, row counts, duration, and source file names for operational diagnosis.

## ✅ Practical Guidance

ADF is strongest as the integration and orchestration layer. Keep complex transformations in SQL, Databricks, or another specialized engine rather than turning a pipeline into a large script. Keep pipeline activities small enough to monitor, parameterize repeated patterns, and separate raw ingestion from curated publication so a failed transformation does not require re-reading the source.

Before production, verify:

1. Every linked service has an explicit authentication and network strategy.
2. Datasets and pipeline parameters define the expected data contract.
3. Failure, retry, timeout, and dependency paths are tested.
4. The pipeline can be safely re-run for the same input window.
5. Monitoring and alerting identify the affected source, partition, and pipeline run.

## 📝 Summary

Azure Data Factory provides a visual and automatable way to connect data sources, move data, dispatch transformations, and coordinate operational workflows. Pipelines and activities describe the work, linked services and datasets describe its dependencies, and triggers determine when published work runs. A maintainable design combines explicit data contracts, secure connections, idempotent outputs, and observable failure paths.

## 🔗 Related Pages

- [Cloud and Deployment](Cloud-Deployment)
- [Azure Fundamentals](Azure-Fundamentals)
- [Azure API Management](Azure-API-Management)
- [Event-Driven Architecture](Event-Driven-Architecture)
- [Azure Event Grid](Azure-Event-Grid)
- [Azure Event Hubs](Azure-Event-Hubs)
- [Data Persistence](Data-Persistence)
- [Data Access Patterns](Data-Access)
- [EF Core Overview](EF-Core-Overview)
- [DevOps and CI/CD](DevOps-CICD)
- [Security](Security)
