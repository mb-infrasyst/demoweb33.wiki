### Welcome to the demoweb33 wiki!

Introduction: <br>
This project is focused on developing and deploying a secure web application using Azure DevOps. Key features include hosting on Azure Web App Service, database management via Azure SQL Server, and the strategic use of Azure Key Vault for secure management of sensitive data and configurations.

1. Code Preparation in Visual Studio 2022
Description: Initiate by crafting your .Net Core Web App in Visual Studio. This phase involves writing and refining the codebase.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/0c2fd18d-482d-4cf8-a329-cc2d2544fee8)

2. Pushing Code to GitHub <br>
Description: Following code development, synchronize your project with a GitHub repository, ensuring version control and remote accessibility.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/9dd87e7f-da9e-4c6b-9f14-a30b92f6b3ad)

3. Continuous Integration (CI) Verification in Azure DevOps <br>
Description: Ensure the CI pipeline in Azure DevOps functions seamlessly. The code undergoes a thorough check for secrets using GitGuardian, and security vulnerabilities are scanned using Mend Bolt extension.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/182c7fd8-bd78-4527-9b55-80fde46d1893)
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/97a158e9-738e-4f2f-a116-f351360040ac)

4. Continuous Deployment (CD) Verification and WebApp Deployment <br>
Description: Confirm successful execution of the CD pipeline in Azure DevOps and the subsequent deployment of the WebApp to the Azure App Service.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/fe91c4f6-6a23-477c-a18d-8fa94e731d64)
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/eba6cada-958e-4e14-9dbe-578de9debd88)

5. Deployment Validation <br>
Description: Review and confirm the Azure Web App configuration, particularly the integration with Key Vault for SQL Connection string management and Managed Identity setup.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/b1702d45-e53d-4301-9f3d-4f34a1c6716c)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/b92e9b69-2d9c-4aed-a833-0a8717278778)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/d2fe895f-cb6c-41e3-9915-c1108ed9b783)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/e4ae75b2-f896-46b0-8b65-7cbd2111a4d7)

6. SQL Data Validation <br>
Description: Perform validation checks on the data within the Employees table using Azure SQL queries. <br>
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/be3733a3-e7ae-423b-a860-ff112ad68ffe)

7. Web App Verification <br>
Description: Ensure that the Web App is operational and displays the correct data from the database.
![image](https://github.com/mb-infrasyst/demoweb33/assets/45152194/0ea49a25-930d-4cb3-a835-b9acc7e26db7)


Conclusion: <br>
This guide comprehensively outlines the steps for deploying a .Net Core Web App with SQL Server integration, emphasizing the effective use of Azure DevOps for streamlined automation and enhanced reliability.


