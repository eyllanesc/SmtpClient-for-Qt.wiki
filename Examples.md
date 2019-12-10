Here are some examples that sows how to use the SmtpClient for Qt.
### Contents:
* [Example 1 - A simple (text only) email](#example1)
* [Example 2 - Sending attachments](#example2)
* [Example 3 - HTML email with embedded images (inline files)](#example3)

<h3 id="example1"> Example 1 - A simple (text only) email </h3>

```c++
#include <QApplication>
#include <SmtpMime>

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);

    // This is a first demo application of the SmtpClient for Qt project
 
    // First we need to create an SmtpClient object
    // We will use the Gmail's smtp server (smtp.gmail.com, port 465, ssl)

    SmtpClient smtp("smtp.gmail.com", 465, SmtpClient::SslConnection);

    // We need to set the username (your email address) and the password
    // for smtp authentification.

    smtp.setUser("your_email_address@gmail.com");
    smtp.setPassword("your_password");

    // Now we create a MimeMessage object. This will be the email.

    MimeMessage message;

    message.setSender(new EmailAddress("your_email_address@gmail.com", "Your Name"));
    message.addRecipient(new EmailAddress("recipient@host.com", "Recipient's Name"));
    message.setSubject("SmtpClient for Qt - Demo");

    // Now add some text to the email.
    // First we create a MimeText object.

    MimeText text;

    text.setText("Hi,\nThis is a simple email message.\n");

    // Now add it to the mail

    message.addPart(&text);

    // Now we can send the mail

    smtp.connectToHost();
    smtp.login();
    smtp.sendMail(message);
    smtp.quit();

}
```
<h3 id="example2"> Example 2 - Sending attachments </h3>

```c++
#include <QApplication>
#include <SmtpMime>

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);

    // First create the SmtpClient object and set the user and the password.

    SmtpClient smtp("smtp.gmail.com", 465, SmtpClient::SslConnection);

    smtp.setUser("your_email_address@gmail.com");
    smtp.setPassword("your_password");

    // Create a MimeMessage

    MimeMessage message;

    message.setSender(new EmailAddress("your_email_address@gmail.com", "Your Name"));
    message.addRecipient(new EmailAddress("recipient@host.com", "Recipient's Name"));
    message.setSubject("SmtpClient for Qt - Demo");

    // Add some text

    MimeText text;
    text.setText("Hi!\n This is an email with some attachments.");
    message.addPart(&text);

    // Now we create the attachment object
    MimeAttachment attachment (new QFile("image1.jpg"));

    // the file type can be setted. (by default is application/octet-stream)
    attachment.setContentType("image/jpg");

    // Now add it to message
    message.addPart(&attachment);

    // Add an another attachment
    message.addPart(new MimeAttachment(new QFile("document.pdf")));

    // Now we can send the mail

    smtp.connectToHost();
    smtp.login();
    smtp.sendMail(message);
    smtp.quit();

}
```
<h3 id="example3"> Example 3 - HTML email with embedded images (inline files) </h3>

```c++
#include <QApplication>
#include <SmtpMime>

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);

    // First create the SmtpClient object and set the user and the password.

    SmtpClient smtp("smtp.gmail.com", 465, SmtpClient::SslConnection);

    smtp.setUser("your_email@gmail.com");
    smtp.setPassword("your_password");

    // Create a MimeMessage

    MimeMessage message;

    message.setSender(new EmailAddress("your_email@gmail.com", "Your Name"));
    message.addRecipient(new EmailAddress("recipient@host.com", "Recipient's Name"));
    message.setSubject("SmtpClient for Qt - Example 3 - Html email with images");


    // Now we need to create a MimeHtml object for HTML content
    MimeHtml html;

    html.setHtml("<h1> Hello! </h1>"
                 "<h2> This is the first image </h2>"
                 "<img src='cid:image1' />"
                 "<h2> This is the second image </h2>"
                 "<img src='cid:image2' />");


    // Create a MimeInlineFile object for each image
    MimeInlineFile image1 (new QFile("image1.jpg"));

    // An unique content id must be setted
    image1.setContentId("image1");
    image1.setContentType("image/jpg");

    MimeInlineFile image2 (new QFile("image2.jpg"));
    image2.setContentId("image2");
    image2.setContentType("image/jpg");

    message.addPart(&html);
    message.addPart(&image1);
    message.addPart(&image2);

    // Now the email can be sended

    smtp.connectToHost();
    smtp.login();
    smtp.sendMail(message);
    smtp.quit();
}
```
The result will be something like this:

![Result](http://img546.imageshack.us/img546/2483/smtpclientforqtexample3.png)