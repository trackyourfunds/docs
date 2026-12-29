# Setting up Azure Function deployment

This is how Azure Functions are deployed at TYF. Each function's repository has a GitHub Action
named **deploy-azure** that builds the project and deploys it to its function app when an
administrator clicks **Run workflow**.

The MySchoolBucks function
([tyf-myschoolbucks-azurefunction](https://github.com/trackyourfunds/tyf-myschoolbucks-azurefunction))
is the worked example throughout. To set up another function, follow the same steps with its own
values.

Steps 1 to 6 are done once per function. After that, only [Deploying](#deploying) is needed.

## Before you start

You need:

- The function's code in a GitHub repository in the `trackyourfunds` organization.
- The function app already created in Azure, on a plan that supports the project's .NET version.
  For .NET 10, the Linux Consumption plan does not.
- Permission to create app registrations in Microsoft Entra ID.
- **Owner** or **User Access Administrator** on the function app, to assign a role.
- Admin access to the GitHub repository, to see its settings in step 3.

## Values to collect

Fill in this table for your function as you go. The steps below refer to these names in angle
brackets, such as `<function-app>`: replace the whole placeholder, including the brackets.

| Placeholder | What it is | MySchoolBucks example | Where it comes from |
| --- | --- | --- | --- |
| `<repo>` | Repository name | `tyf-myschoolbucks-azurefunction` | GitHub |
| `<function-app>` | Function app name | `myschoolbucks` | Step 1 |
| `<subscription-id>` | Azure subscription holding the app | `f5375601-6a9b-4a53-a799-5dc2df6c3257` | Step 1 |
| `<tenant-id>` | TYF's Entra ID tenant | `ee6aae78-b527-489b-a885-aa56a436f032` | Step 1 |
| `<app-registration>` | Identity GitHub signs in as | `github-deploy-myschoolbucks-function` | Step 2 |
| `<client-id>` | The app registration's client ID | `4ac7fa5b-f774-44ff-b948-03d1d879b026` | Step 2 |
| `<organization-id>` | GitHub's ID for `trackyourfunds` | `66381555` | Step 3 |
| `<repo-id>` | GitHub's ID for the repository | `1516915775` | Step 3 |
| `<subject>` | What GitHub identifies itself as | `repo:trackyourfunds@66381555/tyf-myschoolbucks-azurefunction@1516915775:environment:production` | Step 3 |
| `<project-file>` | The project to publish | `MySchoolBucks.csproj` | The repository |
| `<dotnet-version>` | .NET SDK version | `10.0.x` | `TargetFramework` in the project file |

These are identifiers, not passwords. No password, client secret or publish profile is used.

**Naming:** call the app registration `github-deploy-<function-app>-function`. Give each function
its own, so that its access is limited to its own function app and can be removed on its own.

## Step 1: Find the function app values

1. Sign in to the [Azure portal](https://portal.azure.com).
2. Open the function app. On **Overview**, note its name and **Subscription ID**.
3. Open **Microsoft Entra ID > Overview** and note the **Tenant ID**.

![function app Overview page](Azure_Function_Deploy_Images/image_001.png)

![Microsoft Entra ID Overview page](Azure_Function_Deploy_Images/image_002.png)

## Step 2: Create the app registration

This is the identity GitHub uses to sign in to Azure.

1. Go to **Microsoft Entra ID > App registrations > New registration**.
2. Enter the name `<app-registration>`
   (MySchoolBucks: `github-deploy-myschoolbucks-function`).
3. Leave the other settings as they are and click **Register**.
4. On its **Overview** page, copy the **Application (client) ID**.

![New registration form](Azure_Function_Deploy_Images/image_003.png)

![app registration Overview page with the client ID](Azure_Function_Deploy_Images/image_004.png)

## Step 3: Add the federated credential

This lets GitHub sign in as the app registration without a stored password.

First get the subject for your repository:

1. Open the function's repository on [github.com](https://github.com/trackyourfunds).
2. Go to **Settings > Actions > OIDC**.
3. Copy the **Default subject claim prefix**.

![repository OIDC settings page with the subject claim prefix](Azure_Function_Deploy_Images/image_012.png)

The prefix has this form, with GitHub's ID after each name:

```text
repo:trackyourfunds@<organization-id>/<repo>@<repo-id>
```

Note both numbers. The repository ID is different for every repository.

Then, in the Azure portal:

1. In the app registration, open **Certificates & secrets > Federated credentials**.
2. Click **Add credential**.
3. For **Federated credential scenario**, choose **GitHub Actions deploying Azure resources**.
4. Fill in the form:

   | Field | Value |
   | --- | --- |
   | Organization | `trackyourfunds` |
   | Organization ID | `<organization-id>` |
   | Repository | `<repo>` |
   | Repository ID | `<repo-id>` |
   | Entity type | Environment |
   | Based on selection | `production` |
   | Name | `github-production` |

   Leave **Issuer** and **Audience** as they are.

5. Check that **Subject identifier**, which the form fills in, is the prefix followed by
   `:environment:production`. That is your `<subject>`, and it must match exactly.
6. Click **Add**.

The screenshot shows the saved MySchoolBucks credential, so its title is **Edit a credential**.

![federated credential form](Azure_Function_Deploy_Images/image_005.png)

## Step 4: Give the app registration access to the function app

1. Open the function app.
2. Go to **Access control (IAM) > Add > Add role assignment**.
3. Search for **Website Contributor**, select it and click **Next**.
4. Choose **User, group, or service principal**, then **Select members**.
5. Search for `<app-registration>` and select it.
6. Click **Review + assign**.

![role selection](Azure_Function_Deploy_Images/image_006.png)

![Select members panel showing the app registration](Azure_Function_Deploy_Images/image_007.png)

## Step 5: Add the workflow to GitHub

In the function's repository, create `.github/workflows/deploy-azure.yml` with the contents below.
Replace the six placeholders.

```yaml
name: deploy-azure

# Manual only: Actions tab > deploy-azure > Run workflow
on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write # lets azure/login sign in with OpenID Connect, so no password is stored

# One deployment at a time; a running one is never cancelled part way through
concurrency:
  group: deploy-production
  cancel-in-progress: false

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-dotnet@v6
        with:
          dotnet-version: <dotnet-version>

      - name: Publish
        run: dotnet publish <project-file> --configuration Release --output publish

      - uses: azure/login@v3
        with:
          client-id: <client-id>
          tenant-id: <tenant-id>
          subscription-id: <subscription-id>

      - uses: Azure/functions-action@v1
        with:
          app-name: <function-app>
          package: publish
```

For the filled-in version, see the
[MySchoolBucks workflow](https://github.com/trackyourfunds/tyf-myschoolbucks-azurefunction/blob/main/.github/workflows/deploy-azure.yml).

If the project file is not at the top of the repository, use its path in the **Publish** step, such
as `src/MyFunction/MyFunction.csproj`.

Commit the file and merge it into `main`. GitHub only shows the **Run workflow** button once the
workflow is on the default branch.

The workflow uses a GitHub environment named `production`. GitHub creates it on the first run. If
you rename it, change **Based on selection** in the federated credential to match.

## Step 6: Set the app settings

The deployment copies code only. Set each value the function reads, once, in the function app under
**Settings > Environment variables**. Check the function's code or README for the list.

MySchoolBucks needs:

| Name | Value |
| --- | --- |
| `MSB_SERVICE_URL` | Absolute `https` URL to call |
| `MSB_SERVICE_API_KEY` | Sent as the `x-api-key` header |

Do not commit API keys, connection strings or other secrets to the repository. List each setting's
name, but not its secret value, in the function's README.

![Environment variables page, with secret values hidden](Azure_Function_Deploy_Images/image_008.png)

## Deploying

1. Open the function's repository on [github.com](https://github.com/trackyourfunds).
2. Click **Actions**.
3. Select **deploy-azure** in the list on the left.
4. Click **Run workflow**, leave the branch as `main`, and click the green **Run workflow** button.
5. Wait for the run to show a green check mark.

![Actions tab with the Run workflow button](Azure_Function_Deploy_Images/image_009.png)

## Check the deployment

1. In the Azure portal, open the function app.
2. Check that each of the project's functions is listed under **Functions**.
   For MySchoolBucks this is **MsbHourlyTimer**.
3. Trigger the function, or wait for its schedule, then check its logs. MsbHourlyTimer runs on the
   hour.

![function list showing MsbHourlyTimer](Azure_Function_Deploy_Images/image_011.png)

## Troubleshooting

Open the failed run in GitHub and click the step with the red mark.

| Problem | What to check |
| --- | --- |
| **Publish** fails | `<project-file>` and `<dotnet-version>` |
| `azure/login` reports no matching federated identity record | The subject in step 3 does not match exactly |
| `azure/login` reports no subscriptions found | The role assignment in step 4 is missing |
| `Azure/functions-action` cannot find or access the app | The app name, the subscription ID and the role |
| **Run workflow** button is missing | The workflow is not on `main`, or you lack write access |
| The function deploys but fails when it runs | A setting from step 6 is missing or wrong |

A new role assignment can take a few minutes to take effect. If it was just added, run the
workflow again.
