Welcome to the learnAZH wiki!

# Prepare Domain Join Account
We normally would use a normal domain service account for domain join purpose.
1. Need to configure the account with the right setup and permission
2. Delegate the OU to the account.
https://docs.microsoft.com/en-US/troubleshoot/windows-server/identity/access-denied-when-joining-computers

Sample script to test

$password = "replaceyourtopsecrethere" | ConvertTo-SecureString -asPlainText -Force
$username = "xxxdomain\joinaccount" 
$credential = New-Object System.Management.Automation.PSCredential($username,$password)
Add-Computer -Credential $credential -DomainName xxx.com -OUPath "OU=xxx,OU=xxx,DC=xxx,DC=xxx" -Restart

Create domain accounts and provision 

Easy start:
New-ADUser B.Johnson

Better way:
New-ADUser -Name "Jack Robinson" -GivenName "Jack" -Surname "Robinson" -SamAccountName "J.Robinson" -UserPrincipalName "J.Robinson@enterprise.com" -Path "OU=Managers,DC=enterprise,DC=com" -AccountPassword(Read-Host -AsSecureString "Input Password") -Enabled $true

In Batch

$path="OU=IT,DC=enterprise,DC=com"
$username=Read-Host "Enter name"
$n=Read-Host "Enter Number"
$count=1..$n
foreach ($i in $count)
{ New-AdUser -Name $username$i -Path $path -Enabled $True -ChangePasswordAtLogon $true  `

-AccountPassword (ConvertTo-SecureString "P@ssw0rd" -AsPlainText -force) -passThru }

