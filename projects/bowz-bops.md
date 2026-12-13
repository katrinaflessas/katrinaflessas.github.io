---
layout: project
type: project
image: projects/bowz-bops.webp?v=3
title: "Bowz Bops"
date: 2026-12-13
published: true
labels:
  - Next.js
  - TypeScript
  - PostgreSQL
  - Playwright
summary: "I helped build a music-sharing app for UH Mānoa students, from account creation and playlist privacy to Spotify integration, automated testing, and deployment previews."
---

[Try Bowz Bops](https://bowz-bops.vercel.app/) · [View the source code](https://github.com/bowz-bops/bowz-bops) · [Read the project guide](https://bowz-bops.github.io/)

What three songs would you put on your profile if you knew your classmates were going to see them? I’d probably spend more time picking those songs than writing my bio.

Bowz Bops is a music-sharing app I built with Kenneth Hironaka, Timothy Lovejoy, and Mona Mutzenberg for Software Engineering I at the University of Hawaiʻi at Mānoa. Students can share playlists, feature their picks in **My Life in 3 Songs**, and search for classmates by major, artist, or song.

<img src="{{ site.baseurl }}/projects/bowz-bops.webp?v=3" class="img-fluid rounded border" width="1348" height="2211" style="display:block;width:100%;max-width:760px;height:auto;margin:auto" alt="My @katindahat profile on Bowz Bops with my photo, three song stories, and Acoustic covers playlist">

*My Bowz Bops profile, @katindahat. I built the profile editor and helped students tell their stories through My Life in 3 Songs.*

## My contributions

I worked across all three project milestones, from our first mockups to the fixes we made after students tried the app. I authored [37 merged pull requests for the app](https://github.com/bowz-bops/bowz-bops/pulls?q=is%3Apr+is%3Amerged+author%3Akatrinaflessas) and [18 for the documentation site](https://github.com/bowz-bops/bowz-bops.github.io/pulls?q=is%3Apr+is%3Amerged+author%3Akatrinaflessas). Some of my favorite changes are the ones you’d only notice if they stopped working.

### Making My Playlists actually yours

In our first mockup, everybody who opened My Playlists got my taste in music. You’re welcome.

I designed the [My Playlists and Leaderboard mockups](https://github.com/bowz-bops/bowz-bops/pull/11), then [connected the playlist library to PostgreSQL through Prisma](https://github.com/bowz-bops/bowz-bops/pull/51). The app uses the signed-in account to load playlists you’ve created and saved. I added checks to keep other users from opening or saving private playlists, made profile edits survive a refresh, and added a way to shuffle songs without changing the original order.

I also built on a teammate’s [registration work](https://github.com/bowz-bops/bowz-bops/pull/61) so the app creates an account and its profile in one database operation. If someone picks a username that’s already taken, they can try again without leaving a half-created account behind.

### Giving profiles a personality

I worked on the full-page profile editor, photo and banner cropping, social links, and [mobile photo uploads](https://github.com/bowz-bops/bowz-bops/pull/107). I also added [My Life in 3 Songs](https://github.com/bowz-bops/bowz-bops/pull/94), where students can pick up to three tracks, put them in order, and explain why each one matters. I wanted to know the story behind someone’s song choice as much as I wanted to hear it.

### Connecting Spotify and Bowz Bops

I added [automatic title and artist lookup](https://github.com/bowz-bops/bowz-bops/pull/113) for Spotify tracks and [playlist sharing by link](https://github.com/bowz-bops/bowz-bops/pull/115). I also helped connect Discover Music and playlist details to creator profiles and embedded players. When someone already has a playlist on Spotify, asking them to type in every song again feels a little ridiculous.

### Testing and shipping as a team

- **Project coordination.** I helped organize our GitHub issues and milestone boards, reviewed teammates’ pull requests, and coordinated merges as our features came together.
- **Preview environments.** I set up a separate Neon database branch for a Vercel preview and added sample profiles so we could test changes without touching live user data.
- **Automated testing.** I wrote Playwright tests for accounts, profiles, playlist editing, and the leaderboard. I also added [Discover People to our GitHub Actions checks](https://github.com/bowz-bops/bowz-bops/pull/110) and fixed an unreliable [drag-and-drop test](https://github.com/bowz-bops/bowz-bops/pull/112) for song ordering.
- **Community feedback and documentation.** I published community feedback, [updated playlist previews and image error messages](https://github.com/bowz-bops/bowz-bops/pull/117), and maintained our [user guide, developer setup instructions, and release notes](https://github.com/bowz-bops/bowz-bops.github.io/pull/42).

## What I took away

One of our last checks turned up a navigation problem on phones. We had automated tests for individual pages, but a student still had to get to those pages from the menu. That changed how I think about testing. Now I want to start where the user starts, even if it adds a few clicks.
