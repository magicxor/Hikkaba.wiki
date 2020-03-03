1) [generate](https://medium.com/the-new-control-plane/generating-self-signed-certificates-on-windows-7812a600c2d8) the certificate:
* run PowerShell as administrator
* replace `YOUR_SECURE_PASSWORD` and run:
```powershell
$documents = [Environment]::GetFolderPath([Environment+SpecialFolder]::MyDocuments)
$certPath = (Join-Path $documents 'cert.pfx')
$password = ConvertTo-SecureString -String 'YOUR_SECURE_PASSWORD' -Force -AsPlainText
$cert = New-SelfSignedCertificate -certstorelocation $documents -dnsname 'hikkaba.web.dev.local' -notafter (Get-Date).AddYears(300)
Export-PfxCertificate -cert $cert -FilePath $certPath -Password $password
[Convert]::ToBase64String([IO.File]::ReadAllBytes($certPath))
```
* check the certificate:
```powershell
certutil -dump $certPath
```
2) copy appsettings.example.json to appsettings.json and change **DefaultConnection**, **AuthCertificateBase64**, **AuthCertificatePassword**
3) copy seedconfig.example.json to seedconfig.json and change **AdministratorEmail**, **AdministratorPassword**