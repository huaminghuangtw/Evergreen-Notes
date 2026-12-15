---
title: Habits of Highly Effective Software Engineers
modified: 2026-12-14
---

# Habits of Highly Effective Software Engineers

1. [They invest in good documentation](https://x.com/mojombo/status/1260718505273393153)

	* Document your code as you go, not after.
	* [Documentation is like salt. Too little and you create knowledge gaps throughout your team, too much and you create unnecessary overhead.](https://makingsmallercircles.com/articles/7-habits-of-highly-effective-software-engineers/)
	* [The Most Important Code Isn’t Code](https://zachholman.com/posts/documentation/)

		> I typically hate process. From TDD to BDD to Agile to everything else, it usually feels too cumbersome for me to stick with it. But two mentalities have really impacted me: [TomDoc](http://tom.preston-werner.com/2010/05/11/tomdoc-reasonable-ruby-documentation.html) and [Readme Driven Development](http://tom.preston-werner.com/2010/08/23/readme-driven-development.html). Both were designed by [Tom Preston-Werner](https://twitter.com/mojombo). Both have documentation at their core. Though they’re both obviously helpful for other developers who look at your code, I’ve found them to be extremely helpful to _me_ as I code.

		> [Documentation is Marketing.](https://zachholman.com/posts/open-source-marketing/) A good README gets people to jump into your project much, much quicker. Heavily-documented code means others can read your project much, much quicker. Heavily-documented code means others will tend to break your tests less.

2. [They watch conference videos](https://shekhargulati.com/2016/11/06/7-habits-i-wish-every-junior-programmer-should-have/)
3. [They actively prototype new ideas](https://makingsmallercircles.com/articles/7-habits-of-highly-effective-software-engineers/)
	* Effective engineers don’t just read or watch tutorials—they build.
		* Prototyping helps you discover what works and what doesn’t, fast.
		* Prototyping is about Proof of Concept (PoC), even if they’re rough or incomplete.
		* Prototyping is a low-risk way to test ideas and get immediate feedback before committing significant resources.
	* See also: [Tutorial Hell](tutorial-hell.md)
4. They are [lifelong learners](true-education-begins-where-school-ends.md)
	* ⭐️ [“Sharpen the Saw” (i.e., Continuous Learning) is the most important habit for programmers: investing time in acquiring new skills, staying updated on industry trends, and exploring new technologies, etc.](https://dev.to/tentanganak/7-habits-that-programmers-must-have-1dfj)
	* [Software Engineer === Student](https://www.reddit.com/r/learnprogramming/s/uehu7I1vA7)

		> A key trait of a good programmer is the ability to learn new things. While you can never know everything, the ability to rapidly absorb / pick up new concepts and tools from available online resources enables you to stay well-informed and adaptable.

5. [They are incremental and iterative](https://scratched.gse.harvard.edu/ct/files/AERA2012.pdf)

---

# Code Reviews

* [Quick and timely code reviews. Begin your day with code reviews (to unblock your peers).](https://makingsmallercircles.com/articles/7-habits-of-highly-effective-software-engineers/)
* Ensure that each Pull Request (PR) out for code review solves one problem, and is small and targeted.

	> This also applies to the Git commits.

---

#TODO

# [Productive Developers are Smart and Lazy](http://accelerateddevelopment.blogspot.com/2014/04/productive-developers-are-be-smart-and.html)

Make a plan before diving into coding!

> Productive developers are constantly checking their understanding of the requirements and making sure that they are staying in sync with their team’s code. Productive developers are in regular contact with the product managers/business analysts and can often be seen white boarding with their peers and architects.

> Good development is lazy development a.k.a. patient development; it happens when the developer spends the time necessary to think through all the pathways of the solution that he is developing BEFORE writing the code. That is **lazy-writing** of code, i.e. not writing code before the problem is understood. The more **due diligence (審慎調查、盡責查證)** a developer does to make sure that he is writing the correct code will reduce the amount of code that needs to be written.

> It is a bad sign if developers are always coding. If you see developers spending 100% of their time staring at their screens with no human interaction then you are looking at some of the worst developers.

> When in doubt, be lazy and write code late. (懶惰式/忍耐式開發)

---

Implement all the basic collection types (data structures) at least once.

* Dictionary
* Sorted Dictionary
* List
* Linked List
* Stack
* Queue

---

Learn a functional programming language.

---

Get good with the debugger. Set breakpoints on code you don’t understand. Step through it, watch the data as it flows through each method. If you don’t understand something, look at the docs for that specific concept until you get it.

---

# Code should be self-commenting

Comments are for _why_, not _what_.

Avoid obvious or redundant comments that simply restate what the code does:

```text
int i = 2; // set i to 2   ← (❌ This adds no value)
```

Instead, use comments to explain the reasoning, intent, or context behind your code—_why_ you are doing something (how it fits into the bigger picture):

```text
int i = 2; // Start from index 2 to skip the first two elements, which have already been processed in the previous step.
```

---

Use descriptive and human-readable names for variables. Name methods as verbNoun like `calculateSum` or `findElement`.

Also, be precise with singular and plural names. For example, use `getCustomer` for a function that returns a single customer, and `getCustomers` for one that returns a list. Mismatched naming leads to confusion and bugs.

---

養成在 Code 裡面 Tag `#TODO`, `#FIXME`, `#BUG`, `#NOTE`, `#OPTIMIZE` 的習慣

---

Always consult official documentation first. Never use tutorials or videos as your main reference. Third-party content can be outdated, incomplete, or even incorrect.

---

Setup automatic linters and formatters for consistency.

---

Write clean, compact, clear, readable, modular, and [extensible](https://en.wikipedia.org/wiki/Extensibility "Extensibility") code that can be easily maintained and repurposed by developers other than its creators.

> The ratio of time spent reading versus writing is well over 10 to 1. We are constantly reading old code as part of the effort to write new code. \[…\] Therefore, making it easy to read makes it easier to write.

* Be aware of the “Technical Debt.”
* Good code is code that can be understood by a junior engineer. Great code can be understood by a first year CS freshman. The best code is no code at all.
* Review your own code.
* Pro Tip: Review your own code - Make a habit of opening a pull request (PR) for your own changes instead of taking the easy route and just pushing to master—even if you’re working solo. Imagine yourself from the perspective of someone else trying to read your code without all the context.

---

# Don’t over-engineer

> “Premature optimization is the root of all evil.” — Donald Knuth

* The hallmark of premature optimization is adding complexity for the sake of efficiency, _without_ having determined that the benefit is substantial enough to justify the cost (of both implementation and maintenance).
* Get things work first. Test the smallest (reusable) unit/module first (like LEGO blocks).
* Stick to the requirements of _today_, without trying to solve complex problems of _tomorrow_.
* Solve only the problems that you have today!
* “Shipping _high quality software_ within a _reasonable time frame_ is of utmost priority.”
* “Lot of the times, engineers tend to solve problems that don’t exist today.”

---

# Focus on High-level OO Design Patterns & SOLID Principles

> Fundamentals > Frameworks

* Single Responsibility Principle (SRP)
	* A class should only have one reason to change.
	* A module should be responsible to one, and only one, actor.
* Separation of Concerns (SoC) → Dependency Management
	* Modular Code
	* You should break things up.
	* Separate an application into self-contained units, with minimal overlapping between the functions of the individual units.
	* Modularity/Granularity is achieved by [encapsulating](https://en.wikipedia.org/wiki/Encapsulation_(computer_science)) information inside a section of code that has a well-defined client/user **interface**. Encapsulation is a means of [information hiding](https://en.wikipedia.org/wiki/Information_hiding). Separation of concerns is a form of [abstraction](https://en.wikipedia.org/wiki/Abstraction_(computer_science)). As with most abstractions, separating concerns means adding additional code interfaces, generally creating more code to be executed. The extra code can result in higher computation costs in some cases, but in other cases also can lead to reuse of more optimized code.
	* Don’t Repeat Yourself (D.R.Y.)
		* Consolidate repeatable code into reusable units
		* ⭐️ Don’t repeat yourself, but also don’t over-abstract.
			* Why? The goal of DRY is to avoid duplication, but it’s important not to take it to the extreme. Be ware of creating tightly coupled code that should have been loosely coupled. Each abstraction should have a clear, single responsibility and be easy to change independently.
			* Strive for a balance:
				* Extract common logic only when you see clear, repeated patterns that are unlikely to diverge.
				* Don’t force unrelated concepts into a single abstraction just to avoid repetition.
				* Prefer clarity (and loose coupling) over cleverness.
			* [Single Source of Truth (SSOT)](https://www.google.com/search?q=Single+Source+of+Truth+(SSOT)) is a better variant of DRY: ensure that every piece of knowledge or logic exists in only one place in your codebase or system. This reduces the risk of inconsistencies and makes maintenance easier.
	* ⭐️ Atomize everything (Principle of Atomicity)
		* [Small Focused Modules — Sindre Sorhus](https://sindresorhus.com/blog/small-focused-modules)
			* Think of node modules as Lego blocks. You don’t necessarily care about the details of how it’s made. All you need to know is how to use the Lego blocks to build your Lego castle.
			* By making small focused modules, you can easily build large, complex, durable systems without having to know every single detail of how everything works.
			* In addition, by having these modules as reusable packages, other people can reuse them, and when a module is improved or a bug is fixed, every consumer benefits.
			* It’s **not about LOC (Lines Of Code)**, but the complexity! ➞ Number of **indentations** is a good metric.
		* [The Building Block Economy — Mitchell Hashimoto](https://mitchellh.com/writing/building-block-economy)
			* AI is okay at building everything from scratch, but it is really good at gluing together high quality, well documented, and proven components.
	* [The Unix Philosophy](https://en.wikipedia.org/wiki/Unix_philosophy)

		> Do one thing and do it extremely well.

	* [The Art of Unix Programming](https://huam.ing/the-art-of-unix-programming)
	* Functions should only do one thing well. Keep functions small.

---

# Test everything

> [“Here’s a good rule on code correctness. All code you haven’t tested is wrong. All code you have tested is also wrong, but appears to work by coincidence. And code you’ve proven correct does the wrong thing, correctly.” — Tim Sweeney](https://x.com/TimSweeneyEpic/status/1190383627340783618)

> [“Write tests. Not too many. Mostly integration.” — Guillermo Rauch](https://x.com/rauchg/status/807626710350839808)

* Ensure your code is tested with, tons of “unit tests”, “integration tests”, and some “End to End tests”
* Code should have unit tests before it is approved for merging or refactoring.
* Write lots of automated tests at the granular level, and fewer of them at the higher level.
* Testing shouldn’t be an aftermath, and should be part of your development process.
* Tests you should write:
	* Happy path(s); if everything goes right, does the function work right?
	* Unhappy path(s); does the function properly handle errors or other invalid input?
	* Edge cases; does it correctly handle 0 inputs? null? 1?
	* Scale; does it handle 1,000 inputs correctly? 1,000,000? 1,000,000,000?
	* Regressions; if the function went wrong, write a test to ensure that it doesn’t do it again.
* The Golden Rules of test-driven development (TDD)
	* Don’t build what you can’t test.
	* Write a test before writing the code and focus on writing only the code necessary to pass the test.
	* Test as you build: TDD constantly repeats the steps of adding test cases that fail (no code written yet), passing them with unit testing (code written), and refactoring (code improved)
		* Example in Google Test Framework

			```text
			"System.NotImplementedException: ‘The method or operation is not implemented." → `EXPECT_NO_FATAL_FAILURE(FAIL());`
			```

---

A good developer always writes:

* Simpler code
* Well-documented code
* Well-formatted code
* Performant code

	> [“Computers exist to serve us, not the other way around. If it is not fast and reliable then it is wrong!” — Gary Bernhardt](https://x.com/garybernhardt/status/1007699924866093056)

* Secure code

---

#TODO

# [Mistakes engineers make in large established codebases](https://www.seangoedecke.com/large-established-codebases/)

> See also: [Chesterton’s Fence](https://www.google.com/search?q=Chesterton%E2%80%99s+Fence)

* The cardinal mistake is inconsistency. Lack of consistency is the primary long-term killer of large codebases.
* You must resist the urge to make your little corner of the codebase nicer than the rest of it. When you sit down to implement anything in a large codebase, you should always first go and look around for prior art, and follow that if at all possible. If you decide to start a new feature without following existing patterns , you better have a very good reason for it.
	* The main reason is that, as a general rule, large established codebases produce 90% of the value. In any big tech company, the majority of the revenue-producing activity (i.e. the work that actually pays your salary) comes from a large established codebase.
	* The other reason is that you cannot split up a large established codebase without first understanding it.
* Be very, very reluctant to introduce new dependencies. In large codebases, code often lives forever. Dependencies introduce an ongoing cost in security vulnerabilities and package updates that will almost certainly outlive your tenure at the company. If you have to, make sure you pick dependencies that are widely-used and reliable, or that are easy to fork if needed.
* If you ever get the chance to remove code, take it with both hands. This is some of the riskiest work in large codebases, so don’t half-ass it: first instrument the code to identify callers in production and drive them down to zero, so you can be absolutely certain it’s safe to remove. But it’s still worth doing.
