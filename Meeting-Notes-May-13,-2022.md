Before you dive into Chapter, please make sure to read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* [Quincy Larson](https://github.com/quincylarson) - Dallas, TX USA
* [Oliver Eyton-Williams](https://github.com/ojeytonwilliams) - Brussels, Belgium - Full-time with freeCodeCamp and some time is now allocated to _Chapter_
* [Jim Ciallella](https://github.com/allella) - Greenville, SC USA
* [Tom Mondloch](https://github.com/moT01) - Wisconsin USA - works with the learn platform and curriculum
* Naomi Carrigan - Vancouver, WA USA - works with fCC on curriculum
* [Muhammed Mustafa](https://github.com/Sboonny) - India 
* [Devin Lane](https://github.com/DevinCLane) - San Francisco, CA USA - Dev and Musician
* [Christopher Ehrlich](https://github.com/c-ehrlich) - Vienna, Austria
* [Rafael D. Hernandez](https://github.com/RafaelDavisH) - Virginia, USA - works with fCC on Spanish translations
* [Phil Sawatsky](https://github.com/philsawa) - Woodstock, Ontario Canada
* Brad Taniguchi - Los Angeles - Typescript developer
* Eliot Sanford techieEliot Jackson, Mississippi USA - Leads fCC Study Group and Developer
* Illenia Magoni - works with fCC
* Ismail Tlemcani
## Project Updates
* Quincy talked about the desire to make it each for meetup groups, like freeCodeCamp study groups, to coordinate events. In the case of fCC, this could be thousands and the cost of hosting these on other platforms isn't sustainable for fCC and many other organizations around the world.
* The user interface (UI) is in good shape and there aren't any major gaps in the UI.
* The libraries are in place, but the application doesn't have authorization implemented.
* The [MVP Issues](https://github.com/freeCodeCamp/chapter/issues?q=is%3Aissue+is%3Aopen+label%3AMVP) are up-to-date and good issues for contributors to review
* Event changes are currently only send over email. There's still a desirable feature to [update Google calendars with update changes](https://github.com/freeCodeCamp/chapter/issues/1044), but this would be a late MVP feature.
* The hope is to have the app deployed for freeCodeCamp to test in the summer.
* Thanks to gikf (sanity on chat) and Oliver for getting the [schema up to date](https://opensource.freecodecamp.org/chapter/
)
* There's currently [no user interface for banning users](https://github.com/freeCodeCamp/chapter/issues/98) and Tom asked if this is an MVP label

## Review of Issues
* We moved the [Demo video feature](https://github.com/freeCodeCamp/chapter/issues/445) to the [Roadmap](https://github.com/freeCodeCamp/chapter/issues?q=label%3ARoadmap+is%3Aclosed) issues since Oliver already did one for the [fCC July 2021 Summit](https://www.youtube.com/watch?v=auaGiP2pP64&t=2097s)
* We moved the [Search bar feature to the Roadmap since there will initially be about 10 fCC chapters testing the first iteration of the application.
* [Closed issues on the Roadmap](https://github.com/freeCodeCamp/chapter/issues?q=label%3ARoadmap+is%3Aclosed) are for future consideration, after the MVP, and we will re-open those issue as needed.
* We talked a good deal about updating calendars, like Google Calendar, automatically using a .ics file.  We have [previous research that suggests Meetup.com and Eventbrite .ics files do not update calendars](https://github.com/freeCodeCamp/chapter/issues/436#issuecomment-1126278885) when an event changes, or when a new .ics file is sent. However, [Google Calendar uses a `METHOD:REQUEST` version of the .ics files](https://github.com/freeCodeCamp/chapter/issues/436#issuecomment-1126278885) that does automatically update events on a Google Calendar when an updated .ics file is received in a Gmail inbox.
* Quincy suggested about 90% of freeCodeCode newsletter recipients use Google / Gmail and he believes a focus on Google Calendar API is warranted and he shared concerns about if the [.ics/iCal/webcal file direction](https://github.com/freeCodeCamp/chapter/issues/436) is the most usable and reliable way to keep calendars up to date.
* The fCC team talked about trimming the initial scope of [role-based](https://github.com/freeCodeCamp/chapter#terminology) authentication to lighten the MVP. The _organizer_ role may not be implemented until later to cut down on the somewhat duplicate needs of _owners_, _administrators_, and _organizers_
* The target it to have an slimmed-down MVP application that 5 or 10 selected freeCodeCamp chapters can test out by the summer.
* Any future meetings will be announced on [chat](https://chat.freecodecamp.org/channel/chapter/thread/tNYS6w436fjsgwai2) if/when they are necessary.