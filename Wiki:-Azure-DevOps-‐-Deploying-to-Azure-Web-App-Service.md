### Welcome to the demoweb33 wiki!

Introduction: <br>
This project encompasses the development and deployment of a web application using Azure DevOps, with a focus on security and best practices for managing sensitive data. The application is hosted on Azure Web App Service and utilizes Azure SQL Server for database operations. A cornerstone of the project is the integration of Azure Key Vault for secure handling of connection strings and other sensitive configurations.

1. Code Preparation in Visual Studio 2022 <br>
Description: Begin by writing and editing your >Net Core Web App in Visual Studio.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/0c2fd18d-482d-4cf8-a329-cc2d2544fee8)

2. Pushing Code to GitHub <br>
Description: After editing, push your code to a GitHub repository.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/9dd87e7f-da9e-4c6b-9f14-a30b92f6b3ad)

3. Verifying Continuous Integration (CI) Success in Azure DevOps <br>
Description: Confirm that the CI pipeline in Azure DevOps runs successfully. Code is scanned for secrets using GitGuardian and Mend Bolt extension for security vulnerabilities.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/182c7fd8-bd78-4527-9b55-80fde46d1893)
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/97a158e9-738e-4f2f-a116-f351360040ac)

4. Verifying Continuous Deployment (CD) Success in Azure DevOps and deploying WebApp to App Service. <br>
Description: Confirm the successful execution of the CD pipeline in Azure DevOps.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/fe91c4f6-6a23-477c-a18d-8fa94e731d64)
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/eba6cada-958e-4e14-9dbe-578de9debd88)

5. Validating Deployment <br>
Description: Review Azure Web App configuration with the use of Key Vault to store SQL Connection string and Managed Identity configuration.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/b1702d45-e53d-4301-9f3d-4f34a1c6716c)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/d2fe895f-cb6c-41e3-9915-c1108ed9b783)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/e4ae75b2-f896-46b0-8b65-7cbd2111a4d7)

6. Validating SQL Data <br>
Description: Validate data in Employees table with an Azure SQL query. <br>
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/be3733a3-e7ae-423b-a860-ff112ad68ffe)

7. Validating Web App <br>
Description: Validate that Web App is online with correct data showing from the database.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/4a863cd6-d043-4a16-bf20-cd5833bf2c34)

Conclusion <br>
This comprehensive guide demonstrates the process for deploying an .Net Core Web App with integration with SQL Server, highlighting the effective use of Azure DevOps for automation and reliability.

This POC is base on the following tutorial: <br>
https://medium.com/@sumindaniro/use-azure-devops-to-deploy-an-azure-sql-database-2c79570829cf

