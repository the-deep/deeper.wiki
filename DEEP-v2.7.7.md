| repo | branch |
| --- | --- |
| server | https://github.com/the-deep/server/releases/tag/release-v2.7.6 | 
| client | https://github.com/the-deep/client/releases/tag/release-v2.7.5 | 

## Fixes

### Project and analysis framework membership separated in admin panel:
Membership management for projects and analysis frameworks has been split up in the admin panel, giving admins better control and organization.

### REST to GraphQL:
Cloning analysis frameworks, creating regions and all geo areas related operations are now implemented using GraphQL.

### Ghost widgets removed from prediction tag mapping:
Cleaned up the prediction tag mapping by stripping out any ghost widget tags, so only relevant tags are included.

### Fixed missing citation dates:
Citation dates in Analysis Module has been fixed along with a few other minor fixes.

### Display info message for projects with no analysis framework:
Projects that don’t have an analysis framework now display an info message to keep users informed.

### Widget names are now shown in analytical frameworks:
Can now see the widget names in the analytical framework view.

