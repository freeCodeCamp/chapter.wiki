Before you dive into Chapter, please make sure to read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* [Quincy Larson](https://github.com/quincylarson) - Dallas, TX USA
* [Fran Zekan](https://github.com/Zeko369) - Zagreb, Croatia. University student and board game designer
* [Oliver Eyton-Williams](https://github.com/ojeytonwilliams) - Brussels, Belgium - Full-time with freeCodeCamp and some time is now allocated to _Chapter_
* [Jim Ciallella](https://github.com/allella) - Greenville, SC USA
* [Ahmad Adabdolsaheb](https://github.com/ahmadabdolsaheb) - Istanbul, Turkey - Web designer with freeCodeCamp
* [Nick Carrigan](https://github.com/nhcarrigan) - Vancouver, WA, USA - full-time with freeCodeCamp for a few months and is mostly working on other fCC projects
* [Patrick San Juan](https://github.com/pdotsani) - Software Engineer at Moody's Analytics, SF Bay Area USA.
* [Tom Noland](https://github.com/tomnoland) - Boulder, Colorado USA
* [Jacob Bogers](https://github.com/jacobbogers)

## Project Updates
* Quincy wants to demo the **Chapter** application at the [upcoming _freeCodeCamp Summit_ on July 1, 2021](https://www.linkedin.com/events/6814236537761468416/).  Olivier will do a "Golden Path" demo to show a rough idea of what Chapter will look like.
* Fran has made process on workflows for the _user_, _admin_, and _organizer_, as he outlined in the ["Golden Path" issue](https://github.com/freeCodeCamp/chapter/issues/445#issuecomment-867204757) with a list of workflow tasks.
* Fran has implemented RSVPs and wait-listing (via [rsvps.on_waitlist](https://freecodecamp.github.io/chapter/tables/rsvps.html))
* The [iCal RSVP feature](https://github.com/freeCodeCamp/chapter/issues/436) is not fully implemented, but it is based on the [iCal specification](https://datatracker.ietf.org/doc/html/rfc5545), which is commonly supported.
* iCal will allow users of Google, Outlook, and other calendar systems to add, and even update, events onto their calendar. Google and Outlook will automatically add and update the events to their users' calendar based on an RSVP email that contain a proper iCal file.  Fran explained that this [iCal approach](https://github.com/freeCodeCamp/chapter/issues/445#issuecomment-867204757) avoids **Chapter** _administrators_ needing setup Google OAuth, plus it expands support beyond just Google users.
* Users of offline calendars and other non-Google, non-Outlook calendars can still download / click the iCal file within an email to import an event to their calendar of choice. However, any changes to the event would need to be re-imported.
* Fran mentioned the possibility of configuration for a private instance where _events_, _chapters_, _members_, _RSVPs_ and more could be behind a login. However, we agreed we'd not target the private implementation for the demo, and possibly not even for the [MVP](https://github.com/freeCodeCamp/chapter/projects/1).
* Fran mentioned the desire to add an events feed, or better a federation feature, for the eventual public release. Quincy decided we'd not mention the federation plans during the demo due to the limited time and since the direction of the feature is still unknown.
* Fran did a demo of a user RSVP-ing to a regular _event_ with a [capacity](https://freecodecamp.github.io/chapter/tables/events.html) and waitlist.
* Fran also showed off an "invite-only" _events_ where there's still an event.capacity, but where all RSVP requests need to be approved by the _organizer_.
* Oliver showed off examples of how sending emails are working.
* We talked about email sending servers and how using [SMTP as the sending protocol](https://github.com/freeCodeCamp/chapter/wiki/Meeting-Notes-February-23,-2020#email-service) will keep things simple. Though, we will still need documentation to remind the _administrator_ to do things like [setup email validation](https://github.com/freeCodeCamp/chapter/issues/283#issuecomment-590121269) if they are configuring a new sending server that doesn't already have SPF and DKIM records in place in the DNS.
* Fran showed a demo of clicking the "magic link" for _user_ authentication 
* RSVPs are currently public, but we may allow for a _user_ to set a personal privacy flag to obscure some of their info.  Or, perhaps the _organizer_ would set the _event_ or _chapter_ so RSVPs aren't public to the internet.
* Also, we may want waitlist and invite-only lists to not show a _user_'s information until they are confirmed.
* We agreed that an _instance_ of Chapter will have one organization, at least for now, and that we wouldn't focus too much on private / ["paywall" instances](https://github.com/freeCodeCamp/chapter/issues/445#issuecomment-853510547), at least for the [MVP](https://github.com/freeCodeCamp/chapter/projects/1)
* [On chat](https://chat.freecodecamp.org/channel/chapter), Jim mentioned that he can [re-generate the database schema](https://github.com/freeCodeCamp/chapter/issues/54#issuecomment-799653569) and push it to the [GitHub pages subdomain](https://freecodecamp.github.io/chapter/). (UPDATE: The chat was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)

## Next Steps
Oliver and Quincy will demo **Chapter** at the [upcoming freeCodeCamp Summit on July 1, 2021](https://www.linkedin.com/events/6814236537761468416/).

## Next Meeting
Quincy will share an invite on the [_Chapter_ chat channel](https://chat.freecodecamp.org/channel/chapter) for the next meeting once we establish another meeting is warranted. (UPDATE: The chat was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)