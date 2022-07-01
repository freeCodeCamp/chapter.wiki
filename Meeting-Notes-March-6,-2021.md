Before you dive into the notes, please make sure you have read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* [Quincy Larson](https://github.com/quincylarson) - Dallas, TX USA
* [Jim Ciallella](https://github.com/allella) - Greenville, SC USA
* [Fran Zekan](https://github.com/Zeko369) - Zagreb, Croatia. University student and board game designer
* [Patrick San Juan](https://github.com/pdotsani) - Software Engineer at Moody's Analytics, SF Bay Area USA.
* [Tom Noland](https://github.com/tomnoland) - Boulder, Colorado USA
* [Jonathan Seubert](https://github.com/megajon) - Beaverton, Oregon USA - UX / Design
* [Matthew MacPherson](https://github.com/paizle) - Full-stack (Java). Loves the front end/visual

## Current Status
* [MVP Project Cards](https://github.com/freeCodeCamp/chapter/projects/1)
* [MVP Issues](https://github.com/freeCodeCamp/chapter/labels/MVP)
* [Issue Queue](https://github.com/freeCodeCamp/chapter/issues)

## freeCodeCamp Updates
* Quincy and fCC's focus has been largely on fCC projects.
* We need to get Chapter moving again to prepare for the return to in-person meetup events around the globe.
* The [Data Science curriculum](https://www.freecodecamp.org/news/building-a-data-science-curriculum-with-advanced-math-and-machine-learning/) is outlined. Donations that will be matched by donor [Darrell Silver](https://twitter.com/darrellsilver).
* The [Localization of freeCodeCamp into Spanish and Chinese](https://www.freecodecamp.org/news/world-language-translation-effort/) is now live. And soon dozens of additional languages will follow.
* fCC launched its own [self-hosted community chat server](https://www.freecodecamp.org/news/introducing-freecodecamp-chat/). (UPDATE: This was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)
* Olivier couldn't make it, but he's been working to restore the fCC [Dev Docs](https://devdocs.io) and will remain available for Chapter work.

## Project Updates
* Fran said the admin CRUD functionality is relatively far along.
* The front-end, client side only has a few basic pages, no forms, and these pages need the most immediate attention to move along the [MVP user stories](https://github.com/freeCodeCamp/chapter/issues?q=is%3Aopen+is%3Aissue+label%3AMVP++label%3AUI%2FUX).
* Fran suggested we are looking at at least the 3-4 months for a usable MVP and more likely 6 months to get it in the hands of others. This assumes a return to the previous pace, as-needed meetings to keep up the momentum, and avoiding scope creep with new features.
* Fran is busy for the next 2-3 weeks, but plans to be available in 3 weeks.
* Quincy suggested we work on [outlining a "golden path" for a video demo to highlight the features / user stories of the MVP](https://github.com/freeCodeCamp/chapter/issues/445) as a way to get other developers and eventual _owners_ excited about the direction and progress.
* Fran talked about breaking the user stories into smaller tasks.
* Jim suggested we stick with the [user stories and Github MVP Project for the broader MVP goals](https://github.com/freeCodeCamp/chapter/projects/1), but add a task list to the top of the user stories with a more fine-grained checklist with links to specific issues and conversations. [#360](https://github.com/freeCodeCamp/chapter/issues/360) is an example of this pattern. 
* Patrick has more time available to take on the [authentication](https://github.com/freeCodeCamp/chapter/issues/437) and other tasks.
* The authentication package will use a Passport.js flavor to send login emails.  Patrick expects to reuse much of the code written for the previous / abandoned Google Authentication Auth direction.
* [Jonathan](https://github.com/freeCodeCamp/chapter/pulls?q=author%3Amegajon) has an [open #428 pull request for fixing an email resolver issue](https://github.com/freeCodeCamp/chapter/pull/428) and doing input validation. This needs review. Jim added Fran as a reviewer.
* Jonathan likes using [Node Mailer App](https://nodemailer.com/app/), which provides a local mail server with SMTP, as an alternative to "fake / dummy" 3rd party SMTP testing services, like [Ethereal](https://ethereal.email/) or [Mailtrap](https://mailtrap.io).
* Jonathan offered to create a lo-fi wireframe to supplement the [existing visuals](https://github.com/freeCodeCamp/chapter#ui--ux--design-references). Quincy suggested roughing things out in HTML instead of building an new visual representation.  Quincy didn't think sharing a newer Figma-style document with devs or users would be as effective in promoting the progress through a video and / or a roughly working demo application.
* Jonathan and Tom are having an issue rendering the front end, which seems related to Node 13 vs Node 14. Fran shared a likely fix in Discord, which involved removing`   "engines": {`
    `"node": ">=14.15.0",`
    `"npm": ">=6.14.8"`
  `}` from the package.json
* Tom suggested moving to Node 14.
* Tom had a working example on Heroku's free-tier, but it was crashing a lot. He restarted it and [shared the GraphQL page](https://chapter-server.herokuapp.com/graphql) as an example.
* Fran said we can host a development back-end on a cheap host, like Digital Ocean or Vultr, and have it public so developers can use a back-end URL instead of needing to run their own full back-end.
* Fran suggested a MailTrap account for the shared development back-end server.  We'll need to look into the terms of service and security implications of sharing an account.
* We are still planning to suggest Heroku as the default _instance_ hosting for MVP. _Owners_ will have the ability to host the MVP application on own server and tweak .env files manually, but the initial documentation will focus on Heroku deployment.
* Tom is interested in smaller, as-needed, meetings to get familiar with other areas of the application, like the Auth side.
* Matthew would like to put his experience toward the front-end development. He'll work with Jim and Jonathan to find a place to get involved, such as [#444](https://github.com/freeCodeCamp/chapter/issues/444) and homepage / navigation elements of [#349](https://github.com/freeCodeCamp/chapter/issues/349)
* Jim asked Tom for help with updating the Docker docs since some developers use Docker only for Postgres, others aren't using it and are running local services, while others are using Docker on different operating systems. Tom won't be available until the following weekend. 

## Chat
* [freeCodeCamp now has a self-hosted community chat server](https://www.freecodecamp.org/news/introducing-freecodecamp-chat/). (UPDATE: This was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)
* Quincy asked for a vote on moving away from Discord and everyone who voted was in favor.
* Quincy will create the new channel on [chat.freecodecamp.org](https://chat.freecodecamp.org) later today (March 6th). (UPDATE: This was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)
* Quincy will pin a message to Discord directing everyone to the new chat tool.
* The old Discord will not be deleted.

## Next Meeting
Quincy will share an invite on the [Chapter chat channel](https://chat.freecodecamp.org/channel/chapter) for the next meeting at the same time once we establish another meeting is warranted. (UPDATE: This was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)