Before you dive into Chapter, please make sure to read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* [Quincy Larson](https://github.com/quincylarson) - Dallas, TX USA
* [Fran Zekan](https://github.com/Zeko369) - Zagreb, Croatia. University student and board game designer
* [Oliver Eyton-Williams](https://github.com/ojeytonwilliams) - Brussels, Belgium - Full-time with freeCodeCamp and some time is now allocated to _Chapter_
* [Jim Ciallella](https://github.com/allella) - Greenville, SC USA
* [Vaibhav Singh](https://github.com/vaibhavsingh97) - Mumbai, India
* [Patrick San Juan](https://github.com/pdotsani) - Software Engineer - SF Bay Area USA.
* [Paul Gamble](https://github.com/paulywill) - Barrie, ON - Canada
* [Robert Bertram](https://github.com/eolculnamo2) - North Dallas, TX, USA - learned to code 4 years ago on fCC and is now a full-time develop
* [Sajith Pradeep](https://github.com/sajithPradeep) - Kerala, India
* [Nick Carrigan](https://github.com/nhcarrigan) - Vancouver, WA, USA - full-time with freeCodeCamp for a few months and is mostly working on other fCC projects
* [Jonathan Seubert](https://github.com/megajon) - Beaverton, Oregon USA - UX / Design
* [Jonathan Martinez](https://github.com/Jmartimus) -  Dallas, TX, USA - invited by Robert Bertram

## Project Updates
* Per Oliver, we are past many of the bottlenecks in the code base and we're getting to the point where contributors can easily hop in and start contributing with less ambiguity
* Oliver added RenovateBot has been added to keep the 3rd-party packages up to date.
* Oliver has worked on the testing and linting tools to ensure things are stable for contributors.
* [Jonathan Seubert got the email resolver roughed in](https://github.com/freeCodeCamp/chapter/pull/428). It will still need authorization and testing, but it works well enough to send an email. He hopes to shift work more on the front-end of the application.
* The [contributing docs have been updated to include GitPod and Windows / WSL shell options](https://github.com/freeCodeCamp/chapter/pull/580).
* Fran has added a skeleton for the public-front end pages seen seen in the [Figma documents](https://www.figma.com/proto/q7DikyL3N0c4CUWxHNa97i/Chapter-Prototype?node-id=1%3A2&scaling=scale-down).
* Most of the admin pages are rendering a basic page too.
* The [password-less email authentication is roughed in by Patrick](https://github.com/freeCodeCamp/chapter/pull/464). Fran has done more work on wiring this into the rest of the application.
* Fran added [Chakra UI](https://chakra-ui.com) and built most of the new pages with it. Fran is suggesting Material UI be replaced by Chakra.
* Fran talked about using TailWind vs [SASS or JSS](https://github.com/freeCodeCamp/chapter/pull/476).  He is suggesting using Chakra UI and it's built in styles.
* [SchemaSpy](https://freecodecamp.github.io/chapter/) has been added under the GitHub pages _gh-pages_ branch as an [interactive database schema](https://github.com/freeCodeCamp/chapter/blob/master/CONTRIBUTING.md#schema).  It is [manually refreshed](https://github.com/freeCodeCamp/chapter/issues/54#issuecomment-799653569).

## Next Steps
* Fran plans to work on wiring up the authentication in the coming days.
* Fran said the data is mostly fetched into the application pages and other contributors can take that data and work on implementing the UI.
* A visual of the workflow for the MVP is mostly mapped out in the [Figma doc by Ayotomide Oladipo](https://www.figma.com/file/ehgBfxoLKrlSZH0uftD6dA/Chapter-Trial?node-id=0%3A1)
* Jim will continue to improve the [contributing documentation](https://github.com/freeCodeCamp/chapter/blob/master/CONTRIBUTING.md) and we'll add a [TROUBLESHOOTING.md file to help with errors for third-party tools like Docker and WSL](https://github.com/freeCodeCamp/chapter/issues/471). 
* We'll start using Chakra UI and start replacing the Material UI. Fran suggested we shouldn't delay other tasks, but we will plan to remove Material UI from the application before the MVP so it doesn't bloat the code base.

## Next Meeting
Quincy will share an invite on the [_Chapter_ chat channel](https://chat.freecodecamp.org/channel/chapter) for the next meeting once we establish another meeting is warranted.