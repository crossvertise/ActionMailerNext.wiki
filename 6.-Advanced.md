You might notice that **MailerBase** has a couple of virtual methods: **OnMailSent** and **OnMailSending**.
They both work in both asynchronous and synchronous environments.

Finally, take a look at both of **IMailAttributes** and **IMailSender** interfaces.
ActionMailerNext provides already two implementation of these interfaces :
***
**SMTP** : SmtpMailAttributes, SmtpMailSender.
***
**Mandrill** : MandrillMailAttributes, MandrillMailSender.
***

However it should be very easy for you to implement your own version of this interface if you want to use something like Amazon SES or the SendGrid API. Once you create your own implementation, just add them to **MailMethod** and **MailMethodUtil** and select them in your controller using :

```c#
SetMailMethod(MailMethod.YourMethod);
```