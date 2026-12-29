# Telerik license load into Visual Studio on your machine

- Log into Telerik with your Telerik licensed ID ([tyfadmin@trackyourfunds.com](mailto:tyfadmin@trackyourfunds.com)). Password stored securely in 1Password.
- Go to ‘Your Licenses’ under the profile logo

![](Telerik_Images/image_001.png)

- On the Licenses Page, click on View License Keys

![](Telerik_Images/image_002.png)

- Click on Manual Setup & then Set Up License Key

![](Telerik_Images/image_003.png)

- Click on Download License Key

![](Telerik_Images/image_004.png)

- On your workstation browse to ‘Users/username/AppData/Roaming/Telerik & copy the Telerik-license.txt file you just downloaded into that folder. If a folder does not exist under Roaming, create a folder called Telerik.

![](Telerik_Images/image_005.png)

- In Visual Studio do a build TYF which forces a nuget restore and it should show it found a license.

![](Telerik_Images/image_006.png)

---

# Telerik NuGet Key for CI/CD Pipelines

When GitHub Actions (or any other CI/CD pipeline) restores NuGet packages, it cannot use the license file above — it needs a **Telerik NuGet API key** stored as a repository secret instead.

> **Note:** As of Telerik Reporting 2026 Q3, packages are hosted on NuGet.org and no Telerik feed credentials are needed for new installs targeting that version or later. The steps below apply if your project still targets an earlier release and restores from the Telerik private feed.

---

## 1. Generate a NuGet API Key

1. Log in to [telerik.com](https://www.telerik.com) using `tyfadmin@trackyourfunds.com` (password in 1Password).
2. Go to **telerik.com/account/downloads/api-keys**.
3. Click **Generate New Key +**.
4. Fill in:
   - **Key Note** — a description of where this key will be used (e.g. `GitHub Actions – TYF repo`).
   - **Key Type** — select **NuGet**.
5. Click **Generate Key**.
6. Click **Copy and Close** immediately — the full key is only shown once. If you close without copying, the key cannot be recovered and you must generate a new one.

> Keys expire after two years. Telerik will email before expiry. Note where each key is used so you know which pipelines to update when it expires.

---

## 2. Store the Key as a GitHub Secret

The key must never be committed to source control or stored in plain text.

1. Go to the repository on GitHub.com → **Settings** → **Security** → **Secrets and variables** → **Actions**.
2. Click **New repository secret**.
3. Name it `TELERIK_NUGET_KEY`.
4. Paste the copied key as the value.
5. Click **Add secret**.

---

## 3. Configure the Telerik NuGet Feed

The Telerik feed URL and credentials are:

| Setting | Value |
|---|---|
| Feed URL | `https://nuget.telerik.com/v3/index.json` |
| Username | `api-key` (literally — not your email) |
| Password | The API key generated above |

Add the feed to `NuGet.Config` in the repository, using an environment variable for the key so it is never stored in the file itself:

```xml
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="MyTelerikFeed" value="https://nuget.telerik.com/v3/index.json" protocolVersion="3" />
  </packageSources>
  <packageSourceCredentials>
    <MyTelerikFeed>
      <add key="Username" value="api-key" />
      <add key="ClearTextPassword" value="%TELERIK_NUGET_KEY%" />
    </MyTelerikFeed>
  </packageSourceCredentials>
</configuration>
```

In the GitHub Actions workflow, make the secret available as an environment variable before the restore step:

```yaml
- name: Restore NuGet packages
  env:
    TELERIK_NUGET_KEY: ${{ secrets.TELERIK_NUGET_KEY }}
  run: dotnet restore
```

---

## 4. Replacing an Expired or Compromised Key

1. Go back to **telerik.com/account/downloads/api-keys** and generate a new key (same steps as above).
2. Update the `TELERIK_NUGET_KEY` secret in every repository that uses it.
3. Delete the old key from the API Keys page once all pipelines have been updated.

---

# Telerik Deployment Key for CI/CD Builds

Telerik Reporting activates its license **at build time**, not at runtime on the server. The `Telerik.Licensing` NuGet package reads a **deployment key** during the build and bakes the license into the compiled application. Every server (Batch0, Cheryl, ReleaseCandidate, Schools, etc.) gets a licensed build from the same artifact — no per-server configuration is needed.

> **Deployment keys are different from the developer license key.** The `telerik-license.txt` file on your workstation is for local development only. The deployment key is a separate key tied specifically to the application and its products, obtained from a different page in the Telerik portal.

---

## 1. Generate a Deployment Key

1. Log in to [telerik.com](https://www.telerik.com) using `tyfadmin@trackyourfunds.com` (password in 1Password).
2. Go to the **Deployment Keys** page: [telerik.com/account/downloads/deployment-keys](https://www.telerik.com/account/downloads/deployment-keys)
3. Click **Add Application**.
4. Fill in the form:
   - **Application name** — `TYF`
   - **Application type** — Private
   - **Products** — select Telerik Reporting
5. Click to generate the key.
6. **Copy the key value immediately** — it is only shown once.

---

## 2. Store the Key as a GitHub Secret

1. Go to the TYF repository on GitHub.com.
2. Click **Settings → Security → Secrets and variables → Actions**.
3. Click **New repository secret**.
4. Fill in:
   - **Name:** `TELERIK_LICENSE`
   - **Secret:** paste the deployment key copied above
5. Click **Add secret**.

---

## 3. How It Is Used in the Build

The build workflow (`dotnet-build-on-merge.yml`) passes `TELERIK_LICENSE` as an environment variable to the `dotnet publish` step:

```yaml
- name: Publish
  env:
      TELERIK_LICENSE: ${{ secrets.TELERIK_LICENSE }}
  run: dotnet publish TYF.csproj ...
```

The `Telerik.Licensing` package reads the variable during the build and activates the license in the compiled output. Reports render without watermarks on all servers that deploy from that artifact.

---

## 4. Replacing an Expired or Compromised Key

1. Go back to the **Deployment Keys** page — [telerik.com/account/downloads/deployment-keys](https://www.telerik.com/account/downloads/deployment-keys) — and generate a new key for the `TYF` application (same steps as above).
2. Go to **GitHub → TYF repo → Settings → Secrets and variables → Actions**.
3. Find `TELERIK_LICENSE` and click **Update**.
4. Paste the new key and click **Save changes**.

The next build triggered by a merged PR will automatically use the new key.

