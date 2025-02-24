The **Azure Data-Engineering-Space** section provides an overview of the resource group **data-engineering-space** in Azure. It lists all components within the group, describing their purpose and role in the project.

This section ensures transparency and highlights how each resource supports the data workflows and architecture.

#### **Purpose of this Section**

1.  **Documentation:** Provide a detailed inventory of all Azure resources within the resource group, including their configurations and dependencies.

2.  **Clarity:** Explain the purpose and functionality of each component and its integration with other services in the system.

3.  **Support:** Serve as a guide for managing, scaling, and troubleshooting resources within the Azure environment.

This section is essential for maintaining a clear understanding of the Azure infrastructure, ensuring proper utilization of resources, and supporting the effective implementation of the project's data engineering processes.

***

**Azure Resource Group Inventory**

https://portal.azure.com/#@dgda.onmicrosoft.com/resource/subscriptions/f7102a7d-f032-4b41-b58c-4aae6daf6146/resourceGroups/data-engineering-space/overview

| **Type** | **Name** | **Description** | **Location** |
| --- | --- | --- | --- |
| **Storage Account** | adls3p35yxu4cs67u | Azure Data Lake Storage Gen2 for data storage | West Europe |
| **SQL Database** | analytics-db | SQL database for analytics | West Europe |
| **SQL Server** | az-dgs-dev-dai-test-sqlsrv | SQL server for hosting databases | West Europe |
| **Data Factory (V2)** | az-dgs-dev-dai-test-adf | Azure Data Factory for data orchestration and pipelines | West Europe |
| **Databricks Service** | az-dgs-dev-dai-test-adb | Azure Databricks for data processing and transformation | West Europe |
| **Event Hubs Namespace** | az-dgs-dev-dai-test-eventhubs | Event Hubs for event streaming | West Europe |
| **Key Vault** | az-dgs-dev-dai-test-key | Key Vault for managing secrets | West Europe |
| **Front Door** | dgcl-afd | Front Door for global load balancing | Global |
| **Front Door WAF Policy** | afdwaf | WAF policy for application security | Global |
| **Front Door WAF Policy** | dgclwaf | Another WAF policy for application security | Global |
| **API Connection** | azureblob | API connection to Azure Blob storage | West Europe |
| **API Connection** | azureblob-1 | API connection to another Azure Blob storage | North Central US |
| **API Connection** | azureblob-2 | API connection to a third Azure Blob storage | West Europe |
| **API Connection** | azuredatalake | API connection for accessing Azure Data Lake | West Europe |
| **Logic App** | pipelines_metadata | Logic App for managing pipeline metadata | West Europe |
| **Logic App** | test | Logic App for testing purposes | West Europe |
| **Logic App** | ZallalPOSApi | Logic App for Point of Sale API integration | West Europe |
| **Logic App** | TokenService | Logic App for handling token services | West Europe |
| **Document Intelligence** | testdocumentocr | Document OCR service for automated data extraction | West Europe |
| **Recovery Services Vault** | vault-m46uxzo5 | Vault for backup and disaster recovery | West Europe |
| **API Management Service** | testapigtw | API gateway for managing APIs | West Europe |
