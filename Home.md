![Exception Handler 0.6.5](raw/master/readme/main/title.jpg)

<p align="center">
  <img src="raw/master/readme/main/check_02.png" height="22" title="New Controller"           align="absmiddle" />&nbsp; <strong>New Controller</strong> &nbsp;
  <img src="raw/master/readme/main/check_02.png" height="22" title="New Middleware"           align="absmiddle" />&nbsp; <strong>New Middleware</strong> &nbsp;
  <img src="raw/master/readme/main/check_02.png" height="22" title="Full Test Suite"          align="absmiddle" />&nbsp; <strong>Full Test Suite</strong> &nbsp;
  <img src="raw/master/readme/main/check_02.png" height="22" title="Rails 4 & 5 Compatible"   align="absmiddle" />&nbsp; <strong>FULLY Rails 4 & 5 Compatible</strong> &nbsp;
</p>
---

Welcome to [`ExceptionHandler`](http://github.com/richpeck/exception_handler)!

Here, you can see specific tutorials for its various features. Whilst it has the simplest install possible, there are also some ways to customize:

→ [**Setup**](1-Setup) <br />
→ [**Email Setup**](2-Email-Setup) <br />
→ [**Database**](3-Database) <br />
→ [**How it works**](4-How-it-works)

---

There are already thousands of people using `ExceptionHandler` to improve their Rails applications in production. This gem is one of the most user-friendly and well designed for serving custom error pages.

This will give your application the edge in the ever-evolving world of SAAS. Standard Rails "exception" pages in production are dire. Even Rails 5 did not improve things - only ExceptionHandler can change your Rails error pages in production.

All you need is to install the gem (fully supported by [`RubyGems`](http://rubygems.org/richpeck/exception_handler)) and let it run. It catches exceptions raised by the `exceptions_app` middleware and uses its own 100% tested controller actions to generate custom error pages:

| ![](raw/master/readme/main/branded/1.jpg)|![](raw/master/readme/main/branded/2.jpg)|
| ------------- | ------------- |
| **4xx Pages**  | **5xx Pages** |

EH currently ships with two types of exception page; `4xx` & `5xx`.

These are the only [error pages](http://guides.rubyonrails.org/layouts_and_rendering.html#the-status-option) worth considering in a production app. Custom exceptions will come in `0.7.0`. The current feature set is the following: ActiveRecord database saving, ActionMailer email, Complete backend overhaul, CSS breakdown for `Sprockets 4+`.

---

<p align="center"><img src="raw/master/readme/main/version.png" /></p>

<p align="center">
  <a href="http://badge.fury.io/rb/exception_handler"><img src="https://badge.fury.io/rb/exception_handler.svg" align="absmiddle"></a>
  <a href="http://rubygems.org/richpeck/exception_handler"><img src="http://ruby-gem-downloads-badge.herokuapp.com/exception_handler/0.5.1?type=total" align="absmiddle" /></a>
  <a href="https://codeclimate.com/github/richpeck/exception_handler"><img src="https://codeclimate.com/github/richpeck/exception_handler/badges/gpa.svg" align="absmiddle"/></a>
  <a href='https://coveralls.io/github/richpeck/exception_handler?branch=master'><img src='https://coveralls.io/repos/github/richpeck/exception_handler/badge.svg?branch=master' alt='Coverage Status' align="absmiddle" /></a>
  <a href="https://travis-ci.org/richpeck/exception_handler"><img src="https://travis-ci.org/richpeck/exception_handler.svg?branch=master" align="absmiddle"></a>
</p>

---

The current stable of `ExceptionHandler` is **`0.6.5`**. This includes significant streamlining and several small feature updates / includes. More importantly, it's 100% **fully compatible with [Sprockets 4+](http://eileencodes.com/posts/the-sprockets-4-manifest/)** (`manifest.js`).

Now you can use the world's most trusted exceptions handler gem for Ruby on Rails right from your desktop. It fully works with Rails 5 and is completely free. All you need to do is add to your `Gemfile` and it will manage your exceptions with a DRY & robust system. 100% working in Rails 5.