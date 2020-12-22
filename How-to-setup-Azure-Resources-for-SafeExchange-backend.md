  Function App is used as backend API service in SafeExchange. In order to work properly, it needs a specific setup, where it is accessible for users with Azure AD Application, and where it can access Azure KeyVault.

  All sensitive data is stored in Azure KeyVault, buit it is not accessible to users directly. Instead, an Azure Function App is used to access it. Azure Function has kind of an 'authorization layer', where it has a set of permissions. In order to access secret value, a user must have a specific permission registered in Azure Function App.

  * First, it is needed to create a **Azure KeyVault** with **RBAC permissions setup**.
  * Next, it is needed to create **Azure Function App** with **Managed Identity**, and set it up, so it can access Azure keyVault. The Function App also needs to be set up for **Azure AD authentication**, so users can access it.

**Azure KeyVault** setup:
  1. Go to Azure portal, an click **'+ Create a resource'**. On a **New** page type **'keyvault'**, and choose **'Key Vault'**. Click **'Create'** button.
  2. Give it a **Name**, and click **'Review and create'** button. Then click **'Create'**. It will take some time to deploy that resource. After it is deployed, click **'Go to resource'** button.
  3. In a newly create Azure Key Vault, go to **'Access Policies'**. Choose **'Permission Model'** - **'Azure role-based access control (preview)'**. Click **'Save'**.
  4. Now Azure Key Vault is setup to use as Safe Exchange secrets storage. Note down **'Vault URI'** on **'Overview'** section.

**Azure Function App** setup:
  1. Go to Azure portal, an click **'+ Create a resource'**. On a **New** page type **'function'**, and choose **'Function App'**. Click **'Create'** button.
  2. Give it a **Function App name**, select **'Runtime Stack'** as **'.NET Core'**, set **'Version'** to **'3.1'**, and click **'Review and create'** button. Then click **'Create'**. It will take some time to deploy that resource. After it is deployed, click **'Go to resource'** button.
  3. In a newly create Azure Function App, go to **'Authentication / Authorization'**, and set **'App Service Authentication'** **'On'**. Set **'Action to take when request is not authenticated'** to **'Login with Azure Active Directory'**. Click on **'Azure Active Directory'** line, set **'Advanced'** in **'Management mode'**. Set 'Client Id' value to Azure AD App **'Client Id'**, registered as a prerequisite ( [How to set it up](https://github.com/yury-opolev/safeexchange/wiki/Initial-Setup-of-Azure-AD-Application-for-SafeExchange) ). Click **'Ok'**. Then click **'Save'**.
  4. Open **'Identity'** section. On a **'System Assigned'** tab, set **'Status'** **'On'**. Click **'Save'**. After Managed Identity is created, **'Azure role assignments'** button will appear. Click it.
  5. On **'Azure role assignments'** page, click **'+ Add role assignment'**. Set **'Scope'** to **'Key Vault'**. In a **'Resource'** field, select your Key Vault. In a 'Role' field, select **'Key Vault Secrets Officer'**. Click 'Save'.
  6. Go to your Azure Function App page again. In a **'Configuration'** section, add a new **Application Setting**. Give it a name **'STORAGE_KEYVAULT_BASEURI'** and a value of the Key Vault **'Vault URI'** (can be seen on Azure Key Vault's **'Overview'** page).
  7. Go to **'CORS'** section, and add **'https://localhost:44317'** value to the list. Click **'Save'**. This is needed for local development. Later we will add Web client URL here as well.

