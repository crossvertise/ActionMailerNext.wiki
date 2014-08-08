### Step 1
Create a new controller in your project. Here it was called _MyController_, but any name will do. Inside your controller, each action will need to return **EmailResult** objects. The best way to do that is to use the handy **Email()** method.

***
**MVC**
```c#
public class MyController : MailerBase
{
 public EmailResult BeckhamEmail(VBeckham model)
 {
   //Choosing the Email method (SMTP, Mandrill, etc..)
   SetMailMethod(MailMethod.SMTP);
  
   // Setting up needed properties
   MailAttributes.From = new MailAddress("d.beckham@someclub.com", "Mr. Beckham");
   MailAttributes.To.Add(new MailAddress("v.beckham@gmail.com"));
   MailAttributes.Subject = "Check my new sunglasses";
   MailAttributes.Priority = MailPriority.High;
 
   // Adding some attachment
   MailAttributes.Attachments["attachment.zip"] = File.ReadAllBytes("C:/attachment.zip");
 
   //Calling the view which form the email body
   return Email("NewSunglassesView", model);
 }
}
```
**Standalone**
```c#
public class MyController : RazorMailerBase {  
 public override string ViewPath 
 {
  get { return "Templates"; }
 }

 public RazorEmailResult BeckhamEmail(VBeckham model) 
 {
   // Setting up needed properties
   MailAttributes.From = new MailAddress("d.beckham@someclub.com", "Mr. Beckham");
   MailAttributes.To.Add(new MailAddress(model.EmailAddress));
   MailAttributes.Subject = "Check my new sunglasses";
   MailAttributes.Priority = MailPriority.High;
  
   //Calling the view which form the email body
   return Email("newSunglassesView", model);
 }
}
```
***

### Step 2
Now we need to create a View for this email. The view can use any ViewEngine you like, and it will even work with master pages (or layouts in Razor). The views live in the same place your normal views do.
There is one important difference between a normal ASP.NET MVC view and an ActionMailerNext view. You need to make sure that the view's name specifies its format. Because ActionMailerNext supports multi-part messaging, you can render views in HTML, plain text, or both.

To specify the format of your view, just append the format to the view's name. For the example email action above, if you want to send the email in plain text, your view's name should be _NewSunglassesView.txt_. If you wish to send the email in HTML, then your view's name should be _NewSunglassesView.html_. This means that if we are using Razor, the full view file name should be _NewSunglassesView.txt.cshtml_ or _NewSunglassesView.html.cshtml_.

> Remember: Since ActionMailerNext supports multi-part messaging, you can absolutely use both formats at the same time, and your message will be properly encoded.

***
```html
@using ActionMailerNext
@model VBeckham

@{
    Layout = null;
}

Hey, @Model.FirstName

You have got to see my new sunglasses, It is just OFF THE HOOK !
Thanks!
```
***

### Step 3
Now it's just a matter of calling your action directly any time you need to send an email.

***
```c#
new MyController().BeckhamEmail(vbeckham).Deliver();
```
***


Life can't get easier ..