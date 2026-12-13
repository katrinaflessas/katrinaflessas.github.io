---
layout: essay
type: essay
title: "Who Needs Another Playlist?"
date: 2026-12-13
labels:
  - Artificial Intelligence
  - Software Engineering
  - Bowz Bops
---

## I. Introduction

I had a pretty good list of features ready when my software engineering professor asked what problem our app solved for students at the University of Hawaiʻi at Mānoa.

Apparently, I also had a pretty good list of features Spotify could add.

That conversation left me with a much harder programming problem than I’d anticipated. How do you give someone a reason to use a music app when they already have a music app?

By then, I’d used ChatGPT for everything from studying physics to writing React components. In ICS 314, Software Engineering I, I also used it to work directly with our GitHub repositories. Having an explanation available the second I got stuck made it easier to keep going. Having working code available just as quickly made it remarkably easy to skip over the part where I figured out what I was doing.

With [Bowz Bops](https://bowz-bops.github.io/), my first app with a team, I got to find out what happens when you have both of those conveniences and still have to answer your professor’s question.

## II. Personal Experience with AI

I’ve quoted a few of my actual messages, lowercase and all. Where I’m reconstructing a prompt from the task, I’ve marked it as a paraphrase.

### 1. Experience quizzes

I used ChatGPT to check answers and explain concepts. My question was usually along the lines of *I picked this answer. Why would the other one be wrong?* (paraphrased). Comparing two choices helped me figure out which word in the question mattered. Giving away my pick first also gave ChatGPT an opportunity to agree with me. I’d get more out of asking it to explain both options before showing my answer.

### 2. Practice quizzes

While practicing TypeScript, I apparently had enough ESLint configurations for two people. I asked, *Why am I getting a duplicate TypeScript ESLint plugin error in my practice quiz folder?* (paraphrased). ChatGPT suggested running ESLint with one explicitly selected configuration. That gave me a way to isolate the problem. It also meant I could get through practice without figuring out why ESLint was finding two configurations in the first place.

### 3. Quizzes

On a timed React quiz where AI was allowed, I asked ChatGPT to recreate the Boardroom page using React and Bootstrap (paraphrased). It supplied the CSS and complete components, including `TopMenu`, `CenterText`, and `BottomFooter`. Under a timer, getting that much code at once was incredibly convenient. If you’d handed me a blank file afterward, though, I’m much more confident I could have identified the components than written all the CSS from memory.

### 4. Essays

For my [design patterns essay](https://katrinaflessas.github.io/essays/bowz-bops-design-patterns.html), I asked ChatGPT to write a draft and then told it to “make it so its written for an audience that is the public since its going in my portfolio.” That changed how much background the reader needed. Anyone can understand how strange it would be to log in and see my playlists under *My Playlists*. That made a better starting point than a definition of a design pattern. I’ve used AI to draft this reflection, too. The awkward part of asking AI to sound like me is that it can write a perfectly convincing sentence about an experience I never had.

### 5. Final project

After my professor questioned our idea, I asked, “can you give me some specific ideas on problems we can solve without having to coordinate with groups/events continuously?” I liked the idea of helping students meet through music. I was a little less excited about accidentally signing us up to maintain a campus events calendar.

My next two questions were “so basically add a discover people site to it?” and “how would we connect the people together?” That second question finally got me somewhere. Imagine recognizing a song you love on the profile of someone in your major. Now you have something to talk about the next time you see them in class.

<img class="img-fluid rounded" style="max-width:100%;height:auto" src="https://bowz-bops.github.io/images/screenshots/m3/discover-people.webp" alt="Bowz Bops Discover People page with a major filter and search for songs or artists">

*Our team’s Discover People page, shown with demo data. My favorite detail is the little “My major (Computer Science)” button. It gives me a reason to look here instead of opening Spotify.*

AI helped me explore ideas before our team meeting. It couldn’t tell me whether two students would actually start a conversation. We could demonstrate the search working. Proving that it helped someone make a friend would take feedback from students who used it over time.

### 6. Learning a concept / tutorial

I asked, “how do i test them on an isolated neon branch?” I was nervous about trying database changes while other people were using the app. Walking through a separate Neon database branch and a Vercel preview made the distinction click. A Git branch gives me a separate version of the code. Two versions can still write to the same database if they use the same connection string. Following the instructions was easy enough that I had to stop and ask myself which database the preview was actually using.

### 7. Answering a question in class or in Discord

My teammates and I used Discord to figure out which changes were ready to merge. I sometimes used ChatGPT to help word my replies. At one point I asked, “do i need to change my discord message?” It helped me trim down my messages. Apparently, I can turn a quick update into a technical essay, too. The catch was timing. An approval or a new commit could make a beautifully worded update inaccurate before I sent it.

### 8. Asking or answering a smart question

I asked, “i mean adding migrations won't hurt the database will it? as long as i don't take away existing migrations?” Reading that back, I was practically begging for a yes. Keeping the old files preserves the history. A brand-new migration can still drop a column. The useful follow-up was how to test the change in isolation. I learned to ask for a way to check my assumption, especially when I really wanted it to be true.

### 9. Coding example

My request for Spotify autofill was essentially *Can the app fill in the song title and artist when someone pastes a link?* (paraphrased). Here’s a small example of the parsing problem. Given `/track/abc123?si=xyz`, I wanted `abc123`. Seeing how `new URL(link).pathname` leaves out the query string made that easy to follow. The example also left a question open. What happens when somebody pastes a playlist link into the song field? Extracting an ID alone doesn’t tell me it belongs to a track.

### 10. Explaining code

While working with ChatGPT on my design patterns essay, I needed to explain how a saved playlist gets from Prisma to a card on the screen. Following one playlist through the database query and into a React component made the code easier to understand. I also had to look farther up the page than I expected. The card could display every field correctly while the query supplied somebody else’s playlists.

### 11. Writing code

Apparently, I have strong opinions about how much of a song title someone should have to type after they’ve already pasted a Spotify link. My answer is none. I wanted Bowz Bops to fill in the title and artist automatically. I also used ChatGPT to write code for the Spotify embeds and the full-page profile editor. When I asked for several changes at once, I added “don't merge though” because I wanted to try them in a preview first. That saved me time getting the features ready for feedback, but it made troubleshooting more complicated. My follow-up question was “ok thats good now how do i preview and test it?” Next time I’d take one feature at a time and figure out how I’m going to test it before asking for code.

### 12. Documenting code

I asked for help updating our developer guide and acceptance tests to match the app (paraphrased). AI was handy for turning a feature into steps somebody else could repeat. For example, after editing a profile, reload it and check that the changes are still there. I had to compare the instructions with the current interface, especially after Edit Profile became its own page. Old instructions can sound just as authoritative as current ones.

### 13. Quality assurance

I asked for one last check of the live app. Then I added four words that deserved to be in the original request.

> also test mobile stuff

That check turned up a navigation issue. We already had automated tests running through GitHub Actions, and I’d spent time getting our Playwright tests to pass. A green badge felt great. It told me very little about whether someone holding a phone could get to the page those tests were checking.

### 14. Other uses in ICS 314

After we merged our work, I asked, “can you clean whatever was merged into main?” Then I asked, “was i supposed to keep the branches?” In that order. I like a clean repository. AI made housekeeping quick enough that I found myself asking about the consequences afterward. I’d reverse those two questions next time.

## III. Impact on Learning and Understanding

My first degree is in psychology, so I should probably have recognized how good familiarity can feel. Read a clear explanation of a database migration and suddenly the whole thing seems obvious. Close the chat, open Vercel, and try to explain why it’s safe to press a button. That’s a very different experience.

The database example stuck because I had teammates who would be affected if I got it wrong. I can still explain why I wanted separate preview credentials. I’d have to look up the exact ESLint command again. I’m fine with that distinction as long as I know what the command changes before I run it.

## IV. Practical Applications

Outside ICS 314, I used ChatGPT to prepare for a physics exam. I worked through 20 practice questions in 39 minutes, flagged the ones I’d guessed on, and asked to see the questions I missed beside the corrections. Then I asked for more thin-lens problems because those were still confusing me.

I wish I’d borrowed that routine for programming sooner. My physics answers gave me a record of what I could do independently. On the React quiz, the finished page gave me very little information about where I’d have gotten stuck. For a software team, I’d use the same approach during code review. Predict what a change will break, ask AI for additional cases, then run the tests and see what everybody missed.

## V. Challenges and Opportunities

One of my biggest challenges was deciding when to stop asking ChatGPT if everything looked good. Toward the end of the project, I asked, “everything else was good?” There’s almost no limit to how reassuring an answer to that question can sound. There’s a very real limit to how many things got tested.

I’d love to see an ICS 314 exercise where everyone gets the same AI-generated pull request and has to find one way to break it. Give half the class phones. I have a suspicion about which half finishes first.

## VI. Comparative Analysis

Timed coding exercises made me practice recalling syntax under pressure. ChatGPT kept me engaged when a configuration error threatened to eat the whole practice session. I retained more when I could try a fix, see what changed, and explain why it worked. Getting a complete solution up front cut that process short.

My professor gave me the feedback that changed our project the most. I could have spent all afternoon asking ChatGPT for more features, and I’m pretty sure it would have happily obliged. Having to defend the idea in front of another person made me reconsider what we were building. Once I had a better question, AI was a great way to explore possible answers before our next meeting.

## VII. Future Considerations

As AI tools get better at working across an entire repository, I’d like to see students spend a few minutes demonstrating one AI-assisted change. Pick a line, predict what will happen if you remove it, and run the app. Let the student use AI again afterward to investigate anything surprising. I’d learn a lot from watching somebody else get a prediction wrong and figure out why.

## VIII. Conclusion

When we finished Bowz Bops, I told ChatGPT, “yay i just made my first app!! lol” A few messages later, I was joking about interviewing at Spotify.

I’m still proud of that app. I’m also amused that the feature I’d show somebody first is a little button labeled *My major*. Our professor got us talking about why students would use Bowz Bops in the first place. I used AI to brainstorm ideas, but my favorite part was seeing what we came up with together.

If I could give next semester’s students one piece of advice, I’d tell them to save the question they asked right before the code changed. By the end of the semester, the difference between “everything else was good?” and “also test mobile stuff” might tell them quite a bit about what they learned.
