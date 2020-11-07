Before you dive into the notes, please make sure you have read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* [Quincy Larson](https://github.com/quincylarson) - Dallas, TX USA
* [Jim Ciallella](https://github.com/allella) - Greenville, SC USA
* [Jonathan Seubert](https://github.com/megajon) - Beaverton, Oregon USA - UX / Design
* [Oliver Eyton-Williams](https://github.com/ojeytonwilliams) - Brussels, Belgium - Full-time with freeCodeCamp
* [André](https://github.com/Ryuno-Ki) - Stuttgart, Germany - Frontend Engineer
* [Fran Zekan](https://github.com/Zeko369) - Zagreb, Croatia. University student and board game designer
* [Patrick San Juan](https://github.com/pdotsani), Software Engineer at Moody's Analytics, SF Bay Area USA.
* [Katie Noland](https://github.com/katien) - Denver, CA USA
* [Randy Dawson](https://github.com/randelldawson) - Santa Clara, CA USA

## Current Status
* [MVP Project Cards](https://github.com/freeCodeCamp/chapter/projects/1)
* [MVP Issues](https://github.com/freeCodeCamp/chapter/labels/MVP)
* [Issue Queue](https://github.com/freeCodeCamp/chapter/issues)

## Project Updates
Fran, who stubbed out much of the early code, has been busy with a number of projects and expects to return next week.

The pandemic slowed the development earlier this year, but development and PRs are continuing.  Quincy mentioned there freeCodeCamp chapters in some countries who have a handle on the pandemic, like China, and they can be beta testers for the MVP.

@katien has provided PRs to add a few URL-related fields which will help with virtual events. The core admin functionality for creating events is done. The user-facing page has not been developed and Fran suggested this as the next main component to tackle.

Ryuno-ki has worked on a few front-end items and needs to learn more about Apollo and GraphQL to proceed.

Jonathan continues to work on the email, but is having issues with the TDD (test-driven development) [framework producing errors](https://github.com/freeCodeCamp/chapter/pull/428).  Fran said he's look at #428.

Oliver suggested trying Github Actions to help build the development environment.  This would be similar to what freeCodeCamp is doing.

Randy asked if contributors are using Docker or the stand-alone.  @katien is using Docker just for the database. Jonathan and Fran haven't been using Docker. Fran and Patrick mentioned MacOS is slow with Docker.  @katien suggested adding Redis to Docker so people could use it for just the database if they want to continue hot-loading the local code.  Fran said we setup Docker to help Windows users avoid having to install PostgreSQL.

Fran suggested having a full-docker, semi-docker for just databases, and standalone. Fran said there is a IS_DOCKER flag in the .env and that may need some database commands to work correctly with or without _docker-compose exec_.

Fran mentioned Github Codespaces as a potential tool to spin up a Linux VM with VS Code on one-click, but it may cost money to the contributor.  Quincy said Gitpod is another similar tool that's been used by freeCodeCamp and there is a free-tier of hours. He's prefer to work with a familiar tool. Oliver will work on this action item.

Andre asked about using Google Authentication. Quincy said for the MVP we're still going to target just Google for authentication and can add in other options after MVP. A Websocks client is common to work around firewalls.

For adding events to someone's calendar, we can use a Add to Google Calendar button and an iCal file. Quincy is still interested in more direct integration with Google Calendar so attendees calendars can be updated if events are changed or cancelled.  For China, there's likely a clone with 1-to-1 functionality matched to Google Authentication and Google Calendar (possibly WeChat Auth).  Quincy said he can reach out to Chinese colleagues for suggestions. 

Fran asked about only using email for event notifications and using iCal and Add to Google Calendar.  Google has a function where you can use an iCal link to keep a calendar relatively in sync instead of importing the iCal file.

Auth0 would require Chapter instances to setup and pay for a provider whereas using Google Auth would simplify the application's authorization.

We talked about limiting the number of 3rd party services, specifically Google Auth, that need to be setup before an instance can be created. Email is definitely a requirement. China and government usage would be limited by things like Google integration.  Patrick was fine with this direction if it improves things for the user.

Jonathan feels he can get the emails working in the coming weeks once he gets past the TDD error in #428.

Fran said for sending email, it's not necessary for everyone to setup a 3rd party email transactions service.  For smaller groups, it's possible to use [well-known email services](https://nodemailer.com/smtp/well-known/).  This would be in addition to using SMTP with a 3rd party service for SPF, DKIM to validate a domain and send emails from it.

## Next Meeting
Quincy will share an invite on the [Discord #general channel](https://discord.com/channels/633401573002969128/633401573002969132) for the next meeting at the same time once we establish another meeting is warranted.