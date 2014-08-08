There is a little bit of configuration that needs to be done. Under the hood, ActionMailerNet is using _System.Net.Mail.SmtpClient_ to send all SMTP messages and _MandrillDotNet_ project (https://github.com/shawnmclean/Mandrill-dotnet) to send all Mandrill messages. 
This means that you need to add some configuration options in your project's Web.config file.

***
**SMTP**
> Development Phase : send all emails to a folder on hard drive.
```xml
<system.net>
  <mailSettings>
    <smtp deliveryMethod="SpecifiedPickupDirectory">
      <specifiedPickupDirectory pickupDirectoryLocation="C:\temp\"/>
    </smtp>
  </mailSettings>
</system.net>
```
> Production Phase : send all emails to a folder on hard drive.
```xml
<system.net>
  <mailSettings>
    <smtp deliveryMethod="Network">
      <network host="smtp.beckham.com" userName="mrbeckham" password="beckhampassword" />
    </smtp>
  </mailSettings>
</system.net>
```
***

**Mandrill**
```xml
<appSettings>
  <add key="MandrillApiKey" value="Beckham_API_KEY" />
  
  <!-- Custom parameters-->
  <add key="IsPaidAccount" value="False" />
  <add key="IgnoreInvalidSSLCertificate" value = "False" />
  <add key="RejectAdd" value="beckham@test.com"/>
  <add key="RejectDelete" value="beckham@test.com" />
  <add key="ValidToEmail" value="beckham@test.com" />
  <add key="FromEmail" value="beckham@test.com" />
  <add key="TemplateExample" value="Test" />
  <add key="TemplateLabel" value="test" />
  <add key="TemplateCount" value="1" />
  <add key="TemplateCountWithLabel" value="1" />
  <add key="UniqueExistingEmailSubject" value="Unique email subject to search"/>
</appSettings>
```