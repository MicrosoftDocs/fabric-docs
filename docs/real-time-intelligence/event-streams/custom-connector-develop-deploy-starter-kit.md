---
title: Develop and deploy a custom stream connector with the starter kit
description: Learn how to use the custom stream connector starter kit and an AI coding agent to develop, test, package, upload, and run a Kafka Connect source connector in Fabric Eventstream.
ms.topic: how-to
ms.date: 12/30/2026
author: xujxu
ms.author: xujiang2
ms.reviewer: xujiang2
---

# Develop and deploy a custom stream connector with the starter kit

The custom stream connector starter kit is a working Kafka Connect source connector that you turn into a connector for your own data source. It already handles offsets, task distribution, record creation, and single-topic routing. It also includes tests that enforce the Eventstream platform rules and a local environment that behaves like the service.

This article walks you through the full lifecycle with the starter kit. Choose one of two options: build your own connector, or reuse an open-source connector. In each option, you package the connector and test it locally. Then you upload it to Fabric and add it to an eventstream. The article also describes how an AI coding agent can help with each stage.

[!INCLUDE [feature-preview-note](../../includes/feature-preview-note.md)]

If you're new to Kafka Connect, read [Custom stream connector Kafka Connect architecture](custom-connector-kafka-connect-overview.md) first.

## Prerequisites

- Working knowledge of Java, Maven, and Kafka Connect concepts, such as connectors, tasks, and converters.
- JDK 17 or later.
- Apache Maven 3.9 or later.
- Docker with Docker Compose v2.24 or later, for local end-to-end testing.
- A Fabric workspace on a Fabric (F or P) or trial capacity, with the Contributor role or higher. Power BI Premium Per User (PPU) workspaces aren't supported.
- Optional: an AI coding agent in your IDE or terminal.
- Optional, for REST API deployment: PowerShell 7 and the Azure CLI.

## Get the starter kit

The starter kit is in the `Custom Stream Connector/starter-kit` folder of the [microsoft/fabric-event-streams](https://github.com/microsoft/fabric-event-streams/tree/main/Custom%20Stream%20Connector/starter-kit) GitHub repository. Clone or download the repository, go to the `starter-kit` folder, and then verify your environment:

```bash
mvn verify                    # Build, run unit and contract tests, and check the package
bash scripts/local-e2e.sh     # macOS, Linux, or WSL
pwsh scripts/local-e2e.ps1    # Windows PowerShell
```

The end-to-end script builds the package, starts Kafka and Kafka Connect in Docker, creates the connector, reads records from the eventstream topic, and restarts the connector. It ends with `PASSED`.

For a complete connector built from the starter kit, see the [USGS earthquake example](https://github.com/microsoft/fabric-event-streams/tree/main/Custom%20Stream%20Connector/examples/usgs-earthquakes) in the same repository.

The following table lists the parts of the kit you work with most.

| File or folder | Purpose |
| --- | --- |
| `source/SourceClient.java` | The interface to your data source. You implement it. |
| `StarterSourceConnectorConfig.java` | Configuration keys. Fabric turns them into the connector's settings form. |
| `RecordFactory.java` | Builds every record, binds the single eventstream topic, and sets the output format. |
| `local/fabric-source.json` | The settings you enter in Fabric. Local tests use the same file. |
| `PlatformContractTest`, `PackageDiscoveryIT` | Tests that fail if the connector breaks a platform rule. Keep them passing. |
| `scripts/local-e2e.{sh,ps1}` | Local end-to-end verification. |
| `scripts/deploy-fabric.ps1` | Optional upload and deployment with the Fabric REST API. |
| `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` | The platform rules, the files to change, and the definition of done, written for AI coding agents. |

## Connector package requirements

Whether you build your own connector or reuse an open-source one, upload it to Fabric as one ZIP file that contains the connector JAR and all its runtime dependency JARs. For example:

```text
my-connector-1.0.0.zip
├── my-connector-1.0.0.jar      (your connector classes)
├── http-client-4.5.14.jar      (dependency)
└── json-parser-2.9.1.jar       (dependency)
```

The package must meet these rules:

- The JARs are at the root of the ZIP file or in folders, such as the `<name>/lib/` layout of many downloadable connectors. Each JAR file has a unique name.
- The ZIP file doesn't include Kafka Connect, Kafka clients, or SLF4J, which the runtime provides. Eventstream accepts a package that bundles them and loads their classes from the runtime. However, Kafka Connect plugin classes in a bundled JAR, such as `JsonConverter` in `connect-json`, load from the package and might conflict with the runtime.
- The connector is built for the Eventstream runtime, Kafka Connect 3.9 on Java 17. Compile against Kafka Connect 3.9 with `provided` scope, and target Java 17 or earlier.
- The package contains exactly one concrete `SourceConnector` class, including classes in dependency JARs. Otherwise, the upload fails. Don't bundle a library that ships its own connectors. Depend on its client library instead, or exclude its connector classes.
- The connector's `config()` method returns a `ConfigDef` that declares every setting the connector reads. On upload, Eventstream loads the connector in isolation, calls `config()`, and uses the `ConfigDef` to prefill the connector settings designer. Settings that the `ConfigDef` doesn't declare don't appear in the designer, so you have to add them manually. If `config()` throws an exception, Eventstream can't discover the connector, and the upload fails.

The connector's output must also match the **Data converter component** setting that you select in Fabric:

| Your source | Record value | Data converter component |
| --- | --- | --- |
| Structured data that the connector reads and maps, such as database rows, parsed API responses, or files | `Struct` with a schema | **JSON** (`JsonConverter`) |
| Messages that the source stores as opaque bytes, such as Event Hubs, Kafka, MQTT, or queues, with JSON, CSV, or Avro payloads | Original `byte[]` | **None** (`ByteArrayConverter`), the default. Bytes pass through unchanged. |
| Messages in other formats, such as Protobuf | `Struct` with a schema, decoded by the connector | **JSON** (`JsonConverter`) |

A mismatch fails the task or garbles the data. For details, see [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md).

Choose one of the following options to get a connector that meets these requirements, and then continue with [Upload and design the connector settings](#upload-and-design-the-connector-settings).

## Option 1: Build your own connector

If no existing connector fits your source, use the starter kit to build one. Choose the output format, write the code, package the connector, and then test it locally.

### Choose the output format

Decide the output format before you write code by using the table in [Connector package requirements](#connector-package-requirements). Set `RecordFactory.DATA_CONVERTER` and `dataConverter` in `local/fabric-source.json` to match.

> [!IMPORTANT]
> The starter kit is set to **JSON** by default. Fabric defaults **Data converter component** to **None**. If you keep JSON, set **Data converter component** to **JSON** for every package version that you upload. Otherwise, the task fails with `Invalid schema type for ByteArrayConverter`.

### Write the connector code

Make these changes in order, and run `mvn verify` after each one:

1. Rename the Maven coordinates, the Java package, and the classes. Update the `META-INF/services/org.apache.kafka.connect.source.SourceConnector` entry and `className` in `local/fabric-source.json` to match.
1. Define your configuration keys in `StarterSourceConnectorConfig`. Keep the required `topic` key. Give every key a type, a default, documentation, a group, and a display name, and declare credentials as `PASSWORD`. Eventstream reads this `ConfigDef` on upload to prefill the connector settings designer, so declare every setting that the connector reads.
1. Implement `SourceClient` for your source and return it from `SourceClientFactory`. Decide where a new connector starts when it has no saved offset. For offset rules, see [Offsets and delivery guarantees](custom-connector-design-guide-limitations.md#offsets-and-delivery-guarantees).
1. Shape the records in `RecordFactory` for the output format you chose. Use a meaningful record key if consumers need per-entity ordering.
1. Add source client libraries to `pom.xml` with compile scope. Keep Kafka Connect, Kafka clients, and SLF4J as `provided`.

Design endpoint and credential keys to take the raw value, so that Fabric can fill them from a connection. The `${server}`, `${username}`, `${password}`, and `${key}` variables work only as the entire value of a setting.

For step-by-step guidance and source connector best practices, see the [starter kit README](https://github.com/microsoft/fabric-event-streams/blob/main/Custom%20Stream%20Connector/starter-kit/README.md#source-connector-best-practices).

### Package your connector

Run `mvn verify` to produce `target/<artifactId>-<version>.zip`. `PackageDiscoveryIT` checks the [package requirements](#connector-package-requirements) on the built package. The build also writes `target/fabric/fabric-settings.md`, a sheet of the exact settings to enter in Fabric.

Use `mvn verify` alone as a quick check while you write code. It builds the package and runs the unit, contract, and package discovery tests, without Docker. You don't need to run it before you test locally, because the end-to-end script runs it first.

Increase `<version>` in `pom.xml` for every release, so that the connector status shows which code is running.

### Test your connector locally

The local environment runs the packaged connector and emulates the service: one eventstream topic, no topic creation, a 4-MB event limit, and the same worker CPU, memory, and temporary storage limits.

1. Put the settings you plan to use in Fabric into `local/fabric-source.json`. Reference local secrets as `${env:NAME}`, never as literal values. To pass the credentials of a real source, put them in `local/connect.env`, one `NAME=value` per line. Git ignores this file.
1. Run the end-to-end script until it prints `PASSED`. If it fails, see [Troubleshoot](#troubleshoot).

    ```powershell
    pwsh scripts/local-e2e.ps1
    ```

    ```bash
    bash scripts/local-e2e.sh
    ```

    The first run builds the Kafka Connect image and pulls the Kafka images, which can take 15 minutes or more. Later runs take a few minutes. If port 8083, 5005, or 8080 is in use on your computer, set `CONNECT_PORT`, `CONNECT_DEBUG_PORT`, or `KAFKA_UI_PORT` before you run the script.

    Both scripts run the same checks. The script:

    1. Builds and packages the connector with `mvn verify`.
    1. Checks that the package doesn't bundle Kafka Connect, Kafka clients, or SLF4J.
    1. Starts Kafka and Kafka Connect, checks that the plugin loads, and then validates and creates the connector with the settings in `local/fabric-source.json`.
    1. Waits until the connector and its tasks are running, reads records from the eventstream topic, and checks that the connector writes only to that topic.
    1. Restarts the connector, and checks that it resumes from its committed offsets and keeps producing records.

    To keep the containers running after the script finishes, add `-Keep` (PowerShell) or `--keep` (Bash).
1. Check the records that the connector writes, as described in [Check the output in Kafka UI](#check-the-output-in-kafka-ui).
1. Before you ship, check restart and resume, bad configuration, a temporary source outage, and realistic load.

You can't attach a debugger to a connector that runs in Fabric. Reproduce problems locally, and log enough at INFO level to diagnose issues from the runtime logs in Fabric. For how to attach a debugger to the local worker, turn on DEBUG logging, and check offsets, see [Debug your connector](https://github.com/microsoft/fabric-event-streams/blob/main/Custom%20Stream%20Connector/starter-kit/README.md#debug-your-connector) in the starter kit README.

### Check the output in Kafka UI

The `local-e2e` script checks that records arrive, but it doesn't check that their format matches what Eventstream expects. Use Kafka UI, which the script starts when you add `-Keep` or `--keep`, to view the records. Kafka UI is a local tool only. In Fabric, use the eventstream's data preview instead.

1. Run the end-to-end script again with `-Keep` (PowerShell) or `--keep` (Bash), so that the containers keep running after the tests. To start Kafka UI on its own, run `docker compose -f local/docker-compose.yml up -d kafka-ui`.
1. Open Kafka UI at <http://localhost:8080>, and select **Topics** > **eventstream-target** > **Messages**. If you set `KAFKA_UI_PORT`, use that port instead.
1. Check that the record values match the **Data converter component** you chose:
    - **JSON** (`JsonConverter`): Each value is a JSON envelope, `{"schema":{...},"payload":{...}}`, or only the payload if you set `value.converter.schemas.enable` to `false`. For more information, see [Optional service settings](add-custom-stream-connector.md#optional-service-settings).
    - **None** (`ByteArrayConverter`): Each value is the original bytes from the source, for example the original JSON message, not a Base64 string.

    For more information, see [Data format at each pipeline stage](custom-connector-kafka-connect-overview.md#data-format-at-each-pipeline-stage).
1. When you finish, stop the containers and remove their data:

    ```bash
    docker compose -f local/docker-compose.yml down -v
    ```

When the local test passes, skip to [Upload and design the connector settings](#upload-and-design-the-connector-settings).

## Option 2: Reuse an open-source connector

Use this option instead of Option 1 if an open-source connector supports your source. Instead of building a connector from scratch, look for an existing open-source Kafka Connect source connector that supports your source system. GitHub, Confluent Hub, and other repositories host many community connectors.

> [!IMPORTANT]
> The third-party provider's terms and privacy statements govern your access to and use of third-party connectors and data sources.

### Check the connector

Before you use an open-source connector:

- Confirm that it's a source connector. Sink connectors aren't supported.
- Check its readme for dependencies, configuration properties, and supported features. Some connector packages don't include every JAR file that the connector needs at run time, such as a JDBC driver or a client library with a different license. For example, a MariaDB source connector package might not include the MariaDB JDBC driver. To find missing JAR files and other problems early, test the package locally with the starter kit before you upload it, as described in [Test the connector locally](#test-the-connector-locally). The local run uses the same package checks as the upload, and the Kafka Connect logs show the full error, such as the name of a missing class, so you can fix the package before you upload it.
- Check that the connector's `config()` method returns a `ConfigDef` that declares all the settings in its readme. Eventstream uses the `ConfigDef` to prefill the connector settings designer. Some connectors read settings that their `ConfigDef` doesn't declare. Add those settings to the `ConfigDef` and rebuild the connector, or add them manually in the designer.
- Verify that the license is compatible with your intended use.
- Find out whether it produces structured values or raw bytes, so that you can select the matching **Data converter component**. For more information, see [Connector package requirements](#connector-package-requirements).

### Repackage the connector if needed

Eventstream reads JAR files from any folder in the ZIP file, so a connector archive that you download, such as one from Confluent Hub with the common `<name>/lib/` layout, often works as is. Check the archive against the [package requirements](#connector-package-requirements), and repackage the connector only in these cases:

- The package contains more than one source connector. Some connector projects contain several connectors, or depend on libraries that include their own connectors. Keep only the source connector you need.
- The package bundles Kafka Connect plugin JARs, such as `connect-json`, that conflict with the runtime. Set the Kafka Connect, Kafka clients, and SLF4J dependencies to the `provided` scope.
- The connector class has the same fully qualified name as a connector that's built into Eventstream, such as `io.debezium.connector.mysql.MySqlConnector`. The source then fails with "Connector validation failed, please retry the request." Add an empty subclass with a unique name, for example `io.debezium.connector.mysql.CustomerMySql extends MySqlConnector`. In the `META-INF/services/org.apache.kafka.connect.source.SourceConnector` file, replace the original class with the subclass, and set **ClassName** to the subclass.
- The package doesn't include a JAR file that the connector needs at run time, such as a JDBC driver or a client library. Add the JAR file to the ZIP file. You can put it in any folder, for example at the root of the ZIP file, next to the connector's own folder. Use a version that's compatible with the connector's other dependencies.

To repackage the connector, use the Maven Assembly plugin, or the project's own packaging, to produce the ZIP file.

### Send Debezium CDC records to the eventstream topic

> [!TIP]
> Eventstream has built-in change data capture (CDC) connectors for MySQL, PostgreSQL, SQL Server, Azure SQL Database, Azure SQL Managed Instance, Oracle, MongoDB, and Azure Cosmos DB. Use them when they support your database. Use a Debezium connector as a custom stream connector only for a database that has no built-in connector, such as Db2. For the list of built-in connectors, see [Supported sources](add-manage-eventstream-sources.md#supported-sources).

By default, Debezium CDC connectors write each table or collection to its own topic, named `<topic.prefix>.<schema>.<table>` (`<topic.prefix>.<database>.<collection>` for MongoDB), even when they capture only one table. Those records never reach the eventstream. To send every record to the eventstream topic without an SMT, add these settings to the source:

| Setting | Value |
| --- | --- |
| `topic.prefix` | `${es_topic}` |
| `topic.naming.strategy` | `io.debezium.schema.DefaultRegexTopicNamingStrategy` |
| `topic.regex` | `.*` |
| `topic.replacement` | `${es_topic}` |

Keep these points in mind:

- Set all four settings. The default naming strategy ignores `topic.replacement`, so setting it alone has no effect. Schema change events don't go through `topic.regex`. They go to the topic named by `topic.prefix`, so `topic.prefix` must also be `${es_topic}`.
- Leave heartbeats (`heartbeat.interval.ms`) and transaction metadata (`provide.transaction.metadata`) turned off. Debezium writes them to their own topics, which the eventstream doesn't offer.
- The connector's `config()` doesn't declare `topic.regex` or `topic.replacement`, so add them manually in the connector settings designer.
- The record key includes a `__dbz__physicalTableIdentifier` field that identifies the source table.
- A delete produces an extra empty record (a tombstone). To skip it, set `tombstones.on.delete` to `false`.
- Eventstream has built-in sources for several Debezium connectors. Rename the connector class in your package, as described in [Repackage the connector if needed](#repackage-the-connector-if-needed).

Debezium connectors that keep their state only in Kafka Connect offsets, such as the PostgreSQL and MongoDB connectors, need only these settings.

#### Store the schema history outside Kafka

Some Debezium connectors, such as the MySQL, SQL Server, Oracle, and Db2 connectors, also keep a schema history. By default, they store it in a Kafka topic, but the eventstream offers no topic for it, so the connector task fails with "Error configuring an instance of KafkaSchemaHistory." Store the schema history in Azure Blob Storage instead:

1. Add the JAR files of the `debezium-storage-azure-blob` module, in the same version as the connector, and their runtime dependencies to the connector package. The connector's plugin archive doesn't include them.
1. Create a storage container for the schema history, and an account shared access signature (SAS) for the Blob service with the **Container** and **Object** resource types, and the read, write, add, create, and list permissions. A SAS that's scoped to the container doesn't work, because the connector checks whether the container exists.
1. Add these settings to the source:

    | Setting | Value |
    | --- | --- |
    | `schema.history.internal` | `io.debezium.storage.azure.blob.history.AzureBlobSchemaHistory` |
    | `schema.history.internal.azure.storage.account.connectionstring` | `BlobEndpoint=https://<account>.blob.core.windows.net/;SharedAccessSignature=<sas>` |
    | `schema.history.internal.azure.storage.account.container.name` | The container name. |
    | `schema.history.internal.azure.storage.blob.name` | A blob name that's unique to this source, for example `<source-name>.dat`. |

The connection string is stored as a plain configuration value, not as a credential of the source's connection. Give the SAS only the permissions in the previous steps, and set an expiry date.

These connectors also write schema change events, such as `ALTER TABLE` statements, to the topic named by `topic.prefix`, which is the eventstream topic with the previous settings. To keep them out of the eventstream, set `include.schema.changes` to `false`. This setting doesn't affect the schema history, which Debezium still writes to Blob Storage.

### Test the connector locally

You can run the connector package in the starter kit's local environment without changing the kit's code. The environment applies the same Fabric settings processing, package checks, and end-to-end checks that it uses for connectors built with the kit. The kit's own code isn't built or tested in this mode.

1. Get the ZIP file that you plan to upload to Fabric, as it is.
1. Write the connector's Fabric settings in your own file, in the format of `local/fabric-source.json`, so that the kit's sample stays unchanged. For example, create `local/my-connector-source.json`. In the file:
    - Set `className` to the connector's fully qualified class name.
    - Set `dataConverter` and `dataPreviewSupported` to the values that you plan to select in **System settings**.
    - Add the connection.
    - In `configurations`, add the connector's configuration properties, as described in the connector's own documentation. Set the topic key to `${es_topic}`, and set the endpoint and credential keys to `${server}`, `${username}`, `${password}`, or `${key}`. Later, you set these `${...}` values as each setting's **Default value** in the settings designer.
1. Put the source's credentials in `local/connect.env`, one `NAME=value` per line, and reference them in `connection` as `${env:NAME}`. Git ignores this file, so the secrets don't go into the settings file.
1. Run the end-to-end script with the connector package and the settings file:

    ```powershell
    pwsh scripts/local-e2e.ps1 -PluginZip <path-to-connector.zip> -FabricSource local/my-connector-source.json -Keep
    ```

    ```bash
    bash scripts/local-e2e.sh --plugin-zip <path-to-connector.zip> --fabric-source local/my-connector-source.json --keep
    ```

1. Confirm that the script prints `PASSED`. If it fails, see [Troubleshoot](#troubleshoot).

    With a connector package, the script doesn't build the starter kit. It runs these checks:

    - It checks the ZIP file the way Fabric does on upload: the JAR files anywhere in the ZIP file contain exactly one source connector, and it matches `className`. Bundled Kafka or SLF4J JAR files and duplicate JAR file names are warnings, not failures. The script prints them and writes them to `target/fabric/package-warnings.txt`.
    - It runs the same end-to-end checks as for a connector built with the kit. For the list of checks, see [Test your connector locally](#test-your-connector-locally).

    The test needs at least one record, so point the connector at a source that has data. To change the number of records, use `-ExpectRecords` (PowerShell) or `--expect-records` (Bash). From the containers, a source on your computer is reachable as `host.docker.internal`.
1. Check the records that the connector writes, as described in [Check the output in Kafka UI](#check-the-output-in-kafka-ui).
1. Before you ship, check restart and resume, bad configuration, a temporary source outage, and realistic load.

These checks can't tell you whether the connector follows the rest of the platform rules, such as how it handles errors and secrets, or whether it writes one topic per table. Check those rules in the connector's documentation. For example, Debezium CDC connectors write to a topic per table unless you change their topic naming settings. For more information, see [Send Debezium CDC records to the eventstream topic](#send-debezium-cdc-records-to-the-eventstream-topic).

When the local test passes, continue with [Upload and design the connector settings](#upload-and-design-the-connector-settings).

## Upload and design the connector settings

After you package and test the connector with either option, upload the ZIP file to Fabric, and design the settings that users see when they add the connector to an eventstream.

1. Upload the ZIP file as a custom stream connector. For the steps, see [Upload and manage a custom stream connector](custom-connector-upload-manage.md#upload-the-connector-package).
1. Design the connector settings for the uploaded version. Use the values from the settings file that you tested locally. For a connector that you build with the kit, `mvn verify` writes them to `target/fabric/fabric-settings.md`. In particular:
    - Set **Data converter component** to the output format you chose: **JSON** (`JsonConverter`) or **None** (`ByteArrayConverter`).
    - Set **Support data preview** to **Yes** only if reading from your source has no side effects.
    - Set the **Default value** of the `topic` setting to `${es_topic}`, and of the endpoint and credential settings to system variables such as `${server}` and `${password}`. Users then see these fields prefilled when they add the connector to an eventstream.

Settings don't carry over between package versions. Repeat this step for every upload.

## Add the connector to an eventstream

1. Add the custom stream connector as a source in an eventstream, create or select a connection, and fill in the source-specific settings. For the steps, see [Add a custom stream connector to an eventstream](add-custom-stream-connector.md).
1. Publish the eventstream.
1. Verify that the source is active, data appears in the preview, and the runtime logs show no errors.

To reach a source in a virtual network or on-premises, select a streaming virtual network data gateway on the connection. You don't need to make any code changes. For more information, see [Create and manage streaming virtual network data gateway](create-manage-streaming-virtual-network-data-gateways.md).

### Deploy with the REST API

You can also upload the package, create the connection, and create the eventstream with the [Fabric REST API](/rest/api/fabric/articles/), for example from a CI pipeline. The starter kit's `scripts/deploy-fabric.ps1` script runs these calls.

> [!IMPORTANT]
> When you upload a package with the Fabric REST API, you can't set the package version's connector settings, either the **System settings** or the **User-facing settings**. Fabric generates the user-facing settings from the connector's `ConfigDef`, sets **Data converter component** to **None** (`ByteArrayConverter`), and sets **Support data preview** to **No**. You can change these settings in Fabric after the upload.

When you add the source with the Eventstream REST API, the source's `configurations` are the only connector properties that Eventstream passes to the connector. Default values that you set in the settings designer only prefill the source form in the Fabric UI. Pass every value the connector needs in `configurations`, including the `${es_topic}` and credential system variables. Keys that you leave out use the connector's `ConfigDef` defaults.

If your connector outputs `Schema` and `Struct` values, use one of these options:

- Set **Data converter component** to **JSON** (`JsonConverter`) in Fabric after the upload and before you create the eventstream.
- For a fully automated deployment, add `value.converter` = `org.apache.kafka.connect.json.JsonConverter` to the source's `configurations`. The `deploy-fabric.ps1` script does this when your settings file sets `dataConverter` to `JSON`.

If your connector outputs raw `byte[]`, including original JSON messages, keep **None** (`ByteArrayConverter`).

## Troubleshoot

To inspect a failed local run, run the end-to-end script with `-Keep` (PowerShell) or `--keep` (Bash) so that the containers keep running. Then check:

- The connector and task status in Kafka UI, under **Kafka Connect**, or at `http://localhost:8083/connectors/<connector-name>/status`. The status of a failed task includes the stack trace.
- The worker logs, by running `docker compose -f local/docker-compose.yml logs -f connect`.

When you finish, run `docker compose -f local/docker-compose.yml down -v` to stop the containers.

| Problem | Likely cause and resolution |
| --- | --- |
| The package check or upload fails because the package contains zero or more than one connector. The upload error says that the package must contain exactly one package configuration. | Eventstream found zero or several connectors that it could load. The connector isn't registered in `META-INF/services`. Without that file, Eventstream finds a connector only if its class name contains `Connector`. Other causes: the connector is abstract, it has no public no-argument constructor, its constructor or `config()` throws, `config()` returns null, a dependency JAR is missing, or a dependency ships its own connectors. Register exactly one concrete connector, and remove or exclude the other connector classes. |
| The upload succeeds, but the connector settings designer shows no settings or misses some settings. | The connector's `config()` returns an empty `ConfigDef`, or the connector reads settings that its `ConfigDef` doesn't declare. Many open-source connectors work this way. Declare the settings in `config()` and upload a new version, or add the missing settings manually in the designer after uploading. |
| The connector or its task fails with `ClassNotFoundException` or `NoClassDefFoundError`. | The class name is wrong, the class isn't registered in `META-INF/services`, or the ZIP file is missing the connector JAR or a dependency JAR. Some open-source connector packages leave out a driver or client library on purpose, for example `org.mariadb.jdbc.Driver` for a MariaDB connector. Find the JAR file that contains the missing class, add it to the ZIP file, and test the package locally with `-PluginZip` or `--plugin-zip` before you upload it again. Make sure the ZIP file includes all runtime dependencies, and that no two JAR files have the same name. |
| `NoSuchMethodError`, `ClassCastException`, or `LinkageError` occurs at startup. | The package bundles Kafka Connect plugin JARs, such as `connect-json`, whose classes load from the package instead of the runtime. Set Kafka Connect, Kafka clients, and SLF4J to the `provided` scope, or remove those JARs from the package. |
| The task fails with `Invalid schema type for ByteArrayConverter`. | The connector produces structured or string values, but **Data converter component** of the source's package version is **None** (`ByteArrayConverter`). None is also the default after a REST API upload. Select **JSON** (`JsonConverter`) in that version's settings, and then edit the source and publish the eventstream so that the source is redeployed with the new setting. Or change the connector to pass raw bytes through, and upload a new version. The source data preview still shows JSON in this case, because the preview doesn't use the package's data converter. |
| The eventstream source fails with "Connector validation failed, please retry the request." | The source configuration includes a `transforms` key. The custom stream connector doesn't support single message transforms (SMTs). Remove the key. For more information, see [Configuration and UI](custom-connector-design-guide-limitations.md#configuration-and-ui). Or the connector class has the same name as a connector that's built into Eventstream, such as a Debezium connector. Rename it, as described in [Repackage the connector if needed](#repackage-the-connector-if-needed). |
| Values arrive as Base64 strings instead of the original JSON. | The connector produces raw bytes, but **Data converter component** is **JSON** (`JsonConverter`). Select **None** (`ByteArrayConverter`). |
| The connector is running, but no records arrive, and the Kafka Connect log has no topic errors. | The source isn't reachable from the Docker container, or the credentials are wrong. A source on your computer is reachable as `host.docker.internal`, not `localhost`. Check the logs. |
| A run with `-PluginZip` or `--plugin-zip` fails in the package checks. | The ZIP file contains no source connector or more than one, or its connector isn't the `className` in your settings file. Fabric rejects the upload the same way. Keep one connector in the package, and set `className` to it. Folders in the ZIP file and bundled Kafka JAR files are only warnings. |
| The source shows **Running**, but no records arrive in the eventstream. Locally, the Kafka Connect log repeats `UNKNOWN_TOPIC_OR_PARTITION` warnings. | The connector writes to a topic other than the eventstream topic (`${es_topic}`). Topic auto-creation is off, and the runtime logs don't show an error. Make sure the `topic` setting is set to `${es_topic}`, and don't derive topic names from the source data. For Debezium CDC connectors, see [Send Debezium CDC records to the eventstream topic](#send-debezium-cdc-records-to-the-eventstream-topic). |

For more symptoms, such as replays, duplicates, or gaps after a restart, see the [troubleshooting section of the starter kit README](https://github.com/microsoft/fabric-event-streams/blob/main/Custom%20Stream%20Connector/starter-kit/README.md#troubleshooting).

## Use an AI coding agent

The starter kit's `AGENTS.md` file gives AI coding agents the platform rules, the files to change, and the definition of done. Codex, GitHub Copilot, and Cursor read it automatically. Claude Code and Gemini CLI read it through `CLAUDE.md` and `GEMINI.md`. Start the agent in the kit folder that contains `pom.xml`. Because the agent already follows these rules, your prompts only need to say what you want.

You can ask an agent to help with each stage in this article:

- Plan the connector, including the output format, source partitions, and offsets, before it writes any code.
- Develop the connector, or evaluate and repackage an open-source connector.
- Test the connector locally, and show the records in Kafka UI.
- Review the connector against the platform rules.
- Deploy the connector with the REST API, and list the connector settings to set in Fabric.
- Release a new package version.
- Reproduce a failure seen in Fabric locally, and explain the cause.

For example prompts for each stage, see [Work with an AI agent](https://github.com/microsoft/fabric-event-streams/blob/main/Custom%20Stream%20Connector/starter-kit/README.md#work-with-an-ai-agent) in the starter kit README. For a complete prompt that produced a working connector, see the [USGS earthquake example](https://github.com/microsoft/fabric-event-streams/blob/main/Custom%20Stream%20Connector/examples/usgs-earthquakes/README.md#build-this-with-an-ai-agent).

When you work with an AI coding agent:

- Review the generated code before you upload it. You're responsible for the connector that runs in your workspace.
- Never paste secrets, connection strings, or customer data into prompts.
- Don't let the agent weaken or skip the platform contract tests to make a build pass.

## Related content

- [Custom stream connector overview](custom-connector-overview.md)
- [Custom stream connector end-to-end workflow](custom-connector-end-to-end-workflow.md)
- [Custom stream connector design guidance and limitations](custom-connector-design-guide-limitations.md)
- [Upload and manage a custom stream connector](custom-connector-upload-manage.md)
- [Add a custom stream connector to an eventstream](add-custom-stream-connector.md)
- [Kafka Connect connector development guide](https://kafka.apache.org/documentation/#connect_development)
