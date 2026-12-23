# Weavero for Obsidian

English · [简体中文](README.zh-CN.md)

Jump between passages in Zotero PDFs and reading notes in Obsidian. This independent fork builds on [Weavero v1.3.11](https://github.com/mjthoraval/Weavero/tree/v1.3.11) by mjthoraval and contributors.

## Install

1. Use Zotero desktop 9, 10 or 11.
2. In **Tools → Plugins**, disable the original Weavero or the earlier personal test build. Both use the same Weavero settings and reader integration.
3. Download [weavero-obsidian.xpi](https://github.com/zhibird/Weavero/releases/latest/download/weavero-obsidian.xpi) and drag it into the Plugins window, or choose **Install Plugin From File…**.
4. In **Settings → Weavero → Links & Relations**, choose **Inline**, enable **App links**, and enable **obsidian://** under **App Link Schemes**.

## Copy a Zotero link into Obsidian

Right-click a blank area in a PDF, selected text, or an annotation. The annotation card's three-dot menu also works. Select **Copy Zotero link for Obsidian**.

- **Default title.** Leave the field blank. Each link uses a selection or annotation excerpt, the page, and the paper's short title. A link to a blank area uses its page and position when available.
- **Custom title.** Enter the title that should appear in Obsidian. For a batch, the custom title applies to each selected annotation.

Paste the Markdown into your note. In Reading view, click the link to return to the PDF. Exact text and position links use Weavero's reader integration. Zotero opens standard page and annotation links directly.

## Open an Obsidian note from Zotero

In Obsidian, run **Copy Obsidian URI** for the note. Paste it into a Zotero annotation comment. When you leave the editor, it appears as the purple link **Open in Obsidian**. Click it to open the note. You can specify your own visible text with a Markdown link such as `[Reading notes](obsidian://open?vault=Demo&file=Reading%20Notes)`.

## Demos

Recorded on macOS using a sample library in Zotero 11 beta and Obsidian 1.15.1. The v1.1.1 package declares support for Zotero 9 and 10.

### Copy with the default title

Leave the title blank and paste the resulting Markdown into Obsidian. The link shows the excerpt, page number, and paper short title. The last frame shows the original highlight selected after opening that same link in the isolated Zotero instance.

![Zotero copies a highlight with a default title, Obsidian renders the pasted link, and the link opens the original highlight](docs/demos/copy-default-title.gif)

### Copy with a custom title

Enter a label and paste the link into the same reading note.

![Zotero accepts a custom title and Obsidian displays it beside the default title](docs/demos/copy-custom-title.gif)

### Open an Obsidian note from a Zotero annotation

Copy the note URI, paste it into the annotation comment, then open the purple link.

![The pasted Obsidian URI becomes a purple link in Zotero and opens Reading Notes](docs/demos/open-obsidian-note.gif)

## Source and license

This fork is distributed under [AGPL-3.0](LICENSE). See [upstream Weavero](https://github.com/mjthoraval/Weavero/tree/v1.3.11) for the original filters, bookmarks, reader tools, and APIs. Releases for this edition are on [zhibird/Weavero](https://github.com/zhibird/Weavero/releases).

<details>
<summary>Original Weavero reference</summary>

<h1>
  <img src="src/icons/icon-96.png" alt="" width="48" height="48" align="absmiddle">
  Weavero
</h1>

[![Zotero Plugins grade](https://zoteroplugins.org/badge/weavero.svg)](https://zoteroplugins.org/p/weavero)
[![Tested on](https://img.shields.io/badge/Tested-Zotero%2011%20%C2%B7%2010-blue?logo=zotero&logoColor=red)](https://www.zotero.org/support/dev/zotero_11_for_developers/)
[![CI](https://img.shields.io/github/actions/workflow/status/mjthoraval/Weavero/test.yml?branch=main&label=CI&logo=github)](https://github.com/mjthoraval/Weavero/actions/workflows/test.yml)

[![Latest release](https://img.shields.io/github/v/release/mjthoraval/Weavero?label=Release&color=blue)](https://github.com/mjthoraval/Weavero/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mjthoraval/Weavero/latest/total?color=brightgreen)](https://github.com/mjthoraval/Weavero/releases)
[![License](https://img.shields.io/github/license/mjthoraval/Weavero?label=License&color=lightgrey)](LICENSE)

Connect your whole Zotero library for easier navigation in your research: follow a paper to its references and to the works that cite it, open cited papers from the citations in your PDFs, link notes and annotations to any item or page, and find your way with filters, bookmarks, outlines, tab groups and windows. A plugin for Zotero 10 and 11; every feature can be turned off in Settings.

**Install:** download `weavero.xpi` from the [latest release](https://github.com/mjthoraval/Weavero/releases/latest), then in Zotero: *Tools → Plugins → ⚙ → Install Plugin From File…*.

Your PDFs are never modified; bookmarks stay on this computer (back up your Zotero data folder). Something wrong? [How to report it](https://mjthoraval.github.io/Weavero/reporting), with or without AI. An idea? Share it in [Ideas](https://github.com/mjthoraval/Weavero/discussions/categories/ideas).

Why Weavero works the way it does: [Weavero's philosophy](https://mjthoraval.github.io/Weavero/philosophy).

## References and citations

In a PDF, every entry of the paper's reference list gets a mark: a green dot for a reference you have with its PDF, a blue dot for one without, a gray ring for one you do not have; a click on a ring opens the reference with a link to find it online. Zotero's citation popup carries the same marks and opens the references you have in a new tab, beside the paper or in a new window. A **References** section lists everything the paper cites, with where each one is cited in the text; **Citing Papers** lists the papers in your libraries that cite it. [More](https://mjthoraval.github.io/Weavero/features/references)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/8-references-in-pdf-dark.png"><img src="docs/screenshots/readme/8-references-in-pdf.png" width="729" alt="A paper's reference list in Zotero's reader: a green or blue dot beside each reference in the library, a gray ring beside the others, and one ring's card with Open in Browser"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/1-citation-popup-dark.png"><img src="docs/screenshots/readme/1-citation-popup.png" width="722" alt="A PDF in Zotero's reader: the citation popup over an in-text citation, with the cited works marked and a card for one of them"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/2-references-cited-by-crop-dark.png"><img src="docs/screenshots/readme/2-references-cited-by-crop.png" width="271" alt="The item pane's References and Citing Papers sections for one paper"></picture>

## Links between notes, annotations and items

Links in annotation comments and notes are clickable. Right-click to copy a `zotero://` link to an item, a collection or a page of a PDF; links made this way work without Weavero. The **Item Links** and **Backlinks** sections show what an item links to and what links to it. [More](https://mjthoraval.github.io/Weavero/features/links)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/3a-reading-note-dark.png"><img align="top" src="docs/screenshots/readme/3a-reading-note.png" width="240" alt="A note with clickable links to an annotation and to a paper"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/3-links-backlinks-dark.png"><img align="top" src="docs/screenshots/readme/3-links-backlinks.png" width="274" alt="The linked paper's Backlinks section: the note and the annotation comment that link to it"></picture>

## Filters

A funnel next to the search box filters the items list by annotation color, item and file type, tag, author, collection, *Has DOI* and more: click to include, Alt+click to exclude. Another funnel in the reader filters a document's annotations. [More](https://mjthoraval.github.io/Weavero/features/filters)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/4-items-filter-dark.png"><img src="docs/screenshots/readme/4-items-filter.png" width="677" alt="The items list's filter popup, with active filters shown as chips above the list"></picture>

## Bookmarks and outlines

The **Bookmarks Toolbar** at the top of the collections pane jumps to My Library, your group libraries and feeds, and holds the bookmarks you pin to it. In the reader, a Bookmarks tab keeps places in the document, and the Outline tab can be edited and marks the section you are reading. More: [bookmarks](https://mjthoraval.github.io/Weavero/features/bookmarks), [outline](https://mjthoraval.github.io/Weavero/features/outline)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/5-bookmarks-toolbar-dark.png"><img align="top" src="docs/screenshots/readme/5-bookmarks-toolbar.png" width="344" alt="The Bookmarks Toolbar and its Bookmarks dropdown at the top of the collections pane"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/6-reader-outline-crop-dark.png"><img align="top" src="docs/screenshots/readme/6-reader-outline-crop.png" width="240" alt="The reader's Outline tab beside a PDF, the section being read marked"></picture>

## Tabs and windows

Pinned tabs, named and colored tab groups, **Split View** (two tabs side by side; **Lock Tab** keeps one on its side), tab sessions, and reader windows with tabs of their own. A PDF moves to another window without reloading. [More](https://mjthoraval.github.io/Weavero/features/tabs-and-windows)

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/readme/7-tabs-split-view-dark.png"><img src="docs/screenshots/readme/7-tabs-split-view.png" width="880" alt="Zotero's main window with pinned tabs, a tab group and two PDFs in a split view"></picture>

## And more

- **[Feeds](https://mjthoraval.github.io/Weavero/features/feeds)**: a Relevance column and sort, with why each item is relevant, and an In Library column.
- **[Researchers](https://mjthoraval.github.io/Weavero/features/researchers)**: records of the researchers you follow, from ORCID, OpenAlex and other sources, with their academic family tree; **Citing My Work** lists the papers in your libraries that cite yours.
- **[Notes](https://mjthoraval.github.io/Weavero/features/notes)**: an outline beside a note, fold arrows on headings and lists, links to a heading.
- **[Default attachment](https://mjthoraval.github.io/Weavero/features/default-attachment)**: choose what a double-click on an item opens; stored as a tag, so it syncs.
- **Languages**: English, French, German, Spanish, Italian and Simplified Chinese.

Every feature in detail: [Weavero documentation](https://mjthoraval.github.io/Weavero/features/). What changed in each version: [release notes](https://github.com/mjthoraval/Weavero/releases).

## Support Weavero

Weavero is free and open source. If it saves you time, you can support it: [Sponsor on GitHub](https://github.com/sponsors/mjthoraval) (one-time or monthly) or [Buy me a coffee on Ko-fi](https://ko-fi.com/mjthoraval) (a one-off tip, no account needed). Contributions go mostly toward the AI coding assistants used to build and maintain Weavero, plus testing and keeping pace with new Zotero releases. Thank you.

## Contribute

Contributions go through [Issues](https://github.com/mjthoraval/Weavero/issues) and [Discussions](https://github.com/mjthoraval/Weavero/discussions) for now:

- **Bugs**: [open an issue](https://github.com/mjthoraval/Weavero/issues/new/choose) and pick the form that fits. [How to report a problem](https://mjthoraval.github.io/Weavero/reporting) has a short path without AI, a prompt for AI chats, and a path for Claude Code and Codex users. Beta testers: *Settings → Weavero → Updates → Report a Beta Problem on GitHub* fills in your versions.
- **Ideas**: look through [Ideas](https://github.com/mjthoraval/Weavero/discussions/categories/ideas) first. If yours is there, vote for it. If not, [post it](https://github.com/mjthoraval/Weavero/discussions/new?category=ideas), one idea per discussion.
- **Questions**: ask in [Q&A](https://github.com/mjthoraval/Weavero/discussions/categories/q-a).
- **Code**: start with an issue for a fix, or with an idea for something new, and offer your branch or failing test there. Please open a pull request only once we have agreed on it.
- **Translations** are machine-assisted: corrections by native speakers are welcome, in an issue.

## License

[GNU Affero General Public License v3.0](LICENSE), the same license as Zotero. Third-party code and icons: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). The screenshots show open-access papers from PLOS under CC BY: [credits](docs/screenshots/readme/CREDITS.md).

</details>
