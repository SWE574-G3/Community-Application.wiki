### Table of Contents
- [Requirements Elicitation](#requirements-elicitation)
  - [Functional Requirements](#functional-requirements)
   - [System Requirements](#system-requirements)
   - [User Requirements](#user-requirements)
   - [Community Requirements](#community-requirements)
   - [Security and Integration](#security-and-integration)
   - [Recommendation Requirements](#recommendation-requirements)
   - [Activity Feed Requirements](#activity-feed-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Glossary](#glossary)

This is the Requirements Wiki-Page for the SWE574-G3 project. This page outlines and serves as a contract for the software we will be developing. The requirements are primarily written using the [EARS](https://alistairmavin.com/ears/) format. A [glossary](https://github.com/SWE574-G3/SWE-574-G3/wiki/Requirements#glossary) is provided at the bottom of the page to clarify the definitions of key terms
## Requirements Elicitation
- Should system offer a user's page specific to each user? If so, which features should be included in user's page? (create posts, save posts from other users, keep user profile info etc.)
- Should the system put a limit on the number of communities that can be created by a community creator?
- Can builders make their communities public/private? If so, what should be the flow to accept a new user to a private community; through application or through invitation?
- Should system have a certain limit for the amount of fields in post templates defined by the community creator?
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
- **UR07:** User shall be able to list invitations which are sent to them.
- **UR08:** User shall be able to accept an invitation which is sent to them.
- **UR09:** User shall be able to reject an invitation which is sent to them. 

### Community Requirements
- **CR01:** The system shall allow users to create communities by defining community name, post templates and description.
- **CR02:** The system shall provide community owners the mechanism to create information post templates for posts so that the community owners can describe the type of information shared in their communities.
- **CR03:** The system shall allow community owners to create as many schemas as they need.
- **CR04:** The system shall provide predefined data types for each data field value; such as geolocation, date, text, image, audio, video.
- **CR05:** The system shall have mechanisms to create, update and delete schemas after a community has been created.
- **CR06:** The system shall enforce users to choose a post template specifically created for the community they interact with before making a post.
- **CR07:** Where a community is private, the system shall allow community owners to send a new invitation to users.
- **CR08:** The system shall allow community owners to list invitations which are sent.
- **CR09:** The system shall allow community owners to cancel an invitation which is sent.
- **CR10:** Where a community is private, the system shall allow community moderators to send a new invitation to users.
- **CR11:** The system shall allow community moderators to list invitations which are sent.
- **CR12:** The system shall allow community moderators to cancel an invitation which is sent.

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

### Recommendation Requirements
- **RR01:** The system shall have a functionality to define and display highlights, which are collection of posts based on popularity and newness.
- **RR02:** When the system presents highlights, it shall ensure that 70% of the posts are popular and 30% are new. 
- **RR03:** When a user completes registration, the system shall present a list of communities and interests for the user to select from.
- **RR04:** The system shall utilize the user's selected communities and interests as input to the recommendation logic to display relevant content.
- **RR05:** The system shall allow users to filter posts in the recommendation section by most liked, most commented, or most recent posts.
- **RR06:** When a user creates a new community, the system shall require the user to select at least three predefined tags provided by the system.

### Commenting Feature Requirements

- **PCR01**: The system shall allow users to post comments on individual posts, ensuring that each comment includes the user's username and timestamp.
- **PCR02**: The system shall allow users to edit their comments within a specified timeframe after posting, maintaining a history of the original - comment.
- **PCR03**: The system shall allow users to delete their comments, removing them from the post immediately and updating the comment count accordingly.
- **PCR04**: The system shall allow users to reply to comments, creating a threaded discussion that displays replies in a nested format.
- **PCR05**: The system shall display the total number of comments for each post, updating in real-time as users add or delete comments.
- **PCR06**: The system shall allow users to upvote or downvote comments, influencing the comment's visibility and ranking within the discussion thread.
- **PCR07**: The system shall implement a moderation feature that allows designated moderators to remove inappropriate comments and manage comment threads effectively.

**PCR08**: The system shall provide users with the option to report comments that violate community guidelines, triggering a review process by moderators.

**PCR09**: The system shall notify users of replies to their comments through a notification system, encouraging engagement in discussions.

**PCR10**: The system shall allow users to sort comments by various criteria, such as "Top," "New," and "Old," enhancing the user experience in navigating comment threads.


### Activity Feed Requirements
<a name="Significant-User-Action"></a>
<a name="action-type"></a>

- **AFR01:** The system shall log every [significant user action](#Significant-User-Action) within a community.
- **AFR02:** The system shall generate an activity feed for each community.
- **AFR03:** The system shall allow registered users of a community to view the activity feed.
- **AFR04:** The activity feed shall be visible only to registered users of that specific community to maintain privacy.
- **AFR05:** The system shall provide a timeline view for the activity feed, displaying the most recent actions at the top.
- **AFR06:** The system shall allow users to filter the activity feed by  [action type](#action-type).
- **AFR07:** The system shall store historical activity logs for reference, allowing users to browse past activities.
- **AFR08:** The system shall highlight activities by community moderators or owners to make them more visible in the feed.

## Mobile Requirements
- **MR1:** The mobile version shall have a responsive, mobile-friendly layout that fits a range of screen sizes (from smartphones to tablets).
- **MR2:** The mobile version side menu.
- **MR3:** The mobile version shall include remaining web application's requirement.

## Non-Functional Requirements

## Glossary
| **Term**                | **Definition**                                                                                                                                               |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **User**                | A registered individual on the platform who can create posts, join communities, and interact with other users. Depending on the role, they may have additional permissions. |
| **Highlight**           | A curated collection of posts shown to users, comprising 70% popular and 30% new posts, designed to surface trending and fresh content.                       |
| **Moderator**           | A user assigned to oversee content and interactions within a community. They can manage posts, delete inappropriate content, and remove users from the community. |
| **Creator**             | The user who creates a community and has control over its setup, rules, and member management. They can also transfer the "Creator" role to another user.      |
| **Administrator (Owner)** | A user with administrative control over a community or platform. They can promote/demote users, manage settings, and ensure the community runs smoothly.       |
| **Community**           | A virtual group of users with shared interests where members post, comment, and engage in discussions. Communities can be public or private.                   |
| **Private Community**   | A community that restricts membership access to invited or approved users, offering greater privacy and controlled engagement.                                |
| **Public Community**    | A community open for anyone to join without approval, where posts and interactions are visible to all users.                                                  |
| **Post Template**       | A predefined structure for posts within a community, determined by the creator, to standardize content such as text, images, and other data types.             |
| **Tags**                | Keywords or labels associated with communities or posts that help categorize and filter content based on users' interests.                                     |
| **Recommendation System** | A feature that suggests relevant content, communities, or posts based on user interests, interactions, and tags within the platform.                         |
| **Roles**               | Defined levels of permissions within a community. Roles include Owner (Administrator), Creator, Moderator, and User, each with different privileges.           |
| **Upvote/Like**         | A feature allowing users to express approval of posts or comments, with highly liked/upvoted posts being prioritized in highlights or recommendations.         |
| **Subscription**        | A user's membership in a community, allowing them to engage with content and receive updates. Users can subscribe to multiple communities.                    |
| **Schema**              | A structured framework defining how posts are formatted in a community, ensuring consistency in content types like text, images, and videos.                   |



<a id="Significant-User-Action"></a>
### Significant User Actions Mentioned in [Activity Feed Requirements](#Activity-Feed-Requirements)
- **SUA 1:** Creating a new post within the community.
- **SUA 2:** Commenting on an existing post.
- **SUA 3:** Liking a post or a comment.
- **SUA 4:** Joining the community as a new member.
- **SUA 5:** Updating a profile, such as changing an avatar or description.

<a id="action-type"></a>
### Action Types to be Filtered in Activity Feed Mentioned in [Activity Feed Requirements](#Activity-Feed-Requirements)
- **AT1:** Comments on posts within the community.
- **AT2:** Likes on posts or comments.
- **AT3:** New posts created in the community.
- **AT4:** Users joining the community.

