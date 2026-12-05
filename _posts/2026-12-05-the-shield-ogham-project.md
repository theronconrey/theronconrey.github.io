---
layout: post
title: "The Shield Ogham Project: a medieval alphabet you can type"
date: 2026-12-05
---

I spent the last few nights building something a bit off the beaten path for me: **The Shield Ogham Project**, an open font for the Ogham alphabet, drawn in the shield style from the Book of Ballymote. I was sketching out a few tattoo ideas and somehow ended up here. This won't be the last font I work on so I'm also working on a foundry engine to help make this process a bit easier to manage. More on that later.

---

## What it is

Shield Ogham is a variant of the Ogham script that appears in the Book of Ballymote, a 14th century Irish manuscript. Instead of straight strokes, the letters are drawn as nested curves above a stemline, which translate well to browsers, artists, and readers not expecting a stemline. The font I ended up with, **Modern Compact Shield Ogham**, covers the native Ogham letters (U+1681 to U+1694) and the feather marks, with Latin keyboard aliases so you can just type `THERON MAQI THERON AVI THERON` and get Ogham out the other end. There's an optional ornament mode that fills the negative space with dots.

It's a modern design convention, not a claim of historical accuracy. The README is upfront about that, and it points back to the manuscript and the scholarship I leaned on.

---

## Where it lives

The code, specimens and release notes are on GitHub, and the first release is tagged at v0.460. It ships as static TTFs, a TrueType Collection and a variable font, all under the SIL Open Font License.

- [github.com/theronconrey/the-shield-ogham-project](https://github.com/theronconrey/the-shield-ogham-project)

---

## The part I liked

It's rare to get to build something that takes a thing from a 700 year old manuscript and makes it work on a keyboard today. Type a name, pick a font, and a shield-style alphabet that lived on a single folio of a medieval book shows up in a terminal or a document. That was a lot of fun, and I'm glad it's out of the manuscript and into something people can actually use.

<p style="text-align: center; margin-top: 1em;"><a href="https://github.com/theronconrey/the-shield-ogham-project">The Shield Ogham Project on GitHub</a></p>
