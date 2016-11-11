You can now use `email` with `ExceptionHandler`.

To do this, you need to add your email to the config setup in your app. You can see the full list of config options [here](https://github.com/richpeck/exception_handler/blob/master/lib/exception_handler/config.rb#L43).

The email is triggered after you initialize the `exception` object. You do not need to save the object to database in order for the email to be triggered.