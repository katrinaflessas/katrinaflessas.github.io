---
layout: essay
type: essay
title: "Same Card, Different Playlist"
date: 2026-11-29
labels:
  - Design Patterns
  - React
  - Prisma
---

The first version of Bowz Bops had excellent taste in music. It also had exactly one taste in music. Mine.

My team built Bowz Bops to give students at the University of Hawaiʻi at Mānoa a place to share playlists and see what other people on campus are listening to. In our first mockup, anyone who opened My Playlists saw the same sample collection. Once the page started loading playlists for each signed-in account, it had to handle two collections side by side: playlists you made and playlists you saved from other people. That raised a small design question with surprisingly long legs. How much of the interface could those two collections share? [Bowz Bops project](https://bowz-bops.github.io/) · [My Playlists changes](https://github.com/bowz-bops/bowz-bops/pull/51)

## Same card, different buttons

An owned playlist and a saved playlist both need a cover, a title, and a way to open them. But the actions are different. I should be able to edit a playlist I made. If I saved somebody else's playlist, the useful action is removing it from my saved list. I could build two separate cards, but then a change as small as moving the song count would give me two places to remember to fix it.

<figure class="my-4">
  <a href="https://raw.githubusercontent.com/bowz-bops/bowz-bops.github.io/main/images/screenshots/m1/my-playlists.jpg">
    <img class="img-fluid rounded border" src="https://raw.githubusercontent.com/bowz-bops/bowz-bops.github.io/main/images/screenshots/m1/my-playlists.jpg" alt="Bowz Bops My Playlists mockup. The top row shows playlists with Edit buttons. The Saved Playlists row below shows cards with Saved buttons." width="1348" height="1936" loading="lazy">
  </a>
  <figcaption class="small text-muted">In the early Bowz Bops mockup, both rows use the same card layout. Playlists you create show an <strong>Edit</strong> button, and playlists you save show a <strong>Saved</strong> button. <a href="https://bowz-bops.github.io/#my-profile-and-playlists">Bowz Bops project documentation</a></figcaption>
</figure>

A **design pattern** is a reusable way of organizing code to solve a problem that keeps coming up. Here, we used **component composition**, a common approach in React, the library we use to build the interface. Both lists use the same `PlaylistCard` component, and each card uses a smaller `AlbumArt` component for the cover. The page supplies the playlist and the actions through inputs called *props*. In this shortened example, `onUnsave` is a *callback*, a function the card runs when someone clicks the button to remove a saved playlist. [My Playlists implementation](https://github.com/bowz-bops/bowz-bops/pull/51/files)

```tsx
<PlaylistCard
  playlist={playlist}
  saved
  onView={() => setView(playlist)}
  onShare={() => openShare(playlist)}
  onUnsave={() => updateSaved(playlist, false)}
/>
```

The card uses the `saved` prop to decide which action to display. When someone clicks the saved button, the callback hands control back to the page, which handles the update. An owned card gets an `onEdit` callback that navigates to the edit page for that playlist. That division matters because the same cover and title layout can survive changes to how editing or saving works. If we ever end up passing a dozen flags to support wildly different cards, though, I’d take that as a sign the layouts have started to outgrow the shared component.

## The database has its own adapter

The same question about responsibilities came up on the server. PostgreSQL stores the playlists, and our server code uses Prisma Client, a library that lets it ask for records through JavaScript and TypeScript. Prisma Client needs a way to talk to the PostgreSQL driver, the software that actually communicates with the database.

That’s where the **Adapter** pattern comes in. Think of a USB-C adapter that lets you plug an older USB device into a newer laptop. In Bowz Bops, `PrismaPg` gives Prisma Client a way to use the PostgreSQL driver through the interface Prisma expects. Our app gets the adapter from Prisma’s library and connects it to the client in one setup file. [Bowz Bops database setup](https://github.com/bowz-bops/bowz-bops/blob/main/src/lib/prisma.ts) · [Prisma’s PostgreSQL documentation](https://www.prisma.io/docs/orm/v7/core-concepts/supported-databases/postgresql#using-driver-adapters)

<figure class="my-4">
  <svg viewBox="0 0 640 148" width="640" style="max-width:100%;height:auto" role="img" aria-labelledby="adapter-title adapter-desc" xmlns="http://www.w3.org/2000/svg">
    <title id="adapter-title">How Bowz Bops reaches PostgreSQL</title>
    <desc id="adapter-desc">Server code calls Prisma Client, which uses PrismaPg to work with the pg driver for PostgreSQL.</desc>
    <rect width="640" height="148" rx="16" fill="#edf5fa"/>
    <rect x="15" y="44" width="129" height="60" rx="10" fill="#fff" stroke="#527488"/>
    <rect x="172" y="44" width="129" height="60" rx="10" fill="#fff" stroke="#527488"/>
    <rect x="329" y="44" width="129" height="60" rx="10" fill="#1a5367"/>
    <rect x="486" y="44" width="139" height="60" rx="10" fill="#fff" stroke="#527488"/>
    <g font-family="system-ui, sans-serif" font-size="15" font-weight="600" text-anchor="middle" fill="#173847">
      <text x="79.5" y="79">Server code</text>
      <text x="236.5" y="79">Prisma Client</text>
      <text x="393.5" y="79" fill="#fff">PrismaPg</text>
      <text x="555.5" y="79">PostgreSQL driver</text>
    </g>
    <path d="M149 74h16m-5-5 5 5-5 5m146-5h16m-5-5 5 5-5 5m146-5h16m-5-5 5 5-5 5" fill="none" stroke="#345768" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
  </svg>
  <figcaption class="small text-muted">The database adapter sits between Prisma Client and the PostgreSQL driver.</figcaption>
</figure>

When the server loads My Playlists, it has two questions to answer. Which playlists did this person create, and which ones did they save? The server code can focus on those questions because the details of working with the driver are handled in the database setup. It’s the same kind of decision I made with the playlist card. Give each part enough information to do its job, and keep the details it doesn’t need somewhere else. [My Playlists server implementation](https://github.com/bowz-bops/bowz-bops/pull/51/files)

## Where I’d draw the line next time

If I added another playlist view tomorrow, I’d start by asking what it actually shares with My Playlists. If it needs the same card with a different click action, I already know where that behavior belongs. If it needs a completely different layout, I can still reuse the cover art without forcing the entire card to fit. That’s what makes design patterns easier for me to remember. I can look at a change I actually need to make and ask which part of the code should have to care about it.

*AI use disclosure: I used ChatGPT to draft, structure, and revise this essay for a public audience, review project code for examples, and create the database adapter diagram.*
