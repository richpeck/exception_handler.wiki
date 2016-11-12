![Exception Handler 0.6.5](raw/master/readme/main/title.jpg)

Welcome to [`ExceptionHandler`](http://github.com/richpeck/exception_handler)!

Here, you can see specific tutorials for its various features. Whilst it has the simplest install possible, there are also some ways to customize:

1. [Setup](https://github.com/richpeck/exception_handler/wiki/1-Setup)
2. [Email Setup](https://github.com/richpeck/exception_handler/wiki/2-Email-Setup)
3. [Database](https://github.com/richpeck/exception_handler/wiki/3-Database)
4. [How it works](https://github.com/richpeck/exception_handler/wiki/4-How-it-works)

---

There are already thousands of people using `ExceptionHandler` to improve their Rails applications in production. This gem is one of the most user-friendly and well designed, adhering to Rails conventions.

This will give your application the edge in the ever-evolving world of SAAS. Standard Rails "exception" pages in production are dire. Even Rails 5 did not improve things - only ExceptionHandler can change your Rails error pages in production.

All you need to do is install the gem (fully supported by RubyGems) and let it run. It catches exceptions raised by the `exceptions_app` middleware and uses its own 100% tested controller actions to generate custom error pages. 

EH currently ships with two types of exception page; `4xx` & `5xx`.

These are the only error codes worth considering in a production app. Custom exceptions support will come in `0.7.0`