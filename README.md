<h1 align="center">Imhex Portable 1 37 - Binary Hex Editor for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3fb950?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Imhex Portable 1 37 - hex editor, pattern matching, data inspector, Windows portable binary file tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Imhex Portable 1 37 on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://hieukapoor676.github.io/imhex-portable-1-37/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A firmware engineer who spends most weeks reverse engineering small embedded image files and packet captures. Has used Imhex Portable 1 37 for around two years, mostly on machines that cannot install software, so the portable build sits on a USB stick.

## Opening question

> Q: What does a normal day with Imhex Portable 1 37 actually look like for you?

Most mornings I open a `.bin` or a vendor blob straight from the drive and read it as a hex view before anything else. The Pattern view does the heavy lifting, I load a small `.hexpat` and the raw bytes become named fields. That saves me from counting offsets in my head.

## On the workflow

> Q: How do you start a job in Imhex Portable 1 37?
​
I copy the file next to the portable folder, open it, then run File > Import as Pattern or load my saved pattern file. If the file has an unknown header I stay in the raw hex view first and only apply a pattern once I can see a plausible struct length. Guessing early wastes time.

> Q: What happens in the middle of a session when things get messy?

The Data Inspector is where I live. Hovering over an offset and checking the interpreted value as float, big endian integer or string usually explains why a field looks wrong. I also keep the Bookmarks panel open and drop markers at header starts so I can jump back after scrolling through long sections.

> Q: How do you wrap up and hand work to someone else?
​
I do not export much binary, I hand over the pattern. Saving a working `.hexpat` and a short text note of offsets means the next engineer can open the same file in Imhex Portable 1 37 and see the annotated structure instead of raw bytes. If I need a slice, File > Export Selection is enough.

## Hot takes

| Topic | Hot take |
|---|---|
| Pattern files | worth learning early |
| Data Inspector | best kept at defaults |
| Byte grouping | eight bytes per row, always |
| Search | hex search beats string search |
| Bookmarks | underrated until you need them |

## Closing question

> Q: What would you tell someone starting with Imhex Portable 1 37 today?

Learn the pattern language before anything else. Even a twenty line `.hexpat` for the file type you touch every week turns the editor from a wall of bytes into something readable. Keep the portable folder on a drive and your patterns in a subfolder next to it.

## Notes

Imhex is an open source hex editor developed by WerWolv and its contributors. Imhex Portable 1 37 is an independent Windows portable build and is not affiliated with or endorsed by the upstream project. File formats and behavior may differ between upstream versions.

<!-- m:f59c4aa0ce -->

