# Owner Frequently Asked Questions

## Pre-setup

<details>
<summary>Who should use Chapter?</summary><br />

**Chapter** is a self-hosted event registration platform for organizations with local chapters.

See the [Vision Statement](https://github.com/freeCodeCamp/chapter/wiki/Vision) and [README](https://github.com/freeCodeCamp/chapter/wiki/Vision) for more on the purpose and intended audience.
</details>

<details>
<summary>What is the terminology used by Chapter, e.g. instance, chapter, organization?</summary><br />

The vocabulary used for the project is described in the [Terminology section of the project's overview page](https://github.com/freeCodeCamp/chapter#terminology). 
</details>

<details>
<summary>Are there any dependencies or 3rd party services involved?</summary><br />

* Email: Organizations may relay transaction emails originating from the _instance_ through a remote SMTP server, including:
  - your organization's existing SMTP relaying services
  - 3rd party service (ex. Amazon SES, Mailgun, Mailjet, Sendgrid, Postmark, Mandrill, etc).
  - Though, it may be possible, _localhost_ email relaying is not suggested or supported. 
* User-generated files/uploads: may require a 3rd-party S3-compatible storage service. Instances which are self-hosting with a locally mounted read-write file system can opt for local file storage.

</details>

<details>
<summary>How much will it cost? Is it really free?</summary><br />

The **Chapter** application is free, but there will likely be some cost to run / host the application.

We are building it for nonprofits, including our own at [freeCodeCamp](https://www.freecodecamp.org), but the application is not limited to nonprofits. Anyone can use the software for free under our [license](https://github.com/freeCodeCamp/chapter/blob/main/LICENSE). 

There is no paid tier. There are no advertisements. Your organization gets the same tool we're using.

Organizations may be able to leverage existing hosting services for little or no extra cost. Otherwise, organizations can expect fees from $5-25 USD per month.

Your organization will pay for, own, and control the **Chapter** _instance_ and any associated accounts and data.

* Web Hosting: For simplicity, a "1-click" host will be suggested for organizations without an existing, capable hosting platform with a cost of as little as $10 USD per month. If your organization has existing hardware or cloud infrastructure, then your _administrator_ should be able to provide an accurate estimate. In some cases, **Chapter** could be hosted in parallel at no extra hosting cost.
* Email: Organizations with existing SMTP or transaction-based email services can expect little to no extra cost, but this depends on the volume of notifications (reminders, account notices, etc) which originate from your **Chapter** instance. Otherwise, the cost of a new 3rd party email sending server can range from free (up to 62,000 emails per month) to  per 1000 emails, to $15 USD per month for up to 100,000 emails per month.  Costs would increase based on volume of emails sent per month.

</details>

<details>
<summary>What are the minimum hardware requirements to run Chapter?</summary><br />

Requirements will vary based on usage, but we anticipate an _instance_ of ***Chapter*** can be run on the lower / cheaper tiers of most hosting platforms.</details>

<details>
<summary>How many local chapters can we support as our Chapter instance scales up?</summary><br />

There is no built in limits to the number of _chapters_. However, your _organization_ will need to provide hosting with enough resources to accommodate any higher levels of traffic and resource requirements.

The hosting resources and marginal costs of supporting each additional local chapters on the same infrastructure should be very low.  So, hosting hundreds of local chapters and their thousands of combined users on a single _instance_ should not be prohibitively more resource or cost intensive than hosting a few local chapters.
</details>

<details>
<summary>Can Chapter be run on our existing hardware / server?</summary><br />

Yes, if your _organization_ has an existing web server infrastructure running an up-to-date Linux operating system.</details>

<details>
<summary>Can Chapter be run under our existing web domain? Or, is a sub-domain or new domain needed?</summary><br />

Running **Chapter** within a sub-directory / sub-path of an existing website will not be initially supported. A sub-domain, like  chapter.freecodecamp.org, is the expected configuration. </details>

<details>
<summary>Our organization is new and doesn't have any chapters yet. Is this tool for us?</summary><br />

If you don't have chapters yet, we recommend starting with some of the social network event tools. This will also help people discover your event.

Chapter is designed more for organizations that already have existing participants in their events, and existing awareness of their communities.
</details>

<details>
<summary>How soon will Chapter be available for my organization to install?</summary><br />

We don't have a hard launch date, but you can watch our [MVP project board](https://github.com/freeCodeCamp/chapter/projects/1) to check in on the progress. Once the ["open" MVP issues](https://github.com/freeCodeCamp/chapter/issues?q=is%3Aissue+is%3Aopen+label%3AMVP) are completed [freeCodeCamp](https://www.freecodecamp.org/) will begin initial with their local study group chapters to work toward a stable public release.
</details>

<details>
<summary>Can freeCodeCamp provide a Service Level Agreement (SLA)?</summary><br />

At this time, we can't enter into any contracts or make guarantees.

However, as an open-source project, anybody will be able to [create issues](https://github.com/freeCodeCamp/chapter/issues) and request features, and our project contributors will help as much as we can.

If your organization has developers, we would welcome their open source contributions to the project as well.
</details>

## Setup

<details>
<summary>What technical skills or knowledge is needed to install Chapter?</summary><br />

The initial setup and configuration of an _instance_ of **Chapter** will require the experience of a system administrator, IT administrator, DevOps, and/or someone with a solid knowledge of web hosting and working with 3rd party software-as-a-service applications.

**Chapter** is built using popular open source tools like [Node.js](https://nodejs.org), [Next.js](https://nextjs.org), [PostgreSQL](https://www.postgresql.org), and [Docker](https://www.docker.com).
* [Tech Stack Summary](https://github.com/freeCodeCamp/chapter#tech-stack)
* [Technical Details](https://github.com/freeCodeCamp/chapter/blob/main/CONTRIBUTING.md#server-side-technical-documentation)
</details>


<details>
<summary>Is there technical support?</summary><br />

A best-effort at support will be provided by our development community volunteers at [the **Chapter** project's "Issues" queue](https://github.com/freeCodeCamp/chapter/issues).</details>
</details>

<details>
<summary>How does an owner differ from an administrator?</summary><br />

Each _instance_ will have only one _owner_ and this role will have the ability to perform anything functions within the _instance_. 

The _owner_ will be a "super-administrator" in that they will be able to change _instance_-level configuration, such as integration keys for 3rd party services, inviting or disabling _administrators_.

 The _administrators_ will not be able to add other _administrators_ or change the role or permissions of the owner.
</details>


## Post-setup
<details>
<summary>How is the Chapter application kept up to date?</summary><br />

**Chapter** will tag minor and major releases which can be deployed by a series of manual steps by your _organization's_ IT staff / _owner_ on a schedule they define.</details>

<details>
<summary>Why are our Chapter instance's emails going to into recipients' spam folders?</summary><br />

The most common reason for spam is missing or incorrect DNS validation records. This typically involves adding SPF and DKIM records. The email service you've configured to work with **Chapter** will have documentation on how to properly setup these records.</details>