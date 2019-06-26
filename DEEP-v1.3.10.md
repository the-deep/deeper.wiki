repo | branch
---------------|--------------------------------------------------------------------------
server        | https://github.com/the-deep/server/tree/rc-v1.3.9
client          | https://github.com/the-deep/client/tree/rc-v1.3.8
react store | https://github.com/the-deep/react-store/tree/rc-v1.3.5

### General
- Improvements to UI/UX components including buttons, inputs, pop-ups and tables.
- Fixed an issue with overlapping widgets in the Entries list page.
- Added Grid View feature for Leads.
- Fixed Tabular view and Grid View switch logic for Leads.
- Fixed choppy loading of Leads in Grid View.
- Added support for theme switching. Visible in the palette in the Navigation Bar.
- Added markdown formatted documentation for visualization components.

### Assessments
- Added HNO and CNA tabs in Assessments. HNO tab is visible by selecting 'Humanitarian Needs Overview' from the family option in the Metadata tab. CNA tab is visible by selecting either Joint or Harmonized Coordination option in Metadata. HNO tab supersedes CNA when both options are selected.
- Questionnaires in the form of 'Yes/No' buttons are visible in HNO/CNA tab. Also, different scoring topics are visible at the top in HNA/CNO tab.
- Added HNO/CNA scoring mechanism to the Assessments export.

### Analysis Framework
- Added filters in Projects AF page.
- Fixed framework list styling.
- Fixed active framework selection switch bug.

### Tabular
- Removed 'Ignore' button.
- Removed initial wizard pane for Excel sheets.
- Added better messaging for Tabular sheet table.
- While editing Tabular headers, geo info now appears on the side instead of a pop-up modal.
- Fixed sheet column name change for header row change.
- Fixed issue of tabular sheets not being deleted or retrieved.
- Health bar in tagging page is now hidden by default and appears only when clicking the 'eye' button.
- Added new word cloud library.
- Fixed the label markers of histogram in expanded view of charts.
- Fixed SVG tooltip.
- Preview for Geo field in Tabular now appears as an image with zoom-able feature.
- Added preview viz on background when processing tabular data.
- All tabular fields are visible even if it's being processed.
- Added stats for null/invalid fields in chart preview (Also added in Export).
- Added tick mark and axis for count in charts.
- Added better message when tabular sheets are empty.
- Added icons for empty message in tabular sheet.
- Add support for close on 'Esc' for Tabular Pop-up modals.
- Change date example from 25th Dec 1994 to 24th march 2005.
- Added grid in histogram.


### Export
- Export now supports multiple fonts.
- Added SI prefix separators in export.
- Added default 'No Preview Available' images for charts which cannot be exported in docx format.
- Removed border for graphs.
- Date in export is now treated as strings.
- Resolved issues with too many bar names.
- Added ability to re-trigger export through admin panel.
- Added pending image message during export.

### Technical
- Updated Sentry SDK.
- Upgraded packages for enabling Redis SSL in celery.
