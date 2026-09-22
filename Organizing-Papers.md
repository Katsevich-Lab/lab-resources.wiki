# Organizing papers with Zotero

We use [Zotero](https://www.zotero.org/) to collect, read, organize, and cite papers. Install the [desktop app and browser connector](https://www.zotero.org/download/), create a Zotero account, and enable syncing in Zotero's settings. Save a paper from its journal, preprint, or database page with the connector when possible; check the title, authors, year, DOI, and attached PDF after importing. You can also add a PDF or import a bibliography file.

## Collections, tags, and PDFs

Use collections for projects and tags for topics or reading status. An item can belong to multiple collections in the *same library* without creating multiple independent copies. Attach PDFs to their Zotero items so that the citation and the document stay together. You do not need to maintain the old Mendeley `papers/` file-organizer layout.

## Shared project references

For spaCRT, use the private [spaCRT group library](https://www.zotero.org/groups/6637615/spacrt/collections/ZHK9WGDL) and its `spacrt` collection. Ask Gene for an invitation if you need access. For another project, ask which Zotero library or collection the team uses; not every project has a group library.

Once you join a group, its library appears in Zotero and syncs across authorized members' devices. Check with Gene before editing or bulk-importing references, since group editing permissions and project conventions may differ.

## LaTeX bibliographies

Each person keeps generated bibliography files in `~/.references/`, for example `~/.references/spacrt.bib`. Use [Better BibTeX for Zotero](https://retorque.re/zotero-better-bibtex/) to export the project's Zotero collection or group library to that path with **Keep Updated** enabled. References are synced through Zotero; the generated `.bib` files are not kept under Git version control. Configure each manuscript build to find the appropriate file in `~/.references/`, and check citation keys before compiling.

See Zotero's guidance on [collections and tags](https://www.zotero.org/support/collections_and_tags), [group libraries](https://www.zotero.org/support/groups), and [syncing](https://www.zotero.org/support/preferences/sync).
