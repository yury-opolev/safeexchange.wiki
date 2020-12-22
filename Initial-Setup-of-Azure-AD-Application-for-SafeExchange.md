Here are steps how to create Azure AD Application, used for user authentication in web client and azure functions backend service.

Prerequisites:
  * Azure subscription

1. Open [Azure Portal](https://portal.azure.com/), go to **'Azure Active Directory'** -> **'App registrations'**. Click **'+ New Registration'**.

2. A page opens for new Azure AD application registration. Give it a **Name**, pick **'Accounts in this organizational directory'** in **'Supported account types'**. Click **'Register'**.

4. On a newly created application page, go to **'Authentication'**. Click **'+ Add a platform'**. Choose **'Single Page Applications'**. Set **'Redirect Uri'** to **'https://localhost:44325/authentication/login-callback'** (this URI is used for development). Click **'Configure'**.

5. On the same application page, go to **'Expose an API'**. Next to **'Application ID URI'** click **'Set'**. Accept the default value and click **'Save'**.

6. On the same application page, go to **'Expose an API'**. Click **'Add a scope'**. Set **'Scope name'** to **'user_impersonation'**. Set **'Admin consent display name'** to **'Access SafeExchange as a user'**. Set **'Admin consent description'** to **'Allow the application to access SafeExchange on behalf of the signed-in user.'**.

7. On the same application page, go to **'API permissions'**. Make sure **'User.Read'** permission is present for **'Microsoft Graph'**. Click **'Add a permission'**. Choose **'My APIs'**. Choose you own application, type of permissions: **'Delegated permissions'**, and a scope: **'user_impersonation'**. Click **'Add permissions'**. New permission is added to the list of permissions. Click **'Grant admin consent'**. Status should change from **'Not granted'** to **'Granted'**.
