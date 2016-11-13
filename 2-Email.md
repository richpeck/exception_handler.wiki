**`0.6.5`** introduced email - now you can receive every exception caught by Rails straight to your inbox.

**It relies on [`ActionMailer`](http://guides.rubyonrails.org/action_mailer_basics.html)** - you need a working SMTP server and email to make this work:

----

#1 ActionMailer

Two options - 

* private server (SendGrid) 
* hosted server (Gmail)

Both allow you to send emails from your Rails app. 

To set this up, you need to add the following to your Rails environment files (`/config/application.rb` / `/config/environments/x.rb`):



-----

#2 Config


