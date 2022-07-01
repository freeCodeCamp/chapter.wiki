Before you dive into Chapter, please make sure to read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* [Quincy Larson](https://github.com/quincylarson) - Dallas, TX USA
* [Oliver Eyton-Williams](https://github.com/ojeytonwilliams) - Brussels, Belgium - Full-time with freeCodeCamp and some time is now allocated to _Chapter_
* [Jim Ciallella](https://github.com/allella) - Greenville, SC USA
* [Tom Mondloch](https://github.com/moT01)


## Project Updates
* Oliver mentioned [Ravi](https://github.com/Ravichandra) has been an active current contributor.
* We've been making steady progress on the MVP issues.
* Oliver has been reviewing the "MVP tagged" issues are filling in some gaps.
* Tom has helped add [authorization / permissions tables and some other tweaks to the database](https://dbdiagram.io/d/617ae3f8fa17df5ea673e3ea) to update the [existing database schema](https://opensource.freecodecamp.org/chapter/)
* Blockers
    * There's a feature where if you email an [iCal file it will update a Google Calendar](https://github.com/freeCodeCamp/chapter/issues/436)
    * Oliver has been researching how to implement authorization in GraphQL and said you write code that handles a particular request so there's no built in feature specifically for managing auth. He's going to do more research but we agreed we're not changing the framework and if it's not "private by default", then we need to be more careful about security in the code. Oliver will continue the lead on the authorization related code.
    * Deployment is still a bit of a question mark. Quincy suggested handing it off to the fCC internal staff for initial deployment at chapter.freecodecamp.org
    * Quincy said the near-term focus shouldn't be on how other _owners_ will deploy, [via Heroku, or otherwise](https://github.com/freeCodeCamp/chapter/issues/355). We fill figure out deployment once MVP is live on fCC as an "eat your own dog food" example for others to see.

## Next Steps
* Jim will do usability research about if other event services automatically provide an event-specific link where calendar services can poll for any cancellation or update changes to the event.  Calendars of interest to start are Google calendar, iPhone calendar, and Outlook calendar.
* Quincy asked Oliver and Tom to focus primarily on Chapter development in the coming weeks.
* Tom will review open MVP issues and help close them through PRs.
* Quincy has reviewed the [open MVP issues](https://github.com/freeCodeCamp/chapter/issues?q=is%3Aissue+is%3Aopen+label%3AMVP) with Oliver and was able to narrow our focus for the coming weeks by re-labeling some of those as ["roadmap"](https://github.com/freeCodeCamp/chapter/issues?q=label%3ARoadmap).


## Next Meeting
Quincy will share an invite on the [_Chapter_ chat channel](https://chat.freecodecamp.org/channel/chapter) for the next meeting once we establish another meeting is warranted. (UPDATE: The chat was later switched back to [Discord](https://discord.gg/QbQd7BpaaH) in mid-2022)