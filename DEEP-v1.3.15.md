repo | branch
---------------|--------------------------------------------------------------------------
server        | https://github.com/the-deep/server/releases/tag/release-v1.3.13
client          | https://github.com/the-deep/client/releases/tag/release-v1.3.12
react store | https://github.com/the-deep/react-store/releases/tag/release-v1.3.8

### Project
- Private projects are available to users/domains set from admin panel

#### Project Privacy Behavior

Items | Public Project | Private Project <br> Member | Private Project <br> Non-member
--------|--------|--------|--------|
Visible in Discover projects page | Y | Y | N
Visible through API | Y | Y | N
Visible in list of projects <br> (in User profile & User group page) | Y | Y | N
Can use public framework | Y | Y | -
Can use private framework | N | Y | -
Private attachments <br> (documents, images, etc) | Y | Y | -
Can change the visibility | N | N | -

### Frameworks
- Private frameworks are available to users/domains set from admin panel
- Frameworks now support better role management with assignable editor, user and owner
- Framework edit button is split in two buttons:
    * Edit details: Change title, description and user roles
    * Edit widgets: Edit and add widgets in the framework

#### Private Framework Roles
Actions | Owner | Editor | Viewer | Members of <br> Project | Users of <br> Deep
--------|--------|--------|--------|--------|--------
Can add users and assign roles | Y | N | N | N | N
Can clone the framework | N | N | N | N | N
Can make the framework public | N | N | N | N | N
Can edit the framework | Y | Y | N | N | N
Can use the framework in other projects | Y | Y | Y | N | N
Can see the framework | Y | Y | Y | Y | N

#### Public Framework Roles
Actions | Owner | Editor | Users of Deep
--------|--------|--------|--------|
Can add users and assign roles | Y | N | N
Can clone the framework | Y | Y | Y
Can make the framework public | N | N | N
Can edit the framework | Y | Y | N
Can use the framework in other projects | Y | Y | Y
Can see the framework | Y | Y | Y

### Leads
- Add lead page count tab in leads page
