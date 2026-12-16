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

# Telerik Runtime License for Server Deploys

When GitHub Actions deploys the application to a server (Cheryl, ReleaseCandidate, Schools, etc.), it must also push the **Telerik runtime license** to that server. Without it, rendered reports will show watermarks.

The license is stored as a GitHub repository secret named `TELERIK_LICENSE`. The deploy workflow reads it and writes `telerik-license.txt` into the application's root folder on the server automatically on every deploy.

---

## 1. Get the License File Text

The `telerik-license.txt` file is already on your workstation from the manual installation steps above. Open it:

1. Open **File Explorer** and browse to:
   ```
   C:\Users\<your username>\AppData\Roaming\Telerik\
   ```
   > **Tip:** The `AppData` folder is hidden by default. In File Explorer, click **View → Show → Hidden items** to make it visible, or type the path directly into the address bar.
2. Open `telerik-license.txt` in Notepad.
3. Press **Ctrl+A** to select all, then **Ctrl+C** to copy.

---

## 2. Add the Secret to GitHub

1. Go to the repository on GitHub.com.
2. Click **Settings** (top menu of the repository).
3. In the left sidebar, click **Security → Secrets and variables → Actions**.
4. Click **New repository secret**.
5. Fill in:
   - **Name:** `TELERIK_LICENSE`
   - **Secret:** paste the copied text from `telerik-license.txt`
6. Click **Add secret**.

The secret is now stored encrypted. GitHub never shows the value again after saving.

---

## 3. How It Is Used During Deploy

Each server deploy workflow automatically:
1. Reads the `TELERIK_LICENSE` secret.
2. Writes its content as `telerik-license.txt` into the application's root folder on the server.
3. Telerik reads this file at startup and enables licensed features — no watermarks on reports.

The file is rewritten on every deploy, so if the license is ever renewed, updating the `TELERIK_LICENSE` secret is all that is needed.

---

## 4. Renewing the License

If Telerik issues a new license (e.g. after a subscription renewal):

1. Download the new `telerik-license.txt` from the Telerik portal (follow the **Download License Key** steps at the top of this document).
2. Open the new file in Notepad, select all, and copy.
3. Go to **GitHub → Settings → Secrets and variables → Actions**.
4. Find `TELERIK_LICENSE` and click **Update**.
5. Paste the new license text and click **Save changes**.

The next deploy will automatically push the updated license to the server.

