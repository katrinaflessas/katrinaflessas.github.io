---
layout: essay
type: essay
title: "How Hard Can It Be to Add a Picture?"
date: 2026-12-13
labels:
  - Software Engineering
  - Project Management
  - Digital Forensics
---

I have a bad habit of using the word “just” when I’m talking about a feature I want.

Can we just let people add a picture to their playlist?

Sure. Where are we going to put it?

My first instinct is to point to the little gray square on the left.

<img class="img-fluid rounded" style="max-width:100%;height:auto" src="https://bowz-bops.github.io/images/screenshots/m3/create-playlist.webp" alt="The Bowz Bops playlist editor with a gray cover placeholder and an Add cover button on the left">

*The Create Playlist page from [Bowz Bops](https://bowz-bops.github.io/), the music-sharing app my team built for students at UH Mānoa. That’s the square.*

By the end of ICS 314, I had a few more questions. Where does the picture go after I close the browser? Will it show up on my profile? What happens to the playlists people made before we gave them the option to add a cover? And, since I was also managing the project, who’s doing all of this and can we get it done before our presentation?

I went into Software Engineering I expecting to spend a lot of time figuring out how to write code. I did. I was a little surprised by how much time I spent figuring out what everybody, myself included, meant by “done.”

## I thought we already did that

**Agile project management** means breaking a project into small pieces, getting a working version in front of people early, and using what you learn to decide what to work on next. In class, we practiced **issue-driven project management**. An issue is a written record of a specific task or problem. We used GitHub to give each issue an owner, group related work into milestones, and connect the task to the code we changed.

I liked being able to look at our project board and see who was working on what. I liked it considerably less when I had to figure out how to ask where everybody’s work was without sounding like I was asking where everybody’s work was.

The playlist cover gave me a much better question to ask. While reviewing a teammate’s proposed changes, I wanted to know whether the cover would also show up in the list of playlists on the creator’s profile. Think about how you’d use the app. You might spend five minutes choosing a picture, see it once on the creation page, and then spend the rest of the semester looking for it on your profile.

If I wrote that issue again, I’d put this right at the top.

> Create a playlist with a cover, save it, leave the page, and open the creator’s profile. Can you pick out that playlist by its cover?

That’s an **acceptance criterion**, a condition you can check to decide whether the work meets the requirement. Anyone on the team could try it. I wish I’d spent more time writing questions like that before we started coding. It’s a little late to find out two people pictured two different things when one of them is already asking you to approve the work.

## How many databases do I have to worry about?

I also asked for a database migration for the playlist cover. A **migration** is a recorded change to the structure of a database. In our case, we needed a place in each playlist record for the cover image. Adding that field to the file describing our database was one step. The database our app actually connected to needed the change, too.

Keeping track of which versions of the code, database structure, and settings belong together is part of **configuration management**. The goal is to be able to recreate a working setup and explain what changed when it stops working.

This is where I developed a very personal interest in the word “preview.”

For Bowz Bops, I set up a separate copy of our database in Neon, the service that hosted it. I configured Vercel, which ran our app, to use that copy for the preview I wanted to test. Then I added sample profiles and checked that I could sign in and out.

Up until that point, I’d been thinking about keeping my changes separate from my teammates’ code. It took working with a live app to appreciate that two completely different versions of a website can happily make changes to the exact same database. I’m very glad I got curious about that *before* I started experimenting.

## Somewhere between a playlist and a police report

I want to work in digital forensics, which involves examining digital evidence to help establish what happened. I’ve jokingly described my dream job as being a cyber private investigator. I doubt anybody’s going to hire me to investigate a missing playlist cover, but I can absolutely see myself chasing down a missing hour.

Say I’m helping build a desktop program that puts events from different devices in chronological order. Someone reports that a photo appears to have been taken an hour after it was sent.

My psychology degree makes me curious about the person’s explanation. My computer science degree, currently in progress, makes me curious about who wrote the code that converted the time.

I’d open an issue with a made-up example that reproduces the problem. Suppose one device records an event at 10:00 a.m. in Honolulu and another records it at 8:00 p.m. UTC, the international time standard. Those are the same instant. My acceptance criterion would be that the program places both events together on the timeline and still lets the examiner see each original timestamp. I’d ask an examiner to try it before we decided how to handle records that don’t specify a time zone at all.

Then I’d want to know which version of the program produced the original report, what time zone the computer was set to, and which settings the examiner used when importing the records. I’d keep those details with the test results so another person could repeat the comparison. Otherwise, I could fix the issue on my laptop in Hawaiʻi and have absolutely no idea why it still happens on somebody else’s computer in Washington.

That’s the part of this class I expect to carry into my career. A project board can tell me somebody closed an issue. A version history can tell me somebody changed the code. I still want to be able to sit down with another person and show them exactly what happened.

And yes, I still think we should just let people add a picture.

---

**AI use statement**

I used ChatGPT to draft this essay based on my experiences managing and developing Bowz Bops. It also helped me connect what I learned in ICS 314 to my interest in digital forensics through the hypothetical timestamp example.
