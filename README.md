# Azure end to end pipeline

## Introduction

This reference architecture explores building an end-to-end solution by ingesting the tables from on-premise SQL Server database using Azure Data Factory and then storing the data in Azure Data Lake. Azure databricks is used for data transformation. Microsoft Power BI is integrated with Azure synapse analytics to build an interactive dashboard. Azure Active Directory (AAD) and Azure Key Vaults are used for the monitoring and data governance.

![Data Pipeline](./research/images/pipeline.png)

## Pipeline development

The first step in developing a pipeline on Azure is to create a resource group that houses all the resources that will be used in the project. We can add resources as per our requirements on this resource group. In this project we'll start with a storage. This will have a hierarchical namespace. Next we'll create a databricks instance. Now, we need to register an app in order to have connection between the databricks instance and the created storage group. In Azure Active Directory (Azure AD), when you register an application (also known as creating an app registration), two important identifiers are generated: the Application (client) ID (also referred to as App ID) and the Directory (tenant) ID.

- **Application (client) ID (App ID)**:

The Application ID, commonly known as the App ID or Client ID, is a unique identifier assigned to your application during the registration process. It is used by your application to authenticate itself to Azure AD when making requests. Think of it as a public identifier for your application.

- **Directory (tenant) ID:**

The Directory ID, also known as the Tenant ID, is a unique identifier for the Azure AD directory to which the application belongs. In Azure AD, a tenant is a dedicated instance of the directory service that an organization receives when it signs up for an Azure account. The Tenant ID identifies the Azure AD directory that contains the application registration.
In summary:

App ID (Application ID): Identifies the application itself. This ID is public and can be distributed with the application.

Tenant ID (Directory ID): Identifies the Azure AD directory in which the application is registered. This ID is specific to the Azure AD directory and is not meant to be shared publicly.

These identifiers are crucial for authentication and authorization processes when interacting with Azure AD and other Azure services. When you configure authentication for your application, you often need to provide the App ID and Tenant ID to establish a trust relationship between your application and Azure AD. Additionally, these identifiers are commonly used when acquiring access tokens for accessing Azure resources on behalf of the application.

For service-principal authentication, keep the secret value outside notebooks and source control. The application and tenant IDs identify the principal/directory; the secret authorizes access. Prefer managed identity or scoped secrets references where supported.

## Overview of Azure Services used

### 1. Azure Data Factory

**Description:**
Azure Data Factory is a cloud-based data integration service that allows you to create data-driven workflows for orchestrating and automating data movement and data transformation. It enables seamless data orchestration and transformation at scale.

**Key Features:**
- **Data Pipelines:** Define and schedule data-driven workflows, known as pipelines.
- **Data Movement:** Efficiently move data between on-premises and cloud environments.
- **Data Transformation:** Transform and process data using compute services such as Azure HDInsight Hadoop, Spark, Azure Data Lake Analytics, and Azure Machine Learning.

---

### 2. Azure Synapse Analytics

**Description:**
Azure Synapse Analytics (formerly SQL Data Warehouse) is an integrated analytics service that brings together big data and data warehousing. It allows users to analyze large volumes of data with both on-demand and provisioned resources.

**Key Features:**
- **Data Warehousing:** Store and analyze large volumes of relational data with high-performance analytics.
- **Big Data Integration:** Integrate big data and data warehouse solutions for comprehensive analytics.
- **Security and Compliance:** Implement robust security features and comply with regulatory requirements.

---

### 3. Azure Databricks

**Description:**
Azure Databricks is a fast, easy, and collaborative Apache Spark-based analytics platform. It provides an environment for big data analytics and machine learning, fostering collaboration between data scientists, data engineers, and business analysts.

**Key Features:**
- **Unified Analytics Platform:** Collaborative environment for data preparation, exploration, and machine learning.
- **Scalability:** Easily scale resources to handle large datasets and complex analytics workloads.
- **Integration:** Seamless integration with other Azure services and popular data science tools.

---

### 4. Azure Data Lake

**Description:**
Azure Data Lake Storage is a scalable and secure data lake that allows organizations to store and analyze massive amounts of data in the cloud. It is designed for big data analytics and supports a wide range of analytics and machine learning workloads.

**Key Features:**
- **Scalability:** Store and analyze petabytes of data with ease.
- **Security and Compliance:** Implement fine-grained access controls and meet compliance standards.
- **Analytics:** Perform complex analytics using Azure Databricks, HDInsight, and other services.

---

### 5. Azure Active Directory

**Description:**
Azure Active Directory (Azure AD) is a comprehensive identity and access management service provided by Microsoft Azure. It helps your employees sign in and access resources, whether they are on-premises or in the cloud.

**Key Features:**
- **Single Sign-On (SSO):** Enable users to access multiple applications with a single set of credentials.
- **Multi-Factor Authentication:** Add an extra layer of security with multi-factor authentication.
- **Application Integration:** Integrate with thousands of pre-built applications and custom applications.

---

### 6. Azure Key Vaults

**Description:**
Azure Key Vault is a cloud service that safeguards cryptographic keys and secrets used by cloud applications and services. It helps secure sensitive information and simplifies key management.

**Key Features:**
- **Key Management:** Safely store and manage sensitive information like encryption keys, secrets, and certificates.
- **Access Control:** Control and monitor access to keys and secrets.
- **Integration:** Seamlessly integrate with Azure services and custom applications.

---

### 7. Power BI

**Description:**
Power BI is a suite of business analytics tools that enables organizations to visualize their data and share insights across the organization or embed them in an app or website.

**Key Features:**
- **Data Visualization:** Create interactive and compelling visualizations from various data sources.
- **Data Exploration:** Analyze data trends, patterns, and outliers.
- **Collaboration:** Share reports and dashboards with stakeholders and collaborate in real-time.


## Notes:

- In setting up storage, make sure to enable **hierarchical namespace** since enabling the Hierarchical Namespace in Azure Storage enhances data organization, improves compatibility with existing tools and frameworks, and provides benefits for big data analytics workloads. It is particularly useful for organizations dealing with large-scale data storage and processing requirements.
- Use the least privileged data-plane role or vault access policy appropriate to the task. Subscription ownership does not automatically grant secret data-plane permissions. Ask the administrator to provision access; do not grant yourself broad privileges.

## What is actually checked in

This repository includes the architecture diagrams, a Databricks OAuth configuration example ([mounting.ipynb](mounting.ipynb)) and a small MovieLens dataset with its [source attribution](data/raw/ml-latest-small/README.txt). It does not contain reproducible Azure Data Factory, Synapse, Power BI or infrastructure deployment definitions. Treat the diagram as an architectural learning artifact, not proof of a deployed end-to-end pipeline. The notebook defaults to a dry run and deliberately retrieves no credentials or mounts any storage until the explicit execute_mount flag is set in an approved workspace.

## Next reproducible milestone

Use the sample CSVs to demonstrate a network-free transformation with explicit keys, nullable-value rules and row-count checks. Then add infrastructure definitions and deployed smoke tests only if an authorized Azure account and budget are available. Document the cost and teardown steps before provisioning. Check the dataset terms before redistributing or deriving additional artifacts.
