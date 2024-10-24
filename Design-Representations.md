# Entity Relation Diagram

![communitter-er](https://github.com/user-attachments/assets/9e713655-e9ac-4fa1-a5e8-cb0b4ffd9822)


* vote_type will be "upvote", "downvote".
* action in activity_feed table will be "join", "leave", "post_upvote", "post_downvote", "comment_upvote", "comment_downvote", "new_post", "new_comment", "profile_update".
* For post_upvote, post_downvote and new_post post_id will be needed.
* For comment_upvote, comment_downvote and new_comment comment_id will be needed.

# Use Case Diagram for Activity Feed System
This use case diagram illustrates the main actions available in an activity feed system for a community application. In this system, users can interact with the community by joining, posting content, commenting on posts, liking posts, and updating their profiles. These actions reflect the core engagement features, allowing users to participate actively and personalize their presence in the community. Additionally, users can view the activity feed to keep track of recent interactions and filter the feed to show specific activities based on their preferences, enhancing the user experience by making the feed more relevant.


![usecase_activity](https://github.com/user-attachments/assets/0f0131ec-b643-4168-9065-8ea4aeb4c50b)

# Use Case Diagram for Recommendation System
![usecaseRecommendation](https://github.com/user-attachments/assets/0aa877e7-5db9-4adf-9b99-7a8ab57d0b90)

# Class Diagram For Activity Feed
![Class-Diagram-Activity-Feed](https://github.com/user-attachments/assets/b200facd-84cc-4607-a1d3-6c6460880212)

# Sequence Diagrams of Logged Activities for Activity Feed
## Comment Logging 
![image](https://github.com/user-attachments/assets/e47f4256-db6e-435e-8c63-b48912cb0a79)
## User Joining a Community
![image](https://github.com/user-attachments/assets/4580369d-2072-473b-8018-01b85b8fb615)
## Moderator/Admin Pins a Post
![image](https://github.com/user-attachments/assets/fc45119b-a926-4875-81be-8cabf9ceef6c)
## User Views Activity Feed
![image](https://github.com/user-attachments/assets/d2fd0b5c-8dba-48fe-91d8-af732811e0a0)
## User Edits Posts 
![image](https://github.com/user-attachments/assets/41764844-0001-44ca-830e-0697d1e0dfda)

# Software Design for Recommendation Engine, Class and Sequence Diagrams

## Design Philosophy

This part of the design covers the proposed approach to implement a recommendation engine for the application. In order to achieve such goal, application needs certain semantic labelling activities to collect and match user interests. With this in mind, design is splitted into two parts;
- Interest Management (Collecting and/or removing user interests and community labels)
- Recommendation Engine (Matching collected interests with other labels/interests)

### Interest Management

Collection of interests or labels can be achieved at two particular states for both users and communities. For ease of explanation, users and communities will be referred as "entities" from this point on. These two states are "at the creation of entity" and "after entity is created". On the front-end of the application, users will be allowed to add labels/interests to at the entity creation. In addition, such "tags" can also be added and removed after entity is created. 
Achieving consistency for labels is not a trivial task since there needs to be a vast library for them with certain ids. Creating such a library is possible during the lifecycle of the application, yet not very feasible. For this reason, Wikidata will be utilized for semantic labelling. Wikidata contains unique codes for each potential item and provides a "parent-subclass" system to relate items that have shares certain characteristics, allowing the application to provide users a wider range of recommendations.
One particular constraint applied to the design is that, in order to achieve consistency, users will not be able to create "free-text" labels/interests for entities. They will use the free-text to search for relevant items in the Wikidata library and add the items found. Utilizing such approach, application will be able to collect and store interests/labels in a consistent way, leveraging the unique codes provided by Wikidata API.

### Recommendation Engine

Considering the "Interest Management" section, it is assumed that the application already has a functioning way to collect and store the semantic labels. At this point, only requirement left is to match the semantic labels to provide recommendations to the user. As already hinted, application will store the interests for users and labels for communities in the database, which are retrieved as explained in "Interest Management" section. Thus, for each user, recommendation engine in the backed will be able query user interests first, and then query for those interests among the communities using the unique codes to find the matching ones. Importance of Wikidata unique codes are revealed at this step, interests for users and labels for communities needs to be the same in order to match. It would not be easy if application used free-text instead of Wikidata unique codes.
To carry this flow one step further, application aims to widen the range of recommendations presented to a user, implementing a way to "guess" the user interests that are not explicitly defined by the users. Thus, it is considered to utilize "parent-subclass" tree of the Wikidata API. It is possible to obtain the parent classes of the interests provided by the user. Content that matches the unique codes of parent classes can also be added to the list of recommendations. However, there is a risk of overachieving here, as the subclass tree might be very deep. For this reason, it is decided to keep the lookup level to only one (1) level.


### Diagrams

Post recommendation sequence diagrams are not included as they are expected to have the identical or very similar workflow to the community recommendation steps. 

### Recommendation Class Diagrams:

![class_diagrams](https://github.com/user-attachments/assets/b4c43ea8-5da0-4ba8-9098-2d62f97d9998)

### Recommendation Sequence Diagrams:

![sequence_diagrams](https://github.com/user-attachments/assets/17811075-49d7-475a-b7da-4fc2e726586d)


