## Preface

![Spiral Stairs](img/Home/spiral-stairs.jpg)

###### Photo by [Marc Schulte](https://unsplash.com/@marc_schulte?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText) on [Unsplash](https://unsplash.com/photos/omwQmD0-N6c?utm_source=unsplash&amp;utm_medium=referral&amp;utm_content=creditCopyText)

I was a C# developer that was pushed into a more managerial role, but I want to be where the code was. A few years passed, and I felt my coding skills getting stale. I never got to fully grasp design patterns and complex architectures. Eventually, I was given the opportunity to start developing again, and it was exciting.

I remember loathing web development because coding for several different browsers was a pain. I didn't consider JavaScript a programming language. But this new project was built using [KnockoutJS](https://knockoutjs.com/) and MVC. How JavaScript evolved since I last touched it blew my mind. Imagine my surprise when I saw [jQuery](https://jquery.com/) was no longer the GO-TO technology. The project was a medium complexity Line-of-Business application and didn't scale well. But I didn't know enough why. Except for the fact that KnockoutJS hasn't been updated for a couple of years by now. Instead everybody else was talking about [Angular](https://angular.io/) or [React](https://reactjs.org/). Then I saw this slide from this talk: 

![Complex MVC](img/Home/complex-mvc.png)

###### [Hacker Way: Rethinking Web App Development at Facebook](https://www.youtube.com/watch?v=nYkdrAPrdcw)

MVC wasn't scalable for me! Or at least this project. So I wanted to learn more.

## Purpose

TODO

## Motivation

TODO

## Random Notes

I should organize these better somewhere else.
* I think what I'm looking for is:
  * [MY TAKE ON DOING 'CLEAN ARCHITECTURE' IN REACT (PART 1)](https://janithl.github.io/2019/10/react-clean-architecture-part-1/)
  * https://github.com/eduardomoroni/react-clean-architecture (has some ideas about folder structure)
  * The above sort of assumes React as the core. But it needs to be a "sub project" of something bigger. [Node Clean Architecture -Deep Dive](https://roystack.home.blog/2019/10/22/node-clean-architecture-deep-dive/) has "the something" bigger.

* [Hexagonal at Scale, with DDD and microservices! (Cyrille Martraire)](https://www.youtube.com/watch?v=xZOO_CksS-E)
  * Can split domain in many ways, and easy way is usually the wrong way. Split by Functional Area is not easy, but the right way.
  * How do we know we got it right? We know afterwards! The Independence Test of Time. Sometimes can start with higher level domains, and split up later.
  * [The Project Paradox](https://twitter.com/tofo/status/512666251055742977/photo/1)

* Declarative vs Imperative Coding. 
  * Does understanding the difference really matter?
  * From [Professor Frisby's Mostly Adequate Guide to Functional Programming](https://mostly-adequate.gitbooks.io/mostly-adequate-guide/) - [Chapter 06: Example Application](https://mostly-adequate.gitbooks.io/mostly-adequate-guide/ch06.html)
    > Think of SQL. There is no "first do this, then do that". There is one expression that specifies what we'd like from the database.

* [Matt Stauffer - Patterns That Pay Off](https://www.youtube.com/watch?v=enTb2E4vEos) talks about codebase consistency. Motivation defining that.