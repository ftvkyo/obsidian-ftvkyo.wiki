For my replacement of the Unique Notes core plugin and for the [Explore view](<./Explore-view>) I have a custom logic to open and create notes.

Unlike some other implementations (that vary), it:
1. Correctly creates a new tab instead of creating a split (unlike the Calendar plugin at the moment)
2. Supports "replace current tab" and "use new tab" modes (but always replaces when the current tab is empty)
3. Supports selecting whether the note should be in the View mode or Edit mode
4. When creating a note, does not focus your cursor on the filename (unlike the Unique Notes current plugin)
5. Supports some flavour of templates

Additionally, for consistency there is a shared piece of code (React Hook) that makes buttons that should open or create notes support Ctrl-clicks and Middle clicks, so that it is encouraged to open in a new tab.
