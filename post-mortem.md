The following is a post-mortem of everything related to the creation & theoretical continuation of Jarvis.

## Why I built Jarvis

There were a few key issues in Gambit which I believed could not be easily resolved due to how close to the core of the application they live. In no particular order,

- *Stateful application*. A stateful app is well regarded as bad practice. An example side effect of this is requiring server restarts after every content change.

- *Making changes to the router is troublesome*. The part of the code in charge of routing incoming SMS is a single 250 line long catch-all function.

- *Admin process*. There are 3 places admins must edit content, two are not intended to be used that way (Heroku env & Mongo DB) & one is using a CMS nobody in the organization actively works with. On top of all of that, SMS admins still use Mobile Commons regularly, and occasionally touch the legacy SMS Games system.

- *Mobile Commons tie-in*. Gambit heavily relies on mData & the mobile commons API for various functionality (eg: Segmenting users). However given the high risk the organization has assigned to Mobile Commons, and the desire to expand beyond it (eg: Facebook Messenger), we should not use mData anywhere in our messaging applications.

- *Misc. complications*. The QA process is not codified, the deploy process is unnecessarily cumbersome, we use packages like root-require which explicitly say not to use in production, `app.locals` is incorrectly used in every file, etc..

I made the decision to start fresh with a new set of principles in mind.

- *Modularity*. We should build applications that let us more fluidly integrate with the rest of our services & offer more options for our users.

- *Platform Agnostic*. Whether its Slack, Twilio, Mobile Commons, Facebook Messenger, Snapchat, we should treat all messages equal (& only write code once to support them all!)

- *Scalability*. We should be able to scale horizontally to meet traffic demands, saving the organization money & enforcing the idea of a 12 factor app.

- *Administration*. Our staff need the ability to rapidly iterate and test new messaging ideas. Any barriers to content creation should be broken.

## Where I got

I started working on Jarvis early December with the principles outlined above. It went through a re-write or two as I discovered better & simpler approaches to model data & architecting the app. Mid-December I had a good whiteboard session with Sergii where I outlined many of these ideas to make sure I was heading in the right direction. Before winter break, I promised James I would have a working MVP by the time we got back. While that is technically true, it wasn't as complete as I wanted even for an MVP, so in a way that was a failure of me not being able to properly estimate my time. Regardless, this is where I got with it.

### Conversations

Every time a user sends in a keyword (or we broadcast them, etc), a new conversation is initiated. A conversation is a document that keeps track of all the messages, user, etc. Conversations are a natural way of framing this data & have made this much simpler to wrap your head around in comparison to an mData.

### Nodes

Jarvis is built on the premise of nodes connected in a tree structure. Nodes can accomplish simple tasks such as printing a message, or complex tasks such as completing a reportback. All of the logic for these tasks is self-contained in the relevant node.

Every conversation has a "pointer" which is a node ID. Nodes are able to update this pointer when they want to advance through the flow. Additionally, there is an option to run nodes recursively. So for example, you could have a signup node, a segment node, and a print node all execute in sequence. 

In terms of completed work, the admin nodes, signup+reportback, segment node, and some basic generic nodes are done. Adding in something like a Reaction node or a Competition node would be very straight forward.

### Platform Agnostic

Everything I've mentioned so far is a significant contributor to Jarvis being platform agnostic. I managed to crank out a generic HTTP endpoint, Twilio endpoint and a Slack bot for Jarvis. They all work equally the same because the underlying core only cares about Jarvis messages & conversations. There are specific files for each platform that are in charge of converting Jarvis data to/from API specific language.

### Segmentation

Part of sending effective messaging is being able to target our members with content we know they care about. In the Jarvis world, the possibility of segments is "limitless". Admins can pop in a segment node anywhere they want, and call the segment anything they want. So each campaign could have a signup segment, but it could also put users into an environmental campaign segment.

### Profile refactor/Northstar /v2/

Jarvis relies on Northstar oAuth rather than deprecated legacy auth. This was simple to implement but worth noting because it both future proofs us & makes integration with other DS services easier in the long-run. Additionally, I dramatically changed the idea of "profile fields". Currently in MoCo we have several hundred profile fields that are no longer used, but the idea of being able to set persistent profile fields is still valuable. In Jarvis, you should either A) Rely on the relevant API to get the data, or B) Store it on the profile if not applicable or difficult otherwise. For example, the mobile number is readily available by Northstar, so that is not stored in Jarvis. (It also solves the problem, what happens if a user changes there phone number? I don't think Gambit would reflect those changes).

### Dev Env

Jarvis has clear setup guides for installing the app, filling out ENV vars & seeding the database with content all in the README. _It's not using Git Flow_. There are also commands to run tests, lint & enforce strict mode. This is all to allow for deploying often rather than doing large bulky deployments once every day or few weeks.

## What I still wanted to build

While I was able to accomplish quite a bit, I still wanted to touch a few more crucial systems I believed to be necessary for Jarvis to launch in production.

### Broadcasting

I can already see your face exploding, but here me out & revisit the core principles of Jarvis,

> Our staff need the ability to rapidly iterate and test new messaging ideas. Any barriers to content creation should be broken.

Without doing this ourself, we'd have to broadcast through MoCo. MoCo can't broadcast outside SMS, which means admins now need to broadcast in 1+n places (n=number of platforms other than SMS), and developers need to support a more complex web of integrations. When you add on the need to create new conversations from broadcasting, support for the complex segmenting Jarvis provides, this would turn into a nightmare. I've thought through quite a bit on how to make a v1 broadcast solution for Jarvis that accomplishes the following,

1) Fault tolerance. If everything fails in the middle of the broadcast we must automatically pickup where we left off.
2) Speed. We need to send a message to potentially several million people, this should be "quick" & not impact the performance of the rest of the system.
3) Concurrency. We need to be able to run multiple broadcasts in parallel.

This Github issue is a literal, unorganized mind-dump filled with Jarvis terminology, but it explains how to accomplish this for a good V1 implementation. https://github.com/DoSomething/jarvis/issues/9

### Support

With the conversation model this should be relatively straight forward to think about, I think the big issue I ran into was deciding between all the options available for implementing this. Not sure if that is a good or a bad problem to have?

### API

Message Broker requires access to Gambit for some of its functionality. Some of this would have to be mapped over to new terminology (eg: /v1/signups would change), some endpoints would be heavily modified (eg: /v1/campaigns) and some new ones would be added for features such as relative reminders.

## What I would improve

If I had the time to continue working on Jarvis, these are the things I would heavily consider improving.

### Flow complexity

I think getting adjusted to how nodes go from one to the next can still be quite confusing to wrap your head around. Part of this is the naming, part of this is the obscurity of what is going on behind the scenes. I think a good debate could be had on whether nodes identify themselves as "continuous", staff configures that, or whether we should even have the property at all. Additionally for the Reportback node specifically, I built a "continuous" override, which added another small notch to the already complex logic.

### Administration

With Jarvis I achieved my goal of Admins not directly editing the Mongo DB, making keywords in Mobile Commons, or restarting after changes. Admins actually edit Jarvis through Jarvis, and it works! The messaging flows are straight forward & quick to do. However, with the org moving towards contentful for all of our content storage needs, I think Jarvis should also live in this unified admin interface.

With the removal of admin nodes, we should also remove "protocols" which were essentially a firewall within Jarvis to block users from touching admin commands. The removal of protocols would make the schema a tad cleaner but more importantly the queries & logic around keywords easier.

### Slackbot

Implementing Slack will be easy they said...

Technically it was, but there are some problems with the Slack API when it comes to bots (:shakes-fist:). Slack gives bots a subset of permissions, which has blocked a few things for me. Example, if you send Jarvis a photo over Slack, you also have to make the file public. The Slack API supports this, but not for bots. Thus, to improve the Jarvis slackbot we would need to make it a Slack App that uses there oAuth system.

Additionally, I added a `slack_id` to the Northstar user doc but didn't get a chance to actually use it & quickly stored it on the Jarvis user (Bad!).

### Tests, documentation

Before I rewrote Jarvis a few weeks ago, I had solid test coverage on most of the app. However, post-rewrite I was more focused on code wrangling than tests so the coverage is not complete. I would make the argument to not deploy Jarvis until more test coverage is present. In the same vein as tests, documentation also took a back seat. However most of what I've explained in this post-mortem should end up in a wiki as an example. (I technically did document _a_ dev-ops step for seeding remote databases... :D)

# "Executive Decisions"

There are two key decisions that were made around Jarvis (Still open for debate if people would like to challenge them)

1. *Maintain conversation across platform*. This means you could get a relative reminder on Facebook, but send the photo over SMS, and Jarvis understands it is all the same flow.

2. *Always post RB*. We did some math, and we're losing several thousand Reportbacks in Gambit.
There are a total of 5,726 which have *never* been submitted. By running the following query, we can check how many Reportbacks have a quantity but no photo.

```js
db.getCollection('reportback_submissions').count({$and: [{quantity: {$exists: true}}, {photo: {$exists: false}}]})
```

At the time of writing this, that number is 3,125. As a business, we seem to value the photo much more than the number. Which means currently in Jarvis, there is no reportback_submissions table. All Reportback data is sent out of Jarvis to the appropriate service. Additionally, Jarvis does not collect a caption.

Also to follow up on the data,

746 reportbacks have a quantity + photo but have never been submitted
```js
db.getCollection('reportback_submissions').count({$and: [{photo: {$exists: true}}, {submitted_at: {$exists: false}}]})
```

171 reportbacks have a quantity, photo, caption and have never been submitted.
```js
db.getCollection('reportback_submissions').count({$and: [{caption: {$exists: true}}, {submitted_at: {$exists: false}}]})
```

73 reportbacks have a quantity, photo, caption, why_participated and have never been submitted.
```js
db.getCollection('reportback_submissions').count({$and: [{why_participated: {$exists: true}}, {submitted_at: {$exists: false}}]})
```

Both James & I believe this further validates the need to stop storing reportback data in Gambit.

## Final thoughts & recommendation

Given my focus is not the future of messaging, I cannot make this decision for #team-odoyle. However, I strongly recommend the adoption of some of the modular & scalable ideas presented in this post-mortem. Chat bots have the opportunity to meet young people where they're at, and thus have incredible growth potential for the organization. However, in order to scale to meet those users, and provide them with great content & interactive features, we need a platform which can fill that need.

(Also adopting the name Jarvis would be cool, since it is the actual chatbot of the Marvel universe haha)
