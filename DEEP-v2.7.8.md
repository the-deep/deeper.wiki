| repo | branch |
| --- | --- |
| server | https://github.com/the-deep/server/releases/tag/release-v2.7.7 | 
| client | https://github.com/the-deep/client/releases/tag/release-v2.7.8 | 

## September fixes and release

JSON Exports: Handle error when widgets are deleted:
The issue of JSON exports failing on deletion of a widget has been fixed. The export process now handles these cases smoothly.

Fixed Analysis Module filters:
Filters for ‘entry text’, ‘lead title’ and ‘has comment’ have been fixed in the analysis module.

Duplicate geo-tags fix:
When the geo-tags are removed from the analytical framework, the corresponding geotags are also removed.

Missing geo areas fix:
A bug that caused geo areas to go missing has been resolved.

Fixed Geo Areas UI breaks when multiple geos are selected:
UI issue where selecting multiple geo areas caused the interface to break has been fixed.

Fixed accessibility issue in image module while tagging:
The scrolling issue in the image tagging module has been resolved, ensuring that tagging works smoothly for all users.
