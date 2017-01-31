## What Exactly is GSoC?

TLDR; it's where you spend your summer writing code for awesome open source projects sponsored by Google, making $$$$ and rep along the way. 

[Google Summer of Code](https://summerofcode.withgoogle.com) is a global program focused on introducing students to open source software development. Students work on a 3 month programming project with an open source organization during their break from university. Since its inception in 2005, the program has brought together almost 11,000 student participants and 10,000 mentors from over 113 countries worldwide. Google Summer of Code has produced over 50 million lines of code for 515 open source organizations.

As a part of Google Summer of Code, student participants are paired with a mentor from the participating organizations, gaining exposure to real-world software development and techniques. Students have the opportunity to spend the break between their school semesters earning a [stipend](https://developers.google.com/open-source/gsoc/help/student-stipends) while working in areas related to their interests.

In turn, the participating organizations are able to identify and bring in new developers who implement new features and hopefully continue to contribute to open source even after the program is over. Most importantly, more code is created and released for the use and benefit of all.

The GSoC programme has produced some amazing Open Source Student Developers across the years, giving them a great deal of respect from their peers and lots of credibility early on in their career often leading to them landing their dream jobs and internships.

<hr>

## What is WolfBeacon? Who are you guys?

*[WolfBeacon](http://wolfbeacon.com) is the World's first Open Source Cross-Platform Hackathon Aggregation, Organization & Management Software. Built by Hackers, for Hackers*. WolfBeacon streamlines the process of searching for Hackathons and serves as an all-in-one package when it comes to building your own Hackathons.

Having been built by a diverse and passionate team of university students from across the planet, WolfBeacon aims to provide a seamless experience for both Hackathon Organizers and Hackers so that more developers can become interested in taking their theoretical skills and applying them outside of the classroom. *Awareness*, *Hacking* and *Community* are the pillars WolfBeacon is built on. 

A few salient features (some current, others upcoming) are:

* The world's first API that lists out all the world's Hackathons around you, sorted by distance(default) when you you simply enter your coordinates. 
* Mobile first. You can check our Hackathons, learn more, apply, receive updates and much more without any hassles. No more missing out on deadlines application dates.
* With WolfBeacon sponsored Hackathons, the process of organizing a Hackathon becomes super simple. Simply create your Hackathon and let us take care of registrations, organizations and streamlining the process.
* Our Apps cater to all your needs and have all the tools you need as a Hackathon participant and a organiser. Whether you need help at a WolfBeacon sponsored Hackathon venue (support tickets) or need to send updates to all the folks (notifications), we have you covered at every step.

<hr>

## Student Application Guidelines

Thinking about contributing to WolfBeacon? That's great! We're always on the lookout for passionate students, developers, Hackathon Experts and Open-Source Ninjas. A few basic qualities we are looking for in potential GSoC students are:

* Passionate about about our cause, e.i Hackathons, Hacking, FOSS and Community!
* Take the time to *be detailed* and never leave any pixel untouched.
* Be *self motivated* and take responsibility your own work.
* Have *strong communication skills* and *good work ethic*.
* If you're a developer, we implicitly assume you have a command over basic tools like Git(squashed commits, anyone?)


We're not looking for any sort of *contract developers* or folks who are in it for the short run. We're looking for long term developers who are as excited as we are about WolfBeacon. The GSoC project is only going to be a small part of your journey with us so we'd like you to keep that in mind before you submit a proposal. What's in it for you? We have our own set of exclusive **perks**.

* We have a *enviable* set of sponsors. They've been gracious enough to offer us their otherwise paid services so we've got access to bleeding edge technologies like Bare Metal High Performance Container Hosting infrastructure by [Cycle.io](https://cycle.io), separate authentication infrastructure [Auth0](https://auth0.com), a fully featured [jRebel](http://jrebel.com/) license. And these names aren't even the half of it!
* Sponsored Opportunities to attend the best Hackathons across the planet *#hype*
* AWS credits, Free domains, Stickers and all the good stuff. *#awwwwyeah!*
* Excellent networking opportunities with our talented community and team members. We have open source ninjas,ex-GSoCers, students who are really experienced with their stack and many of them have worked or interned at enviable places.

#### How to Apply

Interested in WolfBeacon? Awesome! The basic process would be:

1. Introduce yourself in the Disqus section and present a short abstract of your interpretation of the project.
2. Join the Slack channel (see the contact section) where you can discuss ideas with mentors, community members and other folks.
3. Start formalising the requirements, get specific and spec out a great proposal on [Google Docs](https://docs.google.com/document/u/0/?usp=mkt_docs)
4. Paste a link to proposal in the Disqus section with comments/feedback enabled on your doc so you can get feedback. 


We'd prefer you *not* private message the mentors. We're an Open Source community and believe in transparency. You can always contact the admin for any specific queries (See *contact* section).

<hr>

## Projects

### 1. WolfBeacon Analytics Project

The main objective of this project is to build a WolfBeacon's Analytics Platform. An integral part of every system in 2017 is the data you can extract from it and manipulate it so that you will be able to provide a better experience for everyone.

WolfBeacon's Analytics Platform will allow Hackathon Organizers to reach deeper into the interactions and reviews of workshops/ events and the Hackathon itself. With a modern and clean UI paired with UX design strategies, the Analytics Platform will revolutionize the way Hackathons are organized and how feedback is responded to within the coming years. 

We're looking for talented and passionate Front-end developers who will take a mock-up into a full functioning application with their development skills.

*Skillset*: HTML/CSS/JavaScript, [React.js](https://facebook.github.io/react/)(preferred)/[Angular.js](https://angularjs.org/), [jQuery](https://jquery.com). This goes without saying but we expect you to come up with wireframes, prototypes and adhere to all the typical roles that a UI/UX/Frontend developer would normally undertake. Some basic understanding of Analytics/Data Science is a plus but not a requirement per say.

**Admin:** [Ralph Maamari](https://www.linkedin.com/in/ralphmaamari)
 
**Mentors:** [Avikant](https://www.linkedin.com/in/avikantz) & [Akshay](https://www.linkedin.com/in/nairakshay)

<br>

### 2. WolfBeacon Backend Project

The WolfBeacon Server forms the Backend and API which is utilised by all the apps . We've also built the world's first API that shows you all the Hackathons around the planet in ascending order of their radial distance on simply entering your coordinates. Well, that's just one of the things that makes the backend so cool

The challenge is to apply solid software engineering principles and continue work on building a robust, scalable Backend. Initial challenges would involve shifting to the new Auth0 API implementation and using v1 of the Spring Security toolkit provided by Auth0, implementing a CI/CD pipeline integrating the Cycle API which would enable faster deployments to production and including featured Hackathons endpoints, User Hackathons endpoints and profiles with the help of user data from Auth0.

*Skillset*: JAVA (highly proficient), [Spring-Boot](https://projects.spring.io/spring-boot/), [Hibernate](http://hibernate.org/), [Docker](https://www.docker.com/), familiarity with [Auth0](https://auth0.com) and [Cycle](https://cycle.io)


**Admin:** [Ralph Maamari](https://www.linkedin.com/in/ralphmaamari) 

**Mentors:** Alex

**Note:** The Backend project makes for a rather challenging and demanding task since familiarity/experience with the current codebase and all the relevant technologies is a must. We're on a tight deadline and since all the apps are dependent on the Backend, it's imperative that we get tested code into deployment ASAP. With that being said, we're looking forward to proposals from developers with a few solid years of experience and/or those who have already been contributing to WolfBeacon.

<hr>

## Contact

* As far as GSoC specifics go, we'd like to have it on the Disqus thread on the bottom of our gsoc ideas page.

* To communicate with other members and potential students to share ideas, join our official [Gitter](https://gitter.im) GSoC chat room  
[![Join the chat at https://gitter.im/wolfbeacon/gsoc-17](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/wolfbeacon/gsoc-17)

* If you have suggestions/questions/specific queries which cannot be answered in public, feel free to email us at hello@wolfbeacon.com

