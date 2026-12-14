# Clean up a cloud drive from an inventory first

## Inventory before touching anything

- Apply this correction to the base skill whenever a request means cleaning, sorting, renaming or removing files or folders in a cloud drive, across one account or several.

- List the folders and files in scope first, with counts per folder, and keep that inventory as the record the cleanup is checked against.

- Sort the inventory into three groups before acting, namely protected items that are never trashed, items to rename or move, and items proposed for the trash, with the reason each trash item is proven useless.

- Show the user that grouping before any removal when the scope is large or the trash group is not empty, and start with renames and moves while waiting.

## Protect what must not be lost

- Treat family photos and videos, identity documents and anything the user calls personal as protected, so they are filed only where the user asked and never trashed, edited or renamed on your own initiative.

- Move a document that may hold a passphrase, key or credential by its file reference alone, without opening, reading, copying or quoting its contents, and report only the folder it now sits in.

- Group photos by the labels, albums, dates and places already attached to them, and never sort people by face recognition.

- Keep each account separate in the inventory and the report, so a cleanup proven on one drive is never claimed for another.

## Remove only what is proven useless

- Send a file to the recoverable trash only, never to permanent deletion, and leave the trash itself untouched so anything can be restored.

- Remove a folder as empty only after listing it and confirming it holds nothing, including hidden or shared items the listing can show.

- Stop and ask when an item could be the only copy, a shared original or a file whose purpose you cannot establish from its name and metadata.

- Restore at once, before any other cleanup step, when the user questions a removal, and confirm the restored item is back in its original folder.

## Prove the result from the inventory

- Recount the folders in scope after the work and compare with the starting inventory, so the report rests on counts rather than reassurance.

- Report renamed, moved and trashed items as three separate lists with their counts, and name the protected folders you verified intact.

- Say plainly what was not checked or not finished, account by account, instead of claiming nothing was deleted when no inventory check ran.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for listing, moving, renaming and trashing files and folders in Drive.

- [Dropbox](/opt/hatch/connectors/dropbox/CONNECTOR.md) for the same inventory and cleanup work in Dropbox.

- [Box](/opt/hatch/connectors/box/CONNECTOR.md) for the same inventory and cleanup work in Box.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Rename and file one folder as a sample and show the before and after counts when the user is unsure how far the cleanup should go.

- Keep a dated cleanup log beside the inventory so a later question about a missing file can be answered from the record and reversed from the trash.
