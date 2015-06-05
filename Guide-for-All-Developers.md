> [Wiki](Home) ▸ **Guide for All Developers**

# Guide for All Developers

[Ken Shimizu](https://twitter.com/vice_versus_) wrote this in his piece you can find over at [[Jobs Success Stories]] that explains the amount you just don't know still coming out of DBC.

> When I first started working, there were so many factors around writing code that I didn’t know, that it was hard for me to focus on coding itself. Learning the domain model, estimation, design collaboration, git flow, and a deployment process, all while trying to show your technical worth can be hard. It took me months to learn all these little skills, but if you can learn some of them before entering the workforce, you can really hit the ground running! Not only that, but you’ll be able to talk about them knowledgeably at an interview, improving your chances of getting hired.

## Continual Learning

Learning doesn't stop at DBC. Here's some more topics to start tackling for your software career.

* [Upgrade Your Terminal](Guide-Learning-Terminal)
	* [Bash](Guide-Learning-Terminal#bash)
	* [ZSH](Guide-Learning-Terminal#ZSH)
	* [Fish](Guide-Learning-Terminal#Fish)
	* [Vim](Guide-Learning-Terminal#Vim)
* [Technical Debt](Guide-Learning-Tech-Debt)
* [Git Workflow](Guide-Learning-Tech-Debt)
* [Design by Contract](Guide-Learning-Tech-Debt)
* [OO & OOD](Guide-Learning-OO)
	* [SOLID Principles](Guide-Learning-OO-SOLID)
	* [Object Interfaces](Guide-Learning-OO-Interfaces)


## More Things to Learn

### Upgrading Your Terminal

#### Bash

`WIP`

* [Bash Autocomplete for Git](http://code-worrier.com/blog/autocomplete-git/)

#### ZSH

`WIP`

* [Oh-my-zsh]()
* [Pretzo](https://github.com/sorin-ionescu/prezto) - A more lightweight OMZ (Thanks to [Stefano](https://twitter.com/stefanoschiavi)). [The difference between OMZ and Pretzo](https://github.com/sorin-ionescu/prezto/issues/611).

#### Fish

`WIP`

#### Vim

At some point, you're going to `ssh` into something, whether it be a virtual machine, a remote server, whatever. And when you want to edit a file, you're going to open up vim. Might as well make it look the way you would in a typical text editor. 

* [Turn on and off syntax](http://www.cyberciti.biz/faq/turn-on-or-off-color-syntax-highlighting-in-vi-or-vim/) via `~/.vimrc`
* [**Vundle**](https://github.com/gmarik/Vundle.vim) - Package manager for Vim

### Technical Debt

One of the most important ideas when working on a project is the idea of `technical debt`. When you start coding on a project, you make decisions at certain points that will incur some revisiting at a later point in time. If you don't take the time after coding a certain feature, or before the code goes into production, and address these things, whether it be to optimize an algorithm that's slowing down a system, or writing a necessary test you skipped over, you pay the consequences, sometimes severely, later on.

* [Paying Down Your Technical Debt](http://blog.codinghorror.com/paying-down-your-technical-debt/) - An excellent blog post explaining the what and why of Technical Debt.

### Git Workflow

[**Git Flow**](https://github.com/nvie/gitflow) - An extension of git that helps for working on single features on a large project that could go into production. Credits to Vincent Driessen and his branching model linked below. [Git Flow Cheatsheet](http://danielkummer.github.io/git-flow-cheatsheet/)

Here's Ken.

> Start using [a more professional git branching model](http://nvie.com/posts/a-successful-git-branching-model/) to build features and fix bugs. If you can, work with others so you can learn how to navigate conflicts. Ask mentors for advice on how to best avoid conflicts and safely merge code. Learn how to squash and amend commits, cherry-pick, create remote branches, and bisect. 

### Design by Contract

In [The Pragmatic Programmer](http://www.amazon.com/The-Pragmatic-Programmer-Journeyman-Master/dp/020161622X), Design by Contract, or DBC (not to be confused with Dev Bootcamp), discusses the importance of pre- and post-conditions.

> DBC is a software correctness methodology. It uses preconditions and postconditions to document (or programmatically assert) the change in state caused by a piece of a program. 
[Cunningham & Cunningham, Inc.](http://c2.com/cgi/wiki?DesignByContract)

* [One .NET developer's take on Design with Contracts](https://relentlessdevelopment.wordpress.com/tag/design-by-contract/)
* [Towards a Style of Contract Programming in PHP](http://blog.stuartherbert.com/php/2010/07/13/towards-a-style-of-contract-programming/)
* [DBC with PHP using assertions](http://www.terminally-incoherent.com/blog/2008/06/05/design-by-contract-in-php-with-assertions/)

### OO & OOD

#### SOLID Principles

[Wikipedia](http://en.wikipedia.org/wiki/SOLID_%28object-oriented_design%29)

#### Object Interfaces

From [Stack Overflow](http://stackoverflow.com/questions/2866987/what-is-the-definition-of-interface-in-object-oriented-programming):

> It is actually a concept of abstraction and encapsulation. For a given "box", it declares the "inputs" and "outputs" of that box. In the world of software, that usually means the operations that can be invoked on the box (along with arguments) and in some cases the return types of these operations.

> What it does not do is that it does not define what the semantics of these operations are, although it is commonplace (and very good practice) to document them in proximity to the declaration (e.g., via comments), or to pick good naming conventions. Nevertheless, there are no guarantees that these intentions would be followed.

## Additional Resources

### Blogs

* [Hacker News](https://news.ycombinator.com/news) - Not technically a blog, but social news for software developers. Has taken the place of so many predecessors like [Slashdot](http://slashdot.org/)

### Websites

* [Insights Data Engineering](http://insightdataengineering.com/blog/pipeline_map.html) - Webpage describing more technology tools, like file systems and nosql databases.
* [Startup Stash](http://startupstash.com/) - A curated directory of resources & tools to help you build your Startup
* [Bento](https://www.bento.io/) - Learn to code and what to code next - a grid of technologies and tools to research to learn as a developer.

### Podcasts

Want to continue learning about tech outside of DBC or work? Podcasts have become a great medium for learning more about anything you want, including programming. Feel free to continue contributing to this list.

#### Developers

##### [DevChat.tv](http://devchat.tv/)
* [Ruby Rogues](http://devchat.tv/ruby-rogues/) - A weekly roundtable panel show talking about Ruby and other full-stack web development. [Charles Max Wood](https://twitter.com/cmaxw), the show and network's creator, usually hosts the show, although not always.
* [Javascript Jabber](http://devchat.tv/js-jabber)
* [iPhreaks](http://devchat.tv/iphreaks)
* [Freelancers' Show](http://devchat.tv/freelancers)
* [Adventures in Angular](http://devchat.tv/adventures-in-angular)
* [RailsClips](http://devchat.tv/rails-clips)

##### Live Streams
* [Livecoding.tv](http://livecoding.tv/)

##### Selected Episodes
* [Matt Mullenweg Interview on The Tim Ferris Show](http://fourhourworkweek.com/2015/02/09/matt-mullenweg/)

##### Other Shows
* [Code Newbie Podcast](http://www.codenewbie.org/podcast) - Hosted by [Saron Yibarek](https://twitter.com/saronyitbarek) who runs [Code Newbie](http://www.codenewbie.org/) interviews different type of developers, from developers like [Zed Shaw](http://www.codenewbie.org/podcast/the-hard-way) of `Coding the Hard Way` book series to new developers. Also check out [Code Club](http://www.codenewbie.org/code-club), a place to host a small, virtual hangout to learn something new.
* [SVG Immersion Podcast](http://svgimmersion.com/) - [Rob Levin](https://twitter.com/roblevintennis) of [Mavenlink](https://www.mavenlink.com/) hosts this show with a guest to talk sometimes about SVG, but almost always about front-end development and UI/UX.
* [Build Podcast](http://build-podcast.com/)

#### Technology News

##### [TWiT.tv Network](http://twit.tv/)

Used to be a huge TWiT fan, so I've included some of their best-of shows.

* [This Week in Tech](http://twit.tv/show/this-week-in-tech/) - A weekly roundtable commentary of the week's tech news.
* [Tech News Today](http://twit.tv/show/tech-news-today) - A daily round-up show of tech news.
* [Security Now](http://twit.tv/show/security-now) - A security specific tech show of security news.
* [Triangulation](http://twit.tv/show/triangulation) - An interview show with luminary minds in tech.

##### [The Verge](http://www.theverge.com)

* [The Vergecast](http://www.theverge.com/label/the-vergecast)

#### Other Shows

* [Daily Tech News Show](http://www.dailytechnewsshow.com/)
* [Foundation](http://foundation.bz/) - A interview series with founders and entrepreneurs. Hosted by [Kevin Rose](https://twitter.com/kevinrose).

### Reading

* [The Pragmatic Programmer](http://www.amazon.com/The-Pragmatic-Programmer-Journeyman-Master/dp/020161622X) - If you didn't read this before or during your DBC experience, you should read this book. It goes through a slew of things you did at DBC like refactoring, testing, DRY, and debugging, but it also has things on estimation, design by contract, and power editing. Basically, it's not a book you read once. You return back to it after working and start to write programs differently after you've worked on a few projects.
* [Code Complete: A Practical Handbook of Software Construction](http://www.amazon.com/Code-Complete-Practical-Handbook-Construction/dp/0735619670/) - Microsoft's book on writing clean code, over a decade old. Recommended by most programmers I've met.
* [Coders At Work](http://www.amazon.com/Coders-Work-Reflections-Craft-Programming/dp/1430219483) - Interviews with successful programmers. From the same series as *[Founders At Work](#founders-at-work)*

#### Technology World

I don't know where to put there (ever-growing) list of books I have about technology. They really might not be pertinent to the world of being a developer, but none-the-less, I read too many books to count anyways.

* [The Innovator's Dilemma: The Revolutionary Book That Will Change the Way You Do Business](http://www.amazon.com/The-Innovators-Dilemma-Revolutionary-Business/dp/0062060244)
* [In The Plex: How Google Thinks, Works, and Shapes Our Lives](http://www.amazon.com/Plex-Google-Thinks-Works-Shapes/dp/1416596585)
* [Hatching Twitter: A True Story of Money, Power, Friendship, and Betrayal](http://www.amazon.com/Hatching-Twitter-Story-Friendship-Betrayal/dp/1591847087)
* [Steve Jobs](http://www.amazon.com/Steve-Jobs-Walter-Isaacson/dp/1451648545)
* [The Innovators: How a Group of Hackers, Geniuses, and Geeks Created the Digital Revolution](http://www.amazon.com/Innovators-Hackers-Geniuses-Created-Revolution/dp/147670869X)
* [Elon Musk: Tesla, SpaceX, and the Quest for a Fantastic Future](http://www.amazon.com/Elon-Musk-SpaceX-Fantastic-Future/dp/0062301233)
* [The Everything Store: Jeff Bezos and the Age of Amazon](http://www.amazon.com/Everything-Store-Jeff-Bezos-Amazon/dp/0316219282)

##### Entrepreneurship

* <a id="founders-at-work"></a>[Founders At Work](http://www.amazon.com/Founders-Work-Stories-Startups-Early/dp/1430210788) - Jessica Levingston interviews start-up entrepreneurs who grew their companies big. More about business in tech than in the technical details.

##### Start-ups

* [The Lean Startup: How Today's Entrepreneurs Use Continuous Innovation to Create Radically Successful Businesses](http://www.amazon.com/The-Lean-Startup-Entrepreneurs-Continuous/dp/0307887898) - Eric Ries describes his failed startup and what he has learned from advising other startups and watch them grow. He's working on a new book now, funded by backers on Kickstarter, so you should [check it out](https://www.kickstarter.com/projects/881308232/only-on-kickstarter-the-leaders-guide-by-eric-ries).
* [Zero to One: Notes on Startups, or How to Build the Future](http://www.amazon.com/Zero-One-Notes-Startups-Future/dp/0804139296) - Based on Peter Thiel's Stanford course and notes, the book goes through some trends Thiel has seen in the start-ups he invests in.
* [Venture Capitalists at Work: How VCs Identify and Build Billion-Dollar Successes](http://www.amazon.com/Venture-Capitalists-Work-Billion-Dollar-Successes/dp/1430238372)

#### Communities

* While technically not a book, [Brick By Brick](http://www.communitybuildingguide.com) is an online guide on how to build your own online community.