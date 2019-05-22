repo | branch
---------------|--------------------------------------------------------------------------
server        | https://github.com/the-deep/server/releases/tag/release-v1.3.3
client          | https://github.com/the-deep/client/releases/tag/release-v1.3.3
react store | https://github.com/the-deep/react-store/tree/release-v1.3.3

### General
- Fixed an issue where the geo selection widget could cause the page to hang when a geo region has a large number of administrative areas by adding a searchable dropdown input
- Moved the +/- tagging buttons to the left side of the tagging page
- Added Organization API for ARY
- Added an option to include sub admin levels searching in the geo filter in the Entires and Export pages

### Export
- Excel exports now provide parent admin names when available
- Improved consistency of including admin codes in Excel exports
- Fixed issue with showing sub-column and sub-row data from Matrix-2D in export

### Tabular
- Added SVG for Tabular geo regions
- Tooltip has been set to center in tabular health bars
- Removed monospace for numeric and formatted dates
- Removed ignore button in Tabular import
- Tabular extract button now appears as import tabular data

