Before you dive into the notes, please make sure you have read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/issues/47#issuecomment-543006930)

## In Attendance
* Project Lead: [Quincy Larson](https://github.com/quincylarson)
* [Timmy Chen](https://github.com/timmyichen)
* [Fran Zekan](https://github.com/Zeko369)
* [Jim Ciallella](https://github.com/allella)
* [Alex Bott](https://github.com/abott1222)
* [Jim Cummins](https://github.com/jimthedev)
* [Cecilia Constantine](https://github.com/ceciliaconsta3)
* [Chris Gonzalez](https://github.com/ChrisMGonzalez)
* [Nikhil John](https://github.com/nik-john)
* [Vivek Agrawal](https://github.com/vkweb)
* [Ariel Barboza](https://github.com/xariel)
* [Dhara Vihol](https://github.com/Dhara159)

## Vision & Near-term Thoughts
* Introduction
    - Quincy is eager to replace Facebook groups and Meetup.com with Chapter
    - Facebook Groups gets spam and unrelated content & no attendee email exports
    - Meetup.com is expensive & no attendee email exports
    - Quincy said statistics confirm email is the most ubiquitous and frequently checked form of online communication
    - Some [fCC Facebook groups](https://www.facebook.com/groups/free.code.camp.Greenville/) have withered or slowed as the conversations were moved to other platforms, like Slack, Discord, etc.
    - _Chapter_ would help organizers by allowing them to access email attendees and not have to rely on a specific communication platform.
    - [fCC created a basic prototype](https://study-group-directory.freecodecamp.org/) of a local _Chapter_ index for local FCC chapters to help with discovery and SEO, but the prototype will be replaced by similar MVP features in Chapter
    - Elastic Search on a Docker instance is used for the [fCC Forums](https://www.freecodecamp.org/forum/)
    - _Chapter_ would be used immediately by FCC and other non-profits and free groups
* Replacing Meetup.com will create a "discovery" problem for meetup organizers. 
* We will make a best effort to help people find chapters by implementing good SEO practices.
* _Chapter_ will initially be better for organizations that have an existing audience (social media, email, in-real-life) because they will be able to easily invite those people to _Chapter_ versus having to build the audience AND bring them to Chapter.
* Engaging with an audience through a website's forum or messaging system is hard, so Quincy suggested organizers can rely on email to make announcements. Thus, there will be no built-in forum or messaging system for the MVP. 

## MVP
* MVP stories will be converted into cards on [Github Projects](https://github.com/freeCodeCamp/chapter/projects)
* We confirmed that "organization" is the top-level entity of a running server instance
    - Each organization can have 1 or more "chapters".
    - "Group" is not a term we'll use in the context of describing the user stories, as it has a vague context.  
* Chris moved the "Filter Events" user story from issue [#83](https://github.com/freeCodeCamp/chapter/issues/83) to [#84](https://github.com/freeCodeCamp/chapter/issues/84), as we decided it was not part of an MVP 
* Nikhil suggested, and Quincy agreed, to adding an "admin" user to go with the "organizer" and "participant"
* Users will automatically join a _Chapter_ when they RSVP to it.  As a future feature, we may allow RSVP by invite, or approval, only

## Yes to TypeScript
* A vote was taken and the result of those who voted was 5-5.
* Quincy asking if the existing developers would agree to not abandon the development in the near-term. They agreed, so Quincy broke the tie and said we'll start with TypeScript.
* The initial files will by TypeScript files with mostly javascript inside.
* There will be minimal "typing" and the most active front-end developers said they will help people who have questions.
* Also, it was suggested that contributors could submit JS on a pull request and others can help add any TypeScript.
* Once there are basic examples inside the codebase it should act as an easy way for people to learn it.
* Chris was interested to learn TypeScript via being exposed to it through Chapter.

## Next.js
Pros and cons were discussed, but it was suggested the concerns have easy workarounds and/or shouldn't be a problem the scope of the _Chapter_ project.

### Pros
* It's the up-and-coming framework with local meetup groups popping up
* Server Side rendering
* Uses styled-jsx out of the box which is not as steep of a learning curve as learning another CSS-in-JSS tool
### Cons
* Not as mature as Express or Angular
* Has an issue with trailing slashes
* Style Components require some extra configuration to work

## Review of Pull Request #78
* [#78](https://github.com/freeCodeCamp/chapter/pull/78) contains the bare bones front-end and back-end setup and needs technical reviewers
* Fran (@Zeko369) will do a technical review of this critical PR.
