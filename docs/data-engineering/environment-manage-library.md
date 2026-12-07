---
title: Manage libraries in Fabric environments
description: Learn how to add, update, and manage public and custom libraries in Microsoft Fabric environments.
ms.reviewer: shuaijunye
ms.topic: how-to
ms.date: 12/21/2026
ms.search.form: Manage libraries in Environment
ai-usage: ai-assisted
---

# Manage libraries in Fabric environments

Microsoft Fabric environments provide flexible configuration for running Spark jobs. Libraries provide reusable code for notebooks and Spark job definitions. In addition to built-in libraries that come with each Spark runtime, you can install public and custom libraries in Fabric environments.

> [!NOTE]
> Navigate to the workspace where your environment is located, and select your environment.
> Library management options are located in the left navigation pane. If you don't have an environment created, see
> [Create, configure, and use an environment in Fabric](create-and-use-environment.md).

## Built-in libraries

In Fabric, each runtime version comes preloaded with a curated set of built-in libraries that are optimized for performance, compatibility, and security across Python, R, Java, and Scala. The **Built-in** libraries page in the environment lets you browse and search these preinstalled libraries based on the selected runtime.

These libraries are installed by default in every environment and can't be changed. They're available if you run your notebook or Spark job definition in this environment.

To view the list of preinstalled packages and their versions for each runtime, see [Apache Spark runtimes in Fabric](runtime.md).

> [!NOTE]
> Per-notebook approaches such as the notebook Resources folder and inline install commands (for example, `%pip install` or `%conda install` in a code cell) are manual, session-scoped, or notebook-scoped, and aren't affected by environment publishing. Use them for quick, one-off library additions during interactive development.

> [!IMPORTANT]
> Fabric supports different ways to manage packages. For more options and **best practices**, see [Manage Apache Spark libraries in Fabric](library-management.md).
> If your workspace uses networking features such as **Workspace outbound access protection** or **Managed VNets**, access to public repositories such as PyPI is blocked. For guidance, see [Manage libraries with limited network access in Fabric](environment-manage-library-with-outbound-access-protection.md).
> If the built‑in library versions don’t meet your needs, you can override them by specifying the desired version in the external repository section or by uploading your own custom packages.

## External repositories

You can add libraries from public repositories like PyPI, Conda, and Maven, or from private repositories. The source and publish mode options differ depending on the repository type. When you add a library, you select a publish mode (Full or Quick). For details on how each mode works, see [Select publish mode for libraries](#select-publish-mode-for-libraries).

:::image type="content" source="media\environment-library-management\environment-library-management-external-repositories-library.png" alt-text="Screenshot that shows the environment External repositories Libraries screen." lightbox="media\environment-library-management\environment-library-management-external-repositories-library.png":::

### Add a library from a public Python repository

Public repositories let you install packages from PyPI or Conda. 

1. In the **External repositories** tab, select **Add library**.

1. Select **Add library from public repository**.

1. Select the source (PyPI or Conda).

1. Enter the library name in the search box. As you type, the search box suggests popular libraries, but the list is limited. If you don't see your library, enter its full name.

    :::image type="content" source="media\environment-library-management\environment-library-management-external-repositories-public.png" alt-text="Screenshot that shows the process of adding a library from a public repository." lightbox="media\environment-library-management\environment-library-management-external-repositories-public.png":::

   If the search finds the library name, you see the available versions.

1. Select the version and then save and publish your environment.

### Add library from Maven
Fabric supports installing libraries directly from Maven repositories. To use this feature, create a [POM file](https://maven.apache.org/guides/introduction/introduction-to-the-pom.html) that lists the Maven dependencies you want to install, and upload it to the Environment.


1. In the **External repositories** tab, select **Import pom.xml**.

1. Select the pom.xml file from your local directory.

1. Save and publish your environment.

An environment holds one `pom.xml` file. Importing a new file replaces the existing one completely; Fabric doesn't merge dependency entries. To change dependencies, edit your local `pom.xml` and import it again.

By default, Fabric resolves dependencies from Maven Central. To use other public repositories, declare them in the `<repositories>` section with a literal HTTPS URL. Don't put credentials, tokens, or query strings in the POM. To install packages from a repository that requires authentication, see [Add Maven libraries from a private repository](#add-maven-libraries-from-a-private-repository).

> [!NOTE]
>
> - Importing pom.xml is supported only in Spark 4.0 and later.
> - Importing pom.xml is supported only in Full mode. In this mode, Fabric performs dependency resolution and conflict detection for Maven packages. If any library is incompatible with the runtime, you see an error after publishing.
> - Importing pom.xml isn't supported in workspaces with Outbound Access Protection enabled. In these workspaces, download the required libraries from Maven and upload them as custom libraries instead.
> - Fabric validates the `pom.xml` file when you import it. Import fails if the file isn't well-formed XML, is larger than 1 MB, has invalid project coordinates, or declares a repository with embedded credentials. A successful import doesn't confirm that the dependencies exist; Fabric resolves them when you publish.

### Add a library from a private repository

Private repositories let you install packages by using pip or conda.

1. In the **External repositories** tab, select **Add library**.

1. Select **Add library from private repository**.

1. Select the source (pip or conda).

1. Enter the library name and version. Ensure you enter the **library name and version accurately**, because searching libraries in private repositories as you type isn't supported. Incorrect package information causes publishing to fail.

### Add libraries from an Azure Artifact Feed

You can scope Azure Artifact Feeds to either a project (private) or an organization (public). Fabric supports both scopes. Regardless of the feed's visibility in Azure DevOps, Fabric always connects through an authenticated Data Factory connection, so you need to set up a connection even for public feeds.

> [!NOTE]
> Installing Python libraries from Azure Artifact Feed is supported in Spark 3.5 and later. Installing Maven libraries from Azure Artifact Feed requires Runtime 2.0 (Spark 4.1) or later; see [Add Maven libraries from a private repository](#add-maven-libraries-from-a-private-repository). Azure Artifact Feed isn't supported in workspaces with Private Link or outbound access protection enabled.

#### Set up a connection for your Azure Artifact Feed

Environment doesn't store credentials directly. Instead, you create a connection through [Data Factory Connector](/fabric/data-factory/connector-overview) and reference it by connection ID in a YML file. Learn more about [Azure Artifact Feed](/azure/devops/artifacts/quickstarts/python-packages).

1. Select the **Settings** gear icon in the top-right corner of the Fabric portal, and then select **Manage connections and gateways**.

    :::image type="content" source="media\environment-library-management\external-library-connector-in-setting.png" alt-text="Screenshot that shows the entrypoint of the environment External repositories connectors." lightbox="media\environment-library-management\external-library-connector-in-setting.png":::

1. Create a new connection. Select **+ New** and then select **Cloud** as the type and choose **Azure Artifact Feed (Preview)** as the connection type.

    :::image type="content" source="media\environment-library-management\external-library-connector-new-cloud.png" alt-text="Screenshot that shows an example of creating a new cloud connection with Azure Artifact Feed (Preview) selected." lightbox="media\environment-library-management\external-library-connector-new-cloud.png":::

1. Enter the feed URL in either of these forms:

    ```YAML
    https://pkgs.dev.azure.com/{organization}/{project}/_packaging/{feed}/pypi/simple/
    https://{organization}.pkgs.visualstudio.com/{project}/_packaging/{feed}/pypi/simple/
    ```

1. Grant access on the feed through **personal access token (PAT)** or through [workspace identity](/fabric/security/workspace-identity)
    - For PAT token mode, generate a PAT (in ADO → User Settings → Personal Access Tokens) with **Packaging: Read** scope. Add the PAT-owner user to the feed with **Feed Reader** role under Feed → Settings → Permissions.
    - For [workspace identity](/fabric/security/workspace-identity) mode, workspace admin enables Workspace Identity in Workspace settings → **Workspace identity** → **+ Workspace identity**. In the ADO feed, locate **Feed settings** → **Permissions** → **Add users/groups**, add the workspace identity (named the same as the workspace) with at least **Feed Reader** role.

1. Select **Allow Code-First Artifacts like Notebooks to access this connection (Preview)**.

    :::image type="content" source="media\environment-library-management\external-library-connector-example.png" alt-text="Screenshot that shows an example of creating a new connector screen." lightbox="media\environment-library-management\external-library-connector-example.png":::

1. Select **Create** to save the connection. You should see it in the connection list.
1. Record the connection ID after creation. You need it in the next step.

#### Prepare and upload a YML file

Create a YML file that lists the packages you want to install and references the connection ID instead of the feed URL and credentials. Fabric uses the connection ID to authenticate and pull packages from your feed at publish time.

A standard pip configuration references the feed URL and credentials directly:

```YAML
dependencies:
  - pip:
    - fuzzywuzzy==0.18.0
    - wordcloud==1.9.4
    - --index-url <URL_TO_THE_AZURE_ARTIFACT_FEED_WITH_AUTH>
```

For Fabric, replace the URL with the connection ID you recorded earlier:

```YAML
dependencies:
  - pip:
    - fuzzywuzzy==0.18.0
    - wordcloud==1.9.4
    - --index-url <YOUR_CONNECTION_ID>
```

Upload the YML file directly to the environment, or switch to **YML editor view** and paste the content. When you publish the environment, Fabric reads the packages from your feed and persists them. If you update packages in your Azure Artifact Feed, **republish the environment** to pick up the latest versions.

> [!NOTE]
>
> - In the **List view**, you can add, remove, or edit libraries from existing feed connections. To add, remove, or edit a feed connection itself, switch to the **YML editor view** and update the YML file directly.
> - You can specify **multiple feeds** in the YML file. Fabric searches them in the order listed until the package is found. Public repositories such as PyPI and Conda are searched last automatically, even if they aren't included in the YML file.
> - If a package in the YML file can't be found in any of the listed feeds, publishing fails. Double-check the package name and version before publishing.

### Add libraries from JFrog Artifactory

You can install packages from a private JFrog Artifactory repository by creating a Data Factory connection and referencing its connection ID in a YML file.

> [!NOTE]
> Installing libraries from JFrog Artifactory requires Runtime 2.0 (Spark 4.1) or later.
> It's not supported in workspaces with Private Link or outbound access protection (OAP) enabled. For alternatives, see[Manage libraries with limited network access in Fabric](environment-manage-library-with-outbound-access-protection.md).
> PyPI, Conda, and Maven packages are supported, and you must use **Full** publish mode.
> For Maven packages, see [Add Maven libraries from a private repository](#add-maven-libraries-from-a-private-repository).

#### Set up a connection for JFrog Artifactory

1. Select the **Settings** gear icon in the top-right corner of the Fabric portal, and then select **Manage connections and gateways**.

1. Create a new connection. Select **+ New**, select **Cloud** as the type, and choose **JFrog Artifactory (Preview)** as the connection type.

1. Enter the JFrog Artifactory repository URL. For example:

    ```text
    https://{organization}.jfrog.io/artifactory/{repository}
    ```

1. For the authentication method, select the expected mechanism.

   For a Conda repository, provide both a username and a token in the connection.

1. Select **Allow Code-First Artifacts like Notebooks to access this connection (Preview)**.

    :::image type="content" source="media\environment-introduction\environment-jfrog-artifactory.png" alt-text="Screenshot that shows a JFrog Artifactory cloud connection with an access token and the code-first artifacts option." lightbox="media\environment-introduction\environment-jfrog-artifactory.png":::

1. Select **Create** to save the connection, and then record its connection ID.

#### Prepare and upload a YML file

In your YML file, reference the connection ID as the index URL instead of including the repository URL and access token:

```YAML
dependencies:
  - pip:
    - fuzzywuzzy==0.18.0
    - wordcloud==1.9.4
    - --index-url <YOUR_CONNECTION_ID>
```

Only the bare connection ID is supported for a JFrog Artifactory index or channel.
Don't embed a username or token before the host in an `--index-url` URL. Fabric rejects
custom index or channel URLs with embedded credentials with the error
"Custom index/channel URLs must not embed credentials". Store credentials in the connection
instead.

Upload the YML file directly to the environment, or switch to **YML editor view** and paste the content. When you publish the environment, Fabric reads the packages from your repository and persists them. Republish the environment to pick up package updates.

### Add Maven libraries from a private repository

You can install Java and Scala libraries from a private Maven repository in Azure Artifacts or JFrog Artifactory. As with Python feeds, the environment doesn't store credentials. You create a Data Factory connection and reference its connection ID in your `pom.xml` file. When you publish, Fabric resolves the requested libraries and their transitive dependencies through that connection.

> [!NOTE]
>
> - Private Maven repositories require Runtime 2.0 (Spark 4.1) or later and **Full** publish mode.
> - Private Maven repositories aren't supported in workspaces with Private Link, outbound access protection (OAP), or data exfiltration protection enabled. For alternatives, see [Manage libraries with limited network access in Fabric](environment-manage-library-with-outbound-access-protection.md).

#### Supported connections

| Connection type | Repository URL | Supported authentication |
|---|---|---|
| **Azure Artifact Feed (Preview)** | `https://pkgs.dev.azure.com/{organization}/{project}/_packaging/{feed}/maven/v1`, or `https://{organization}.pkgs.visualstudio.com/{project}/_packaging/{feed}/maven/v1`. Omit `{project}/` for an organization-scoped feed. | Personal access token (PAT) with **Packaging: Read** scope, or [workspace identity](/fabric/security/workspace-identity) with at least the **Feed Reader** role on the feed. |
| **JFrog Artifactory (Preview)** | `https://{organization}.jfrog.io/artifactory/{repository}` | Username and password, or username and access token. The user must have read access to the repository. |

Use the Maven endpoint of the repository. A Python endpoint, such as an Azure Artifacts `/pypi/simple/` URL or a JFrog `/api/pypi/` URL, fails at publish. A JFrog connection that uses a token without a username isn't supported for Maven, and workspace identity isn't supported for JFrog Artifactory.

#### Set up the connection

1. Select the **Settings** gear icon in the top-right corner of the Fabric portal, and then select **Manage connections and gateways**.

1. Select **+ New**, select **Cloud** as the type, and choose **Azure Artifact Feed (Preview)** or **JFrog Artifactory (Preview)** as the connection type.

1. Enter the Maven repository URL in one of the formats from the previous table.

1. Select a supported authentication method and enter its credentials. For workspace identity, grant the workspace identity access to the feed first, as described in [Set up a connection for your Azure Artifact Feed](#set-up-a-connection-for-your-azure-artifact-feed).

1. Select **Allow Code-First Artifacts like Notebooks to access this connection (Preview)**.

1. Select **Create** to save the connection, and then record its connection ID.

#### Reference the connection in your pom.xml file

Add a `<repository>` entry for each private repository. Set `<id>` to the connection ID (a GUID), and don't include a `<url>` element. Fabric gets the URL and credentials from the connection. Declare your dependencies with standard Maven coordinates. The `pom.xml` file can contain only dependency and repository declarations.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.contoso.analytics</groupId>
  <artifactId>analytics-environment</artifactId>
  <version>1.0.0</version>
  <repositories>
    <repository>
      <id><YOUR_AZURE_ARTIFACTS_CONNECTION_ID></id>
    </repository>
    <repository>
      <id><YOUR_JFROG_CONNECTION_ID></id>
    </repository>
    <repository>
      <id>contoso-public</id>
      <url>https://packages.contoso.com/maven/releases</url>
    </repository>
  </repositories>
  <dependencies>
    <dependency>
      <groupId>com.contoso.shared</groupId>
      <artifactId>shared-utils</artifactId>
      <version>2.0.0</version>
    </dependency>
  </dependencies>
</project>
```

Import the `pom.xml` file as described in [Add library from Maven](#add-library-from-maven), and then publish the environment. Republish to pick up new package versions from your repository.

This connection ID syntax is specific to Fabric. A standalone Maven build can't use this `pom.xml` file unless you supply the repository URLs and credentials separately.

#### How Fabric resolves Maven repositories

- Fabric searches repositories in the order you declare them in the `pom.xml` file. Maven Central is searched last, unless you declare it explicitly with the reserved `central` ID.
- If a package isn't found in a repository, Fabric tries the next one. If a connection can't be resolved, or authentication or authorization fails, publishing fails instead of silently skipping that repository.
- Each repository receives only the credentials from its own connection.
- Transitive dependencies must be available from a repository that's declared in your `pom.xml` file. Fabric blocks repositories that are declared only inside dependency POM files.
- Fabric doesn't follow HTTP redirects from private repositories. Use the repository's final URL in the connection.
- Repository IDs must be unique. Repository URLs can't contain credentials or property references such as `${repo.url}`.
- When the `pom.xml` file declares a private repository, public repository entries must also use a literal HTTPS URL without query strings or fragments, and the `central` ID can point only to Maven Central.
- Fabric doesn't modify your `pom.xml` file or add credentials to it. Exporting the file returns it as you uploaded it.

#### Troubleshoot private Maven repositories

If publishing fails, check the error in the publish details.

| Error | Cause and resolution |
|---|---|
| `MAVEN_POM_INVALID` | The `pom.xml` file breaks a repository rule, such as a private repository entry with a `<url>` element, a repository without a valid ID, a duplicate ID, or embedded credentials. Fix the file and import it again. |
| `MAVEN_PRIVATE_REPOSITORY_INVALID_ENDPOINT` | The connection URL isn't a supported Maven endpoint. Update the connection to use a URL format from [Supported connections](#supported-connections). |
| `MAVEN_PRIVATE_REPOSITORY_INVALID_CREDENTIAL` | The connection uses an unsupported authentication method, such as a token without a username for JFrog Artifactory. Update the connection authentication. |
| `MAVEN_PRIVATE_REPOSITORY_AUTH_FAILED` | The repository rejected the credentials. Check that the token isn't expired or revoked and that the identity has read access to the repository. |
| `MAVEN_PRIVATE_REPOSITORY_NOT_FOUND` | The repository doesn't exist at the connection URL. Check the organization, project, feed, or repository name. |
| `MAVEN_PRIVATE_REPOSITORY_REDIRECTED` | The repository returned a redirect. Use the final repository URL in the connection. |
| `MAVEN_DEPENDENCY_NOT_FOUND` | A dependency wasn't found in any declared repository. Check the coordinates and make sure the package and its dependencies are published to one of your repositories. |
| `MAVEN_UNDECLARED_REPOSITORY_BLOCKED` | A dependency requires a repository that isn't declared in your `pom.xml` file. Add the repository to the `<repositories>` section. |
| `MAVEN_PRIVATE_REPOSITORY_DEP_UNSUPPORTED` | The workspace has data exfiltration protection enabled. Upload the required JAR files as custom libraries instead. |
| `MAVEN_PRIVATE_REPOSITORY_UNAVAILABLE` or `MAVEN_NETWORK_ERROR` | The repository was temporarily unreachable. Publish the environment again. If the error persists, check the repository's service status. |
| `MAVEN_CLASSPATH_CONFLICT` | A resolved library conflicts with a built-in runtime library. Remove the conflicting dependency or choose a version that's compatible with the runtime. |

If the connection ID can't be resolved, check that the connection exists, that you have access to it, and that **Allow Code-First Artifacts like Notebooks to access this connection (Preview)** is selected.

### Manage external libraries

After you add external libraries, you can manage them from the **External repositories** section.

- **Filter** – Use a package name as a keyword to filter the external libraries list.
- **Update** – Select a library to update its **name**, **version**, or **source type** in List view. In YML editor view, you can also update the **Azure Artifact Feed** or **JFrog Artifactory** connection ID.
- **Delete** – Hover over a library row to see the **Delete** option, or select multiple libraries and then select **Delete**. You can also remove libraries by using the **YML editor view**.
- **View dependencies** – Hover over a public repository library and select **View Dependencies** to fetch its dependency tree. Dependency information isn't available for private libraries or libraries from Azure Artifact Feed or JFrog Artifactory.
- **Export to .yml** – Export the full external library list to a `.yml` file and download it to your local directory.
- **Maven libraries** – The imported `pom.xml` file appears as one entry in the external libraries list. To change Maven dependencies, import an updated `pom.xml` file. To remove all Maven dependencies, delete the `pom.xml` entry.

## Custom libraries

Custom libraries refer to code built by you or your organization. Fabric supports custom library files in `.whl`, `.py`, `.jar`, and `.tar.gz` formats. As with external libraries, you choose a publish mode (Full or Quick) when you upload custom packages. For details, see [Select publish mode for libraries](#select-publish-mode-for-libraries). 

> [!NOTE]
> Fabric supports only `.tar.gz` files for R language. Use the `.whl` and `.py` file format for Python language.

Use the **Upload** and **Download** buttons in the **Custom** libraries page to add libraries from your local directory or download them locally. 

:::image type="content" source="media\environment-library-management\env-library-management-custom-library.png" alt-text="Screenshot that shows the environment Custom Libraries screen." lightbox="media\environment-library-management\env-library-management-custom-library.png":::

To delete a library, hover over its row and select the trash icon, or select multiple libraries and then select **Delete**.

## Select publish mode for libraries

When you add external or custom libraries, choose a publish mode. **Full mode** is available for all library sources and workload types. **Quick mode** is available for public repositories and most custom library formats, but only when running notebooks.

:::image type="content" source="media\environment-library-management\environment-library-management-different-mode.png" alt-text="Screenshot that shows the different modes in the library management screen." lightbox="media\environment-library-management\environment-library-management-different-mode.png":::

The following table shows which publish mode each library source supports.

| Library source | Full mode | Quick mode |
|---|---|---|
| Public repository (PyPI/Conda) | Yes | Yes |
| Private repository (pip/conda) | Yes | No |
| Azure Artifact Feed | Yes | No |
| JFrog Artifactory | Yes | No |
| Maven (`pom.xml`), including private Maven repositories | Yes | No |
| Custom `.whl`, `.py`, `.tar.gz` | Yes | Yes |
| Custom `.jar` | Yes | No |

### Choose the right mode for your needs

Use dependency complexity and workload type to decide which mode fits.

- **Full mode** resolves dependencies, validates compatibility, and creates a stable library snapshot during publish. That snapshot deploys when a new session starts. Use it for larger dependency sets (for example, more than 10 packages), production workloads, and pipelines. Publish typically takes 3 to 6 minutes; session startup adds 1 to 3 minutes for dependency deployment, depending on dependency size. To maintain a stable snapshot while achieving approximately 5-second session starts, use Full mode together with a [custom live pool](custom-live-pools-overview.md).
- **Quick mode** skips dependency processing during publish and installs packages at notebook session startup instead. Use it for lighter dependency sets, rapid iteration, and early-stage experimentation. Publish completes in about 5 seconds; library installation occurs at session start.

You can mix modes during development. A common pattern is to iterate in quick mode, then move validated dependencies to full mode for a stable production snapshot. You can also keep an existing full mode snapshot unchanged and layer new test packages in quick mode - the full mode snapshot deploys first, then quick mode packages install on top.

### Mode limitations and behavior

Keep these constraints in mind when working with publish modes.

- Quick mode works only with notebooks, not Spark job definitions.
- To move a custom library between modes, download the file, remove it from the current mode, then upload it to the target mode. Direct transfers between modes aren't supported.
- Installation logs don't appear in the notebook. Use **Monitoring (Level 2)** to track progress and troubleshoot.
- When both modes contain packages, the full mode snapshot applies first. Quick mode packages install on top and override any full mode package with the same name.
- When duplicate packages exist across modes, Quick mode versions override Full mode versions only for the current notebook session. Starting a new session re-applies the Full mode snapshot first, then Quick mode packages install on top.
- Quick mode packages install when the first code cell for that language runs. For example, Python packages install when the first Python cell runs, and R packages install when the first R cell runs.

## Related content

- [Create, configure, and use an environment in Fabric](create-and-use-environment.md)
- [Manage Apache Spark libraries in Fabric](library-management.md)
