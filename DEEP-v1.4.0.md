repo | branch
---------------|--------------------------------------------------------------------------
server        | https://github.com/the-deep/server/releases/tag/release-v1.4.0
client          | https://github.com/the-deep/client/releases/tag/release-v1.4.0
react store | https://github.com/the-deep/react-store/releases/tag/release-v1.4.0

## Entry Groups
- Add possibility to tag entries to customizable **entry labels** and create **entry groups** that allows users to define relationship among entries of a particular lead
### Entry labels
- Admins of the project can add **entry labels** to the project from project panel

[[images/release-v1.3.38/entry-label.jpeg]]
### Entry groups
- Users can tag entries to entry groups from **groups** tab in edit entries page

[[images/release-v1.3.38/entry-group.jpeg]]
- Users can tag entries to entry groups from quick add popup from edit entries and overview page

[[images/release-v1.3.38/entry-group-quick-add.jpeg]]
### Entries page
- Users can filter entries from entry labels and entry groups
- Tagged labels and groups can be view in each entry

[[images/release-v1.3.38/entries-entry-label.jpeg]]
### Export
- New worksheet **entry groups** is added in excel export
- Entry groups and labels of particular entry is added in word/pdf export

## Entry highlighting
- Improve behavior of text highlighting in entries page
- Persist highlight on the left pane (simplified view) even when user edits the excerpt
- Add ability to revert the edited excerpt to dropped text
- Add ability to show/hide entry highlight on the left pane

[[images/release-v1.3.38/entries-highlighting-buttons.jpeg]]

## Free text widget
- Add a new widget **Free text**
- Free text widget can be added in both overview and listing page
- Free text widget can be used in conditional widget
- Free text widget can be added as a condition in conditional widget
- In word/pdf export, users can select which text widgets of the framework is shown and also specify its order from export page

[[images/release-v1.3.38/export-free-text.jpeg]]
- In excel export, free text widgets' data are added as a new column
- Users can filter entries by search from free text widgets
