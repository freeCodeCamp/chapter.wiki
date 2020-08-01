Before you dive into the notes, please make sure you have read the following:
* [_Chapter's_ README](https://github.com/freeCodeCamp/chapter/blob/master/README.md)
* [_Chapter's_ Vision](https://github.com/freeCodeCamp/chapter/wiki/Vision)

## In Attendance
* Project Lead: [Quincy Larson](https://github.com/quincylarson) - Dallas, TX
* [Ayotomide Oladipo](https://github.com/tomiiide) - Nigeria
* [Jim Ciallella](https://github.com/allella) - Greenville, SC
* [Patrick San Juan](https://github.com/pdotsani) - San Francisco Bay Area, CA
* [Jonathan Seubert](https://github.com/megajon) - Outside of Portland, OR - UX / Design
* [Bodo Eichstadt](https://github.com/bodo) - Berlin, Germany
* [Tim Chen](https://github.com/timmyichen) - San Francisco Bay Area, CA
* [Oliver Eyton-Williams](https://github.com/ojeytonwilliams) - Brussels, Belgium - Full-time with freeCodeCamp
* [Fran Zekan](https://github.com/Zeko369) - Zagreb, Croatia 
* [Vivek Agrawal](https://github.com/vkweb)

## Current Status
* [MVP Project Cards](https://github.com/freeCodeCamp/chapter/projects/1)
* [MVP Issues](https://github.com/freeCodeCamp/chapter/labels/MVP)
* [Issue Queue](https://github.com/freeCodeCamp/chapter/issues)

## Project Updates
Quincy shared thoughts about online events / conferences / meetups not replacing in-person events. He referenced a general decline in engagement of conferences he's attended. ComicCon, one of the largest in North America has a significant decline in attendance, despite being free to attend from home.


Fran asked to compare Redux + [SWR](https://github.com/vercel/swr) + React 3 to [TypeGraphQL](https://github.com/MichalLytek/type-graphql).

We have a large Redux store which caches API responses, but it has a lot of extra lines of code that's boilerplate.  We're also using Typescript, which requires more overhead in the code.

## Refactoring to TypeGraphQL

Fran said TypeGraphQL would significantly simplify the front-end code. TypeGraphQL uses the types to infer and build the resolvers. One downside is the back-end structure wouldn't be as familiar as current Express back-end. 

Jonathan raised concerns about the refactor. Fran said a refactor would keep most of the code the same, but with wrappers for GraphQL.

Timmy suggested contributing may be harder since it's a new abstraction. Fran said the JSON definitions should be easy for new-comers to read than the Redux code.

Quincy shared a cautionary tale about adopting tools too early with LoopBack in the freeCodeCamp project.

If the project is easy to swap in, and swap out if it stops being supported, then Quincy agreed with the change. He said GraphQL is well-used and TypeGraphQL appears to be well supported with [well-written documentation](https://blog.logrocket.com/how-build-graphql-api-typegraphql-typeorm/).

Timmy agreed GraphQL is solid, but that TypeGraphQL is still an unknown.

If we had to replace TypeGraphQL in the future, then it should be easy if the community guidelines are followed without touching the client.

Jim asked how a REST vs GraphQL change would impact 3rd party API calls. Fran said this would replace the REST API with GraphQL. GraphQL is self-documenting and type-safe and should be "simpler" for 3rd parties to interact with the API.  

Fran also wants to split the NEXT.js portions into two apps to speed up the 30-60 seconds it currently takes to reload the custom server.  We didn't agree to the reason or need to change this, but Timmy will review Fran's PR regarding this issue.

# Staging Environment / Hosting

Ayotomide suggested a staging environment to deploy each merge to Chapter's master branch the app so people can see it on a URL.

Fran shared a few notes on the costs and options for deploying to a host like Digital Ocean or Vultr.  Heroku still prefers the ability for an instance owner to edit their environment variable / configuration in the hosting companies interface.

Ayotomide suggested the staging deploy process and host should closely mirror the "1-click" deploy we're eventually offering for the _instance_ _owner_.

Quincy suggested we pay for Heroku, since that's the most likely simple host for early adopters.

Fran is going to setup a free Heroku. Oliver, Ayotomide, and Fran will work to copy a working Heroku configuration to a paid freeCodeCamp Heroku teams account.

## Email
Jonathan is looking into the tech stack at this point and hasn't jumped into the email issues.

There are at least 12 issues on the MVP board with email in the issue title.

Jim suggested tagging the email issues with an "Email" tag.

Bodo offered to be part of the email conversations.

## Public-facing Interfaces

Ayotomide is working on the admin interfaces and is going to move recent work and the previous user flows into the main Figma account.

Vivek shared Figma edit rights with Ayotomide.

## Auth

Patrick was able to get authentication setup with Auth0 and Google. He asked if we could use Passport instead of Auth0 and Quincy and Fran agreed.

## Documentation
The [Owner FAQs](https://github.com/freeCodeCamp/chapter/wiki/Owner-FAQs) page now has roughed-in notes on system dependencies / variables, such as an email / SMTP server, Google Auth account, file storage) and hosting costs. 

## Next Steps
* Fran is going to refactor the code to use TypeGraphQL.
* The rest of us attendees will wait for his refactor and continue on our specific areas.
* Newer contributors were encouraged to setup a local environment and ask questions in Discord and can find the ["Beginner Friendly" issues tagged on Github](https://github.com/freeCodeCamp/chapter/issues?q=is%3Aissue+is%3Aopen+label%3A%22Beginner+Friendly%22).
* Oliver, Ayotomide, and Fran will meet on setting up a Heroku staging environment

## Next Meeting
Quincy will share an invite for the Saturday, August 15st meeting at the same time, 18:00 UTC.