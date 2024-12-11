| repo | branch |
| --- | --- |
| server | https://github.com/the-deep/server/releases/tag/release-v2.8.0 | 
| client | https://github.com/the-deep/client/releases/tag/release-v2.8.0 | 


## Fixes:

### Geo-area Unpublished Issues  
- Fixed unpublished geo areas being accessible across projects.  
- Added `isPublished` filter in the regions list query to ensure proper handling of unpublished geo areas.


### Browser Compatibility  
- Added proper messaging for non-compatible browsers when not using Google Chrome.

### OCR Filter  
- Fixed the hide/unhide functionality for OCR items and entries.

### Geo Area Status and Retrigger  
- Resolved issues where geo area background tasks would fail without retrigger options.  
- A new button to retrigger button for geo area tasks on the **Project Edit** page has been added.

![](https://s3-ap-southeast-1.amazonaws.com/tc-codimd/uploads/bfd1de8dd47b622a01f15af04.17.08 PM.png)


### Entry Edit Issues  
- Fixed the issues of users not being able to untag sectors that were previously tagged using NLP

### "Leave Project" Button  
- Added functionality to allow users to leave projects.  

![](https://s3-ap-southeast-1.amazonaws.com/tc-codimd/uploads/bfd1de8dd47b622a01f15af03.14.46 PM.png)


### LLM Integration for Assisted Tagging  
- Automatic extraction and assisted tagging now uses LLM to extract and classify entries.
