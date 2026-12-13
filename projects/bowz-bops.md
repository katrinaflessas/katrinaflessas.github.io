---
layout: project
type: project
image: projects/bowz-bops.webp
title: "Bowz Bops"
date: 2026-12-13
published: true
labels:
  - Next.js
  - TypeScript
  - PostgreSQL
  - Playwright
summary: "My team built a music-sharing app where UH Mānoa students can find classmates who share their taste in music. I worked on profiles, Spotify integration, and release testing."
---

[Try Bowz Bops](https://bowz-bops.vercel.app/) · [View the source code](https://github.com/bowz-bops/bowz-bops) · [Read the project guide](https://bowz-bops.github.io/)

What three songs would you put on your profile if you knew your classmates were going to see them? I’d probably spend more time picking those songs than writing my bio.

Bowz Bops is a music-sharing app I built with Kenneth Hironaka, Timothy Lovejoy, and Mona Mutzenberg for Software Engineering I at the University of Hawaiʻi at Mānoa. Students can share playlists, feature their picks in **My Life in 3 Songs**, and search for classmates by major, artist, or song.

<img src="{{ site.baseurl }}/projects/bowz-bops.webp" class="img-fluid rounded border" width="1280" height="900" style="height:auto" alt="Bowz Bops Discover People page with a major filter and a search field for artists and songs">

*Discover People with demo profiles. The My major filter helps students find a familiar name or a conversation starter before class.*

## My contributions

- **Profiles.** I worked on the full-page profile editor, image uploads and cropping, and social links. A profile photo and a wide cover banner need different crops, so I wanted students to control which part of an image showed up.
- **Spotify integration.** I helped add embedded song previews and automatic title and artist lookup. If someone already pasted a Spotify link, asking them to type the song name again felt a little ridiculous.
- **Testing and releases.** I set up an isolated Neon database branch for a Vercel preview so we could test changes with sample profiles. I also worked on Playwright tests, reviewed pull requests, and helped coordinate releases through GitHub.

## What I took away

One of our last checks turned up a navigation problem on phones. We had automated tests for individual pages, but a student still had to get to those pages from the menu. That changed how I think about testing. Now I want to start where the user starts, even if it adds a few clicks.

I wrote more about our process in [How Hard Can It Be to Add a Picture?]({{ site.baseurl }}/essays/how-hard-can-it-be-to-add-a-picture.html) and reflected on my use of AI during development in [Who Needs Another Playlist?]({{ site.baseurl }}/essays/who-needs-another-playlist.html).
