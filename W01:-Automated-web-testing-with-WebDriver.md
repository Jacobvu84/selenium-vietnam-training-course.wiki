http://seleniumhq.github.io/selenium/docs/api/java/index.html

#  An introduction to automated web testing with WebDriver (21:32)
Welcome to this programme about writing automated web tests with WebDriver and Serenity BDD.

**What we will cover in this course**
* Introduction to web testing with Selenium
* Essential WebDriver
* Selenium Server
* Web testing with Serenity
* Web testing with Serenity Screenplay

In this lesson I will be talking you through learning about automated web testing in general, adn web testing with the open source library Selenium in particular.

We'll be lookign at how write automated web test. We'll be looking at what you need to know about WebDriver to write high quality web tests and, in particular, how to access and interact with different types of elements efficiently on a webpage.

We'll be learning about Selenium Server and how to run tests remotely across several machines.
Selenium Serenity BDD provides many features to make web testing easier and more reliable. And we'll look at their how to write automated web test with Serenity in the fourth module of this course.

Finally, We will learn how to build on the knowledge that you've already learned about Screenplay and build on your new understanding of Selenium to write automated web testing in a more fluent and readable way using the WebDriver integration into Serenity Screenplay.

**What we will cover in this module**
* Introduction to automated web testing
* Introduction to Selenium
* Selenium Architecture
* Selenium demo

Now in this particular module, we're going to start off by looking at the role of automated testing in modern software development. We'll look at the open source library Selenium, and see how it works. And look at its architecture a little bit. And finally, we're going to have a look at some Selenium code in action. 




But before we start we wanna think about what are the advantages of web tests ? Why would we wanna write web tests as opposed to just testing things manually?

**Why write automated web tests?**

1/ now one of the biggest obvious advantages of writing automated web tests is that it helps you avoid regressions. It helps you enable faster and safer delivery of code into production.

Regressions are often hard to find. And testing the whole system manually can take a very long time. Whatever we can do to automate these checks. The checks that the manual testers would normally need to do saves time in the long run and this in itself is a huge benefit. But it's not the only one.

2/ Another advantage is that web tests will generally test from the point of view of the end user. The test how the user interacts with the system to achieve a goal. And this sort of test is much more valuabel then testing individual classes and components. Now that's not to say that unit testing is not useful. On the contrary, unit testing is an essential part of the development process and should be the majority of the test in a project. But end to end test give a perspective that unit tests can't.

If you have a web test, a web application where the user interacts with the system through a browser than you can only really reproduce the end to end experience through web tests.

3/ In BDD we talk a lot about executable specifications or requirements that we can express in the form of automated tests.

Now executable specifications don't have to be as web tests and many don't. But when you write a good automated test that illustrates how a user uses the application to achieve a goal the test report that's generated from that test demonstrates that what the application does and really acts as a form of documentation for the user, for BAs, for testers, for product owners, for everyone outside the development circle, it's hugely valuable. But web tests aren't without their costs.

**The costs of automated web tests**

*Hard to write - Web tests take skill and time to write well*

Web tests or end to end tests in general are some of the hardest tests, the most technical tests that you'll ever write. But in a typical business application at least if you wanna write them well
