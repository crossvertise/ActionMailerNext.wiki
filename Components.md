It is crucial to know how is ActionMailerNext constructed.
Here are the basic components you need to know about :

### ActionMailerNet 
This project contains generic code that can be applied to either the MVC or Standalone versions of ActionMailerNext. This DLL is referenced by the other two projects as sort of a "Core" set of functionality.
We are currently supporting SMTP and Mandrill as methods to send emails.

### ActionMailerNext.MvcX
All the MVC-specific stuff has been moved into this project. This means that **MailerBase**, **EmailResult**, and all the Html/Url helpers live in this project. In most cases, all you’ll have to do is change your “using” statement to this new namespace, and your existing code should work just like it has been.
> _X_ here denotes the version of MVC used, Currently we are supporting MVC3, 4, 5, 5-1, 5-2.

### ActionMailerNext.Standalone
This project contains a standalone version of the ActionMailerNext email rendering engine. Right now Razor views  are supported through two new classes: RazorMailerBase and RazorEmailResult using the RazorEngine but same way MVC does.