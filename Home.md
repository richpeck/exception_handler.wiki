![Exception Handler 0.6.5](raw/master/readme/main/title.jpg)

---

Welcome to [`ExceptionHandler`](http://github.com/richpeck/exception_handler)!

Here, you can see specific tutorials for its various features. Whilst it has the simplest install possible, there are also some ways to customize:

1. [**Setup**](1-Setup)
2. [**Email Setup**](2-Email-Setup)
3. [**Database**](3-Database)
4. [**How it works**](4-How-it-works)

---

There are already thousands of people using `ExceptionHandler` to improve their Rails applications in production. This gem is one of the most user-friendly and well designed for serving custom error pages.

This will give your application the edge in the ever-evolving world of SAAS. Standard Rails "exception" pages in production are dire. Even Rails 5 did not improve things - only ExceptionHandler can change your Rails error pages in production.

All you need is to install the gem (fully supported by RubyGems) and let it run. It catches exceptions raised by the `exceptions_app` middleware and uses its own 100% tested controller actions to generate custom error pages:

|       e        |            e   |
| ------------- | ------------- |
| 4xx Pages  | 5xx Pages |

EH currently ships with two types of exception page; `4xx` & `5xx`.

These are the only [error pages](http://guides.rubyonrails.org/layouts_and_rendering.html#the-status-option) worth considering in a production app. Custom exceptions will come in `0.7.0`. The current feature set is the following: ActiveRecord database saving, ActionMailer email, Complete backend overhaul, CSS breakdown for Sprockets 4+.

<p align="center"><img src="raw/master/readme/main/version.png" /></p>

The current stable of `ExceptionHandler` is **`0.6.5`**. This includes significant streamlining and several small feature updates / includes. More importantly, it's 100% **fully compatible with [Sprockets 4+](http://eileencodes.com/posts/the-sprockets-4-manifest/)** (`manifest.js`).