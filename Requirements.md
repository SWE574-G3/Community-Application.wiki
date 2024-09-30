# Requirements

## Requirements Elicitation
- Should system offer a user's page specific to each user? If so, which features should be included in user's page? (create posts, save posts from other users, keep user profile info etc.)
- Should the system put a limit on the number of communities that can be created by a community creator?
- Can builders make their communities public/private? If so, what should be the flow to accept a new user to a private community; through application or through invitation?
- Should system have a certain limit for the amount of fields in post templates defined by the community creator?
- What are the needs for types of users? (Moderation, community moderation, administration etc)
- What is a user profile and what contents there should be in a user profile?
- What is a recommendation system? What ways to recommend?

30.09.2024:

- Community, content(post), user recommendation?

**Answer:** (based on tags? Familiar to similar activities. Such as similar communities or interacting similar posts/contents. Forcing user to choose some popular communities? Using profile to recommend communities etc. Recently popular stuff. Location based? Do not use it due to lack of quality content might not be shown to user. We don't want to have nothing if there is no history of interaction. Too strong recommendation mechanism will create a loophole. All the content will be connected to each other. Recommend other posts affiliated with the same community but it is not in the list of recommendation.)

Main problem is how to give incentive to users to keep the site being used:
- Shall there be a Rewarding System? (Ex: Reddit Karma, Badges, Top users etc.)
- Are we giving rewards to users or communities? (Focus is users)
- Are there going to be restriction to community entrance? (Age restriction) 

**SELF QUESTIONS**

What makes a community?
 - Contributors and organizers are main groups that are funding the group.
 - What can get organizers be inside the community?

As well as rewarding by likes and dislike and rewarding, we can connect that to recommendation system to endorse incentive. As well as them making people feel special? 
**NEED FOR ISSUE**: Recommendation Requirements (How are we going to set recommendation system that it won't be stuck in a loophole as contents, and, it will not make newbies forgotten. We don't want rich gets richer. No snowball affect, SEMANTIC LABELLING?) => TOP TAGS?
REWARD ISSUE?

Newbie:
1- Find Community How?
2- How to contribute to new community? Why they should feel like contributing? (Incentives)

Are we going to fight against Bad Reputation to avoid system abuse? (Name for likes can state quality of the post instead of liking the post which we can create incentive more onto quality rather than attention. Ex: Qualify/Disqualify)


Default badges and incentives, Self-customized badges?
(Titles: Builder, Worker etc or quality based titles that people might like. How much you give likes/dislikes, how much you comment post or even create communities. How to avoid abuse?) => concluded in people/community wanting to be special and identified. Tag based badges?


**Differences:**
1- Mobile and Web differences are mobile and web users. 

Are we going to exclude some of the features on mobile? 
 - Post Template Creation. 
 - How to upload image from user's mobile phone's pictures.
 - How to write posts 

Expecting Community Creators to be on Web and users to be able to post and provide them better environment to interact.

**ISSUE:** mobile application requirements. 
**ISSUE:** Activity Stream for communities or other users. (CREATING ACTIVITY TABLE TO SAVE ACTIVITIES IN THIS TABLE AT THE TIME OF ACITON) => NOTIFICATION WILL BE RESOLVED WITH THIS.

W3C ACRIVITY STREAM (V2.2) => Standart Important

MEETINGS:
Agenda (numbered manner)
Discussion for each
Results (Actions or created issue)

Next Week:

Mock Up Scenario (NEXT WEEK) = what community what content [Example](https://github.com/Oguzoz1/Studyhole-Community-Management/wiki/Information-Flow-Chart-for-Scenerios-for-Study-Together-Community)
Requirement Specification
Milestones(ilk ders)
Prepare your development environment

**END OF CLASS 30.09.2024**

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