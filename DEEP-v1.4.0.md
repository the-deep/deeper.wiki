repo | branch
---------------|--------------------------------------------------------------------------
server        | https://github.com/the-deep/server/releases/tag/release-v1.4.0
client          | https://github.com/the-deep/client/releases/tag/release-v1.4.0
react store | https://github.com/the-deep/react-store/releases/tag/release-v1.4.0

## Entry Groups
- Add ability to tag entries with customizable **entry labels** and create **entry groups** that allows users to define relationships among entries of a particular lead
### Entry labels
- Admins of the project can add **entry labels** to the project from the project panel

[[images/release-v1.3.38/entry-label.jpeg]]
### Entry groups
- Users can assign entries to entry groups from **groups** tab in edit entries page

[[images/release-v1.3.38/entry-group.jpeg]]
- Users can assign entries to entry groups from the quick add popup from the edit entries and overview pages

[[images/release-v1.3.38/entry-group-quick-add.jpeg]]
### Entries page
- Users can filter entries from entry labels and entry groups
- Tagged labels and groups can be viewed for each entry

[[images/release-v1.3.38/entries-entry-label.jpeg]]
### Export
- New worksheet **entry groups** is added in Excel export
- Entry groups and labels of particular entries are added in word/pdf export

## Entry highlighting
- Improved behavior of text highlighting in entries page
- Persist highlighting on the left pane (simplified view) even when user edits the excerpt
- Add ability to revert the edited excerpt to dropped text
- Add ability to show/hide entry highlight on the left pane

[[images/release-v1.3.38/entries-highlighting-buttons.jpeg]]

## Free text widget
- Add a new widget **Free text**
- Free text widget can be added in both the overview and listing pages
- Free text widget can be used in conditional widget
- Free text widget can be added as a condition in conditional widget
- In Word/PDF exports, users can select which text widgets of the framework are shown and also specify its order in the export page

[[images/release-v1.3.38/export-free-text.jpeg]]
- In Excel export, free text widgets' data are added as a new columns
- Users can filter entries by searching from free text widgets
