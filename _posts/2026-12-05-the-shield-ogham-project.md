---
layout: post
title: "The Shield Ogham Project"
date: 2026-12-05
---

![THERON in Modern Compact Shield Ogham, bold](/assets/theron-bold-800-black.png){:class="img-responsive"}

I spent the last few nights building something a bit off the beaten path for me: **The Shield Ogham Project**, an open font for the Ogham alphabet, drawn in the shield style from the Book of Ballymote. I was sketching out a few tattoo ideas and somehow ended up here. This won't be the last font I work on so I'm also working on a foundry engine to help make this process a bit easier to manage. More on that later.

---

## What it is

Shield Ogham is a variant of the Ogham script that appears in the Book of Ballymote, a 14th century Irish manuscript. Instead of straight strokes, the letters are drawn as nested curves above a stemline, which translate well to browsers, artists, and readers not expecting a stemline. The font I ended up with, **Modern Compact Shield Ogham**, covers the native Ogham letters (U+1681 to U+1694) and the feather marks, with Latin keyboard aliases so you can just type `THERON MAQI THERON AVI THERON` and get Ogham out the other end. There's an optional ornament mode that fills the negative space with dots.

It's a modern design convention, not a claim of historical accuracy. The README is upfront about that, and it points back to the manuscript and the scholarship I leaned on.

It's wild being able to build something on Linux with Claude that takes something from a 700 year old manuscript and makes it useable with software and word processors today. Make sure to read up on this and please drop me a note if you happen to use it!

---

## Where it lives

The code, specimens and release notes are on GitHub, and the first release is tagged at v0.460. It ships as static TTFs, a TrueType Collection and a variable font, all under the SIL Open Font License.

- [github.com/theronconrey/the-shield-ogham-project](https://github.com/theronconrey/the-shield-ogham-project)

---

## References

- Deborah Hayden, [In Lebor Ogaim, 'The Book of Ogam'](https://ogham.glasgow.ac.uk/index.php/2022/06/29/in-lebor-ogaim-the-book-of-ogam/), OG(H)AM research project, University of Glasgow. Start here; Figure 2 reproduces the Shield Ogham example from folio 170r.
- [Irish Script on Screen: Book of Ballymote, RIA MS 23 P 12](https://www.isos.dias.ie/RIA/RIA_MS_23_P_12.html), the digitized manuscript.
- [TITUS, Goethe University Frankfurt: The Ogham Script and Its Usage](https://titus.uni-frankfurt.de/didact/idg/kelt/ogamabb.htm), alphabet charts.
- George Calder (ed. and trans.), [Auraicept na n-Éces: The Scholars' Primer](https://archive.org/details/auraicept00calduoft) (1917).
- Deborah Hayden, [The origins of manuscript ogam and medieval Irish grammatical tradition](https://ogham.glasgow.ac.uk/index.php/2022/01/05/the-origins-of-manuscript-ogam-and-medieval-irish-grammatical-tradition/).
- Chantal Kobel, [Ogam script and cryptography in the Irish legal manuscript tradition](https://ogham.glasgow.ac.uk/index.php/2023/08/22/ogam-script-and-cryptography-in-the-irish-legal-manuscript-tradition-guest-blog-by-dr-chantal-kobel/).
- [Unicode Ogham chart](https://www.unicode.org/charts/script/chart_Ogham.html).

<p style="text-align: center; margin-top: 1em;"><a href="https://github.com/theronconrey/the-shield-ogham-project">The Shield Ogham Project on GitHub</a></p>
