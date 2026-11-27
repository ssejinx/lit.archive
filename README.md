## Lit. Archive — Great Books Project

> *"Find the books we love and endeared during our semester in great books, and the books we read (and attempted to) during the semester's course. From classic works like Dante's 'The Divine Comedy' to contemporary ones like Ann Liang's 'If You Could See the Sun'."*

**Live Website:** <https://lit-archive.vercel.app>

<img width="937" height="454" alt="Screenshot 2026-11-27 180743" src="https://github.com/user-attachments/assets/c247f621-758d-4998-b9d7-7d0bfea15e5c" />
<img width="915" height="428" alt="Screenshot 2026-11-27 184813" src="https://github.com/user-attachments/assets/366389a9-9fe6-48cd-ba68-2204357c3a01" />



## About the Project

**Lit. Archive** is an interactive web database built for our **Great Books** course. It curates 15 classic and contemporary literary works spanning novels, epic poetry, lyric collections, and speculative fiction—paired with reading notes, thematic tags, historical context, and a customizable digital library card.

### Chosen Option

* **Option 1:** Create a simple interactive website/database for the literary works you want to feature from our subject or from your readings outside our discussions.

## Features

* **Interactive Bookshelf Grid:** Displays 15 literary works with live book covers sourced via the [Open Library Covers API](https://openlibrary.org/dev/docs/api/covers).

* **Search, Filter & Sort:**

  * Real-time search by title, author, year, genre, region, or theme.

  * Theme filtering via dropdown or clickable pastel badges inside each book's reading sheet.

  * Multi-criteria sorting (Shelf order, Title A–Z, Author A–Z, Oldest first, Newest first).

* **Notebook-Style Reading Room:** Clicking any book opens a ruled-paper modal featuring a **Synopsis**, **Technology / Medium** analysis, **Favorite Quote**, **Fun Facts**, and external reading links.

* **Persistent Favorites ("My Shelf"):** Bookmark favorite titles using `localStorage` and toggle **Display My Shelf** to view saved works.

* **Custom Library Card Generator:** Automatically populates your top 3 favorited books onto a vintage borrower's card, complete with an editable signature, custom profile photo upload, and one-click PNG export powered by `html2canvas`.

## Built With

* **HTML5 & CSS3** (Custom properties, CSS Grid/Flexbox, ruled-notebook styling)

* **Vanilla JavaScript (ES6+)** (`localStorage`, dynamic DOM rendering, `FileReader`)

* [**Open Library API**](https://openlibrary.org/) (Book cover art)

* [**html2canvas**](https://html2canvas.hertzen.com/) (Library card PNG export)

* [**Google Fonts**](https://fonts.google.com/) (`Space Mono` & `La Belle Aurore`)

* [**Vercel**](https://vercel.com/) (Static hosting & continuous deployment)

## Authors

**BSIT 4B**

* **Armero, Kirsten Jade C.**

* **Dayto, Jesslyn E.**

*Course Project for Great Books · Est. 2026*
