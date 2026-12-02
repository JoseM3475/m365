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
Connect-PnPOnline -Url "https://zg7wc.sharepoint.com/sites/DGSFP" -Interactive
```
## Desconectar
```PowerShell
Disconnect-PnPOnline
Clear-TokenCache
```
## Comprobar conexion
```PowerShell
Get-PnPConnection
```

## Comprobar que estas conectado al sitio correcto. Notar que tienes que haberte conectado con una cuenta con el rol de Owner del sitio.
```PowerShell
Get-PnPWeb | Select Title, Url
```
## Ver usuarios en User Information List de la colección de sitios

```Powershell
Get-PnPUser | Select Title, Email, LoginName
```

## Ver los grupos del sitio

```PowerShell
Get-PnPGroup
```
## Ver los miembors de cada grupo
```PowerShell
Get-PnPGroupMember -Group "Ojeadores2_prupur"
```
## Ver los miembros de cada grupo
```PowerShell
Get-PnPGroup | ForEach-Object {
    Write-Host "`nGrupo:" $_.Title -ForegroundColor Yellow
    Get-PnPGroupMember -Group $_.Title |
    Select Title, Email, LoginName
}
```

## Asignaciones de permisos del sitio
```PowerShell
$web = Get-PnPWeb -Includes RoleAssignments
Get-PnPProperty -ClientObject $web -Property RoleAssignments

foreach ($ra in $web.RoleAssignments)
{
    Get-PnPProperty -ClientObject $ra -Property Member,RoleDefinitionBindings

    [PSCustomObject]@{
        Principal = $ra.Member.Title
        Roles     = ($ra.RoleDefinitionBindings | Select-Object -ExpandProperty Name) -join ", "
    }
}
```


