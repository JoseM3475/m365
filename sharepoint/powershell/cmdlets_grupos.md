# Cmdlets Gestión Grupos Sharepoint

```PowerShell
Install-Module Microsoft.Online.SharePoint.PowerShell -Force
Install-Module PnP.PowerShell -Scope CurrentUser
```
```PowerShell
$env:ENTRAID_APP_ID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

```PowerShell
Connect-SPOService `
    -Url https://zg7wc-admin.sharepoint.com
```

## Conectarme al sitio DGSFP

```PowerShell
Connect-PnPOnline -Url "https://contoso.sharepoint.com/sites/DGSFP" -Interactive
```
