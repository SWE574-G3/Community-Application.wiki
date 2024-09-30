# Requirements

## Requirements Elicitation
- Should system offer a user's page specific to each user? If so, which features should be included in user's page? (create posts, save posts from other users, keep user profile info etc.)
- Should the system put a limit on the number of communities that can be created by a community creator?
- Can builders make their communities public/private? If so, what should be the flow to accept a new user to a private community; through application or through invitation?
- Which media types the system should support for builders to choose from while defining the schema? (urls, geolocations, text, images etc.)
- Should system have a certain limit for the amount of fields in schemas defined by the community creator?
- What are the needs for types of users? (Moderation, community moderation, administration etc)
- What is a user profile and what contents there should be in a user profile?
- What is a recommendation system? What ways to recommend?

## Functional Requirements
### System Requirements
- **SR01:** The system shall have "Owner", "Creator", "Moderator" and "User" roles, where "User" is a global default role and overwritten by the other roles inside a community as long as any other role than "User" is given.
- **SR02:** The system shall assign only one "Creator" to each community, which shall be the user who initially creates the community.
- **SR03:** The system shall allow transferring the "Creator" role to another user. 
- **SR04:** The system shall not allow an "Owner" to kick or demote another "Owner".
- **SR05:** The system shall allow the "Creator" and an "Owner" to promote/demote demote a "User" to/from "Moderator".
- **SR06:** The system shall allow a "Moderator" to kick a "User".
- **SR07:** The system shall allow a "Moderator" to edit/delete a post of another "User".
- **SR08:** The system shall allow a "User" to report a post.
- **SR09:** The system shall allow a "User" to report a "Moderator".
- **SR10:** If an individual wants to view the content of the website, then they shall register as a user.
- **SR11:** The system shall not support communities within communities.

### User Requirements
- **UR01:** User shall have a profile page including their avatar, description and a username. 
- **UR02:** User shall be able to view their post and comment history.
- **UR03:** User shall be able to create/update/delete all identity information(avatar, description, username, email, password) on the profile page.
- **UR04:** User shall be able to see a list of communities subscribed and owned. 
- **UR06:** User shall be able to comment on all communities except private ones. 

### Community Requirements
- **CR01:** The system shall allow users to create communities by defining community name, post templates and description.
- **CR02:** The system shall provide community owners the mechanism to create information post templates for posts so that the community owners can describe the type of information shared in their communities.
- **CR03:** The system shall allow community owners to create as many schemas as they need.
- **CR04:** The system shall provide predefined data types for each data field value; such as geolocation, date, text, image, audio, video.
- **CR05:** The system shall have mechanisms to create, update and delete schemas after a community has been created.
- **CR06:** The system shall enforce users to choose a post template specifically created for the community they interact with before making a post.

### Security and Integration
- **SIR01:** The system shall allow a "User" to view other "User"s' avatar, description and community subscriptions on their profile page.
- **SIR02:** The system shall allow a "User" to like or upvote a post.
- **SIR03:** The system shall allow a "User" to comment on a post.
- **SIR04:** The system shall provide an authentication mechanism.
- **SIR05:** The system shall give most liked or upvoted posts priority in terms of order of display in a community's main page.
- **SIR06:** The system shall allow a "Creator" and an "Owner" to put tags or labels on the community they are responsible for.
- **SIR07:** The system shall be able to recommend communities to a "User" based on the tags of the communities the "User" is already subscribed.
- **SIR08:** The system shall allow for to make communities private.
- **SIR09:** The system shall only allow "Creator" to make a community private, either at creation or afterwards.
- **SIR10:** The system shall allow recruitment of a new "User" to a private community only via invitation.
- **SIR11:** The system shall allow any "User" of a private community to send invitation to another "User".
- **SIR12:** The system shall provide search mechanisms for finding communities and posts in communities.

## Non-Functional Requirements