Below is an outline of what I believe may be a best practice for teams developing xAPI projects in any format. It represents some lessons learned from coding and serving as a project manager for our team. It borrows a bit from some aspects of [Domain Driven Design](https://martinfowler.com/bliki/DomainDrivenDesign.html). Our xAPI project was not domain-driven; maybe it should have been. 

This isn't a solution for every team; internal and external environmental factors may dictate projects operate in other ways. 

## The Goal

The xAPI code should match the domain expert's mental model wherever possible. This might be articulated by the learning designer, or the SME (subject matter expert) depending on how your project is structured. Teams can create environments where everyone participates in the concept, creation, and revision of xAPI statements without needing to be coders. This allows them to bake their mental model into the whole project, from the bottom up. Their language will be the language of your data; their story will be the story of your data. An important side benefit is that you need minimal documentation because the code uses language everyone can understand. xAPI is then more maintainable. 

The core principle of this technique is [ubiquitous language](https://martinfowler.com/bliki/UbiquitousLanguage.html) — a powerful concept for cross-functional teams where they all use the same language, with the same words. For example, the SME calls a learning activity a "steering a boat," then we should have code that corresponds to "steering a boat." We should probably also design the learning experience to have something that behaves like "steering a boat."

## xAPI is Language-Based

xAPI is already ubiquitous. It's designed and maintained by a community who wants to leverage non-technical, learner-centric language. This positions it beautifully for cross-functional collaboration!

### xAPI Statements are Natural Language

At its most basic, an xAPI statement is a simple sentence: it has a subject, a verb, and an object. The verb is always past tense — after all, we can only track what has already happened, not what will happen or is happening! The subject has always acted upon some sort of object, so we call them the actor. For example:

`Doug steered whaleboat #10.`

```swift
Actor: Doug
Verb: steered
Object: whaleboat #10
```

You don't need to be a coding whiz to understand that, but if you've ever looked at a JSON object you might see how this can come together to become actual real code. Since it's built with natural language, I believe once xAPI is better known, it will be powerfully leveraged in true domain-driven environments alongside functional programming.

#### Your Team's Dictionary Already Exists (Probably)

xAPI has all the verbs ready to go — with citations! It's just like looking things up in a dictionary, and indeed it's meant for that. Everyone on the team can look at an xAPI JSON statement and find a reference its meaning, just in case they forget or need a refresher. This keeps everyone on the same page. For example, [steered](https://profiles.adlnet.gov/profile/7664a2a0-1da3-4ec1-a3ba-421023d60dc2/concepts/4134edf8-b86e-4362-a844-20185291e400) is a verb used by the Department of Defense Education Activity group. It has a unique identifier and a crystal-clear use-case:

```swift
IRI - The IRI used to identify this in an xAPI statement.
https://w3id.org/xapi/dod-isd/verbs/steered

CONCEPT TYPE
Verb

CONCEPT NAME - English (en)
steered

DESCRIPTION - English (en)
Guide or control the movement of a vehicle, vessel, or aircraft, for 
example by turning a wheel or operating a rudder. 
```

In the case above, Doug was operating a sweep oar to steer the boat. Steered certainly looks like a good contender for our verb, and we haven't even written a single line of code yet. It almost feels like cheating. 

xAPI is meant to be [interoperable](https://xapi.com/blog/semantic-interoperability/) — you can take any profile and all statements associated with it, and plug them into any other xAPI-configured database! Better yet, you don't have to reinvent the wheel because these incredibly useful dictionaries are public! Anyone can access [robust, open-source profiles](https://profiles.adlnet.gov/search) with use-cases from ship navigation to video marketing to the internet of things. 

If it doesn't exist, you can even publish your own profile. In fact, we may soon need one for AI projects. 

#### Collaborate to discover ubiquitous language

Discovering your ubiquitous language is not a one-way process. It should involve the domain expert — the SME — first and foremost, as well as the data people, engineers, learning professionals, and anyone else who's going to make an impact on your project (a champion learner too). In short: the whole team! Here are some exercises that might jump-start an xAPI project:

  - Discuss your learners and what information you want to collect from them. Should they be placed into groups? Maybe you already have compelling personas to use that the team wants to embody with data. These and more are likely your first Actors, as well as the seeds of more refined xAPI like contexts.
  - Discuss (or review) learning objectives and how they will be measured. This is the beginning of your Objects.
  - Poke around the [ADL Profile Server](https://profiles.adlnet.gov) for verbs, use-cases, or profiles that your team thinks are a good match. If nothing fits, you can create your own profile. Create a collaborative document that everyone can use and edit.

Here is the verb list our team collaborated on, nothing fancy… just a Google Sheet (you can find the whole sheet [here](https://docs.google.com/spreadsheets/d/1qf47gYZWVAjUKNVpsd0DShU309cwUStDkfxgojpdWrY/edit?usp=sharing#gid=0).

![Our team's verb list](https://i.imgur.com/rtjgZPB.png)

None of this is set in stone. We iterated. For example, tracking multiple completions was discovered as a core functionality later on, and the team had a discussion on the most sensible way to achieve this. We captured it in this document. Your team should welcome change! 

### Design Code Together 

You can develop code collaboratively without writing a single line. Teams, which should include the domain expert, the developer, the data person, and the learning champion, can work together on building the best xAPI statements. Consider, for example, a team designing an app with a `big, red scary button`:

> **Scary button expert:** "That `big red scary button` is really important, because if lots of people click it, I'll know they are brave. And bravery is ideal for learning! I want to know they are ready."

> **xAPI developer:** "Is the button on every page?"

> **Learning designer:** "Common learning wisdom says one `big red scary button`'s enough."

> **Web designer:** "I can add a unique name to it, if there's only one. What should we call it?"

> **Scary button expert:** "My team and I have always called it the `Big Red Scary Button.`"

> **Web designer:** "Our css and html guide says we put dashes between words. How about `big-red-scary-button`?"

> **xAPI developer:** "And when the actor clicks with it, I think that's an Interaction according to the ADL profile we're using. So, we'll send the info to the LRS whenever that happens. How about we call our workflow here `send the big red scary button statement`?"

> **Data person:** "Yeah, that will make sense. I can track that easily."

… and so on. Meanwhile, the  project manager is jotting down notes or writing on a whiteboard to capture the logic:

```javascript
send the big red scary button statement =
    button ID =
        big-red-scary-button
    actor:
        learner's name
    verb:
        interacted
    object:
        unique id:
            our-website.com/big-red-scary-button
        definition:
            name:
                big-red-scary-button
            description:
                wow! [actor name] clicked the big-red-scary-button! :D
        result:
            the user told us they were brave by clicking the big-red-scary-button.
```

This plain-language text is something that (hopefully) everyone on the team could read, workshop, and approve. The cool thing is that it translates pretty well to production code. Take a look at the below, and perhaps you can understand the developer's reasoning in broad strokes. In fact, a team who collaborated on this statement might even be able to understand, in broad strokes, what the javascript below is doing… and if they can understand that, they can collaborate more deeply and effectively with cross-functional teammates! 

```
function sendTheBigRedScaryButtonStatement(buttonId) {
  setupXAPIConfig();
  var actorName = actor;
  var actorEmail = "team@chatsouffle.com";

  var statement = {
    "actor": {
      "mbox": "mailto:" + actorEmail,
      "name": actorName,
      "objectType": "Agent"
    },
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/interacted",
      "display": { "en-US": "interacted" }
    },
    "object": {
      "id": "https://doughahn.github.io/chat-souffle/" + buttonId,
      "definition": {
        "name": { "en-US": buttonId },
        "description": { "en-US": "wow! " + actor + " clicked the " + buttonId + " :D" },
      },
      "objectType": "Activity"
    },
    "result": {
      "response": actor + " told us they were ready to learn by clicking the " + buttonId
    }
  };
  
  // Send the xAPI statement
  sendXAPIStatement(statement, buttonId);
};
```

How awesome would it be to design your data before writing a single line of code, to embody your learning activities in the very bones of your application? 

Working together to logic out how the learning experience will measure learning equips the whole team to collaborate on a higher level, perform code reviews together, maintain their app, deploy and adapt with greater frequency, and avoid writing tedious documentation that can get out-of-sync with reality (here, the code serves as documentation in and of itself). Realistically your learning team won't be reading javascript (nor should they be expected to, that's not their job!), but with a hand in designing the code they're going to have a deeper and more meaningful engagement with the data and the measurable learning outcomes they helped define. 

### Use lo-fi tools for hi-fi output

Twine, being a nonlinear experience, required some collaboration on user flow. This, of course, should embody learning objectives and functionality. Drawing a map (and collaborating on it!) was very helpful to the team — the learning professionals were able to get a bird's-eye view of their storyboard, the data people were able to think about flow, and the developer was able to frame out nodes faster.

![Our team's Twine map](https://i.imgur.com/dOIqvkc.jpg)

Twine also requires each page to have a unique title, which is great for hooking into bits of code. It's also something logical learning designers and data people can examine. Performing a collaborative audit of the learning experience can help everyone understand things from a content governance perspective.

Our team's content inventory came in handy after a user wrote to us and said they wanted a progress tracker. We built a map of all the passages in the Twine game with a JavaScript array that used the page titles. This document was crucial in turning that around quickly.

![Our team's content inventory](https://i.imgur.com/Hh6leH7.png)

As a final note, we can all think about "code" before writing a single line of code. In the example below, some core functionality for navigation clicks, verification, loops, and voids is sketched out. Note that the LRS is outside the boundary of our app.

Megan Torrance of Torrance Learning likes to use a [pipette metaphor](https://www.youtube.com/watch?v=FGJ5_bvk52Q) for non-coders and xAPI novices. Perhaps you can see that in action here. 

![Rough logic on a board](https://i.imgur.com/XfzZUgM.jpg)

Use whatever works for you — tablet, dry-erase, paper, post-it-notes — there's no wrong way, and that's what makes these projects fun! 