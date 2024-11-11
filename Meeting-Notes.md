## Meeting 1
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


##  Meeting 2:
- Date : 01.30.2024, 20:00
- Place of Meeting: Discord SWE574-2024Fall Server, Group-3 Channel
- Participants: Full-Team

### Meeting Agenda:

1. Deciding on Tech: React or React Native
2. Work distribution for Next week: 07.10.2024 (Mock-up Screen, Requirement Specification, Milestones)
3. Setting up Local Development Environment
4. Overview of the Repository and Previous

### Discussion:
**1**-APK olarak almayı düşündüğümüz için ilk başta react native yapmayı düşündük fakat, requirementslar arasında APK olması gerekliliği olmadığı için var olan React Native front-end'in mobile uygun olarak sağlanması daha bildiğimiz bir alanda istediğimiz dizayna göre yöneltebiliriz. React kullanırken fakat sorunlar olacaktır. Bu sorunlardan bir tanesi telefonun native özelliklerinin kullanılamaması. Bu yüzden React kullanılırsa, mobile uygulanan uygulamanın ona göre uyarlanmasınıdır. İkinci sorun ise Push Notification zorunluluğuydu. Sadece React yazarak push-notification gibi özellikler kullanılmayacaktı. Fakat Push Notification zorunluluğu olmadığı için React Native kullanmamıza gerek kalmadı. 

Mobil'e yapmaya React ile yaparsak, ya mobilde sadece çalışacak bir kod yazıp link verebiliriz veya siteyi daha responsive hale getirebiliriz. Şimdilik son olarak React diyoruz. Çoğunluğun React ile olan az çok tecrübesi, projenin çoktan var olması ve daha birbirimize bu konuda daha çok yardımcı olabileceğimiz için, Front-End için teknolojimisi React Native yerine React'a geçiriyoruz. 

React için, mobile uygularken nasıl responsive yapacağız sorusunda, mobile uygun bir şekilde yapacaksak, ekranı sığdırma problemi yok fakat mobile ve web'e uygun olan iconları ayırmamız gerekmektedir. Bunun için ise mobil mi web mi check edeceğimiz komponentleri başka bir class ile sarabilir ve o class içerisinde returnleyerek check edebiliriz. Veyahut, farklı bir deployment ile yapabiliriz. 


Sonuç: REACT

**2-**
Mock-Up 1 Recommendation System: Son derste bahsedilen issuelardan bir tanesi recommendation sistemiydi ve bu sistemi sadece ne fazla aktivite yapan, like yapan, comment atılan postlarla gidilirse, yeni gelenlerin görünürlüğü azalacaktır. Bu yüzden recommendation yaparken dikkat etmemiz lazım. Mock-up screen'de bahsetmemiz gerekenlerden bir tanesi recommendation sistemi mock-up'ı yapmak ve bu etkenlere dikkat edilebilir. 

Highlight : Force Recommendation -> %70'i popüler ve aktivitesi çok olan topluluklarken %30'unu ise daha az popüler komunitelerden popüler komunitelerle bağlantılı labellardan seçeceriz ve userlara takip etmeye zorlayabiliriz.

Force: Yeni kullanıcı ilgi alanlarını seçecek ve bunlarla match eden toplulukları göstereceğiz.

What is hot today?: Most recent postların gösterdiği yeni toplulukların da olduğu postları da tarihe sıralı olarak gösterebiliriz.

Tag Sistemi: Topluluk oluştururken zorunlu olarak tag koyma getiririz ve örnek tagleri de yönlendirmek için verebiliriz. Fakat, userlar typo yaparlarsa ve istediği tagleri yanlış yazarlarsa, ya da benzer yazarlarsa bu taglar birbirine nasıl uyacak ? Ex: #Otomobil, #Otomobiller, #Otombller. Topluluklar kuruldukça kategoriler artar.

Predefined olarak bir sürü tag belirleyeceğiz, böylece özelleşmek isteyen communitylere aradaki taglerden seçeceğiz. Böylece kullanıcılar kendi communitylerini belirlerken, 

Mock-up 2 Activity Stream: İnsanların toplulukarda yaptığı her aktivite için, aktiviteyi takip eden bir 'feed' olacak. İlk düşündüğümüz her kommunite için yapacağımız bir Activity database tablosu ve bu aktivitenin logunu tutaağız. Bunları tiplere ayırıp bu tiplere göre aktivite bildirimi yazdıracağız. Time stamp, aktivitenin ne olduğu (like, create, comment), Aktivitenin kimin yaptığı (id1,id3,etc), aktivitenin yapıldığı yer(oguz commented on 'TITLE').

Activity Stream V2.2'ye bakıldığında initial olarak düşündüğümüz benzemektedir. Bunun detaylı teknik halleri, daha ilerki safalarda kararlaştırılıp yazılacaktır. Mock-up screen ise göstermesi gerekenler benzer olmalıdır. 

Requirements Specifications mock-up screenlerden ve önceki ders esnasındaki buluşmadaki notları kullanılarak oluşturulacak (Mobil Req, Activity Stream Req, Recommendation Req)

**3-** Local Development Environment:
Herkes local development environment kurup ve pushlayıp ayağa kaldırsın. En geç Pazartesine kadar hazır olmalı. 

4- Bu kısım sonraki buluşmaya ertelenmiştir.

### Actions:

1. Cankut Milestoneları yazacaktır.
2. Yunus Emre, Mock-up for Activity 
3. Ahmet Ozmus, Mock-up for Recommendation System
4. Ahmet Dolma, Activity Requirements
5. Oğuz Özüer, Recommendation Requirements
6. Nilay, Mobil Requirements

##  Meeting 3:
- Date : 13.10.2024, 16:00
- Place of Meeting: Google Meetings
- Participants: Full-Team

### Meeting Agenda:

1. Database design for new features
2. Defining the scope of the recommendation system
3. WikiData integration
### Discussion:

**1** - WikiData Integration
- We discussed how WikiData can be utilized within the application to identify user interests through labels. The goal is to integrate WikiData to gather relevant labels and store them for use in the application. After integrating WikiData, we reviewed how to store this data in the database and outlined the relationships between WikiData-derived labels and other entities.

**2**- User Interests and Database Design
- To capture user interests, users will select specific interests during registration. Based on these inputs, the application will send requests to WikiData to retrieve labels, which will then be stored in a dedicated database table. This approach will organize user preferences, creating a structured foundation for a personalized recommendation system.

**3**- Recommendation System Scope and Implementation
- We defined the scope of the recommendation system to primarily focus on aligning content with user interests. While building the database, we will make WikiData requests to automatically label relevant data and store these labels in the database. This will support a recommendation feature that suggests content to users based on their interests.
- For posts, we discussed embedding labels within post templates instead of manually adding them, to streamline content alignment with user preferences. Upon entering the community page, users will initially see posts displayed in chronological order. Through a dropdown menu, users can filter content by "Most Popular" or "My Interests" (names still under discussion) to view posts aligned with their interests or popular content in the community.

### Actions:
- **Yunus Emre**: Prepare ER diagrams for the recommendation system based on the database structure and content filtering criteria discussed. **Deadline**: 16.10.2024

## Meeting 4

## Meeting 5:
- **Date**: 19.10.2024, 14:00
- **Place of Meeting**: Google Meetings
- **Participants**: Full-Team

### Meeting Agenda:
1. Identification of missing features based on requirements
2. Adapting mobile UI from WEB-UI
3. Reviewing and updating the existing project architecture
4. Updating ER diagram
5. Design document review and back-end design decisions
6. Planning project presentation and task segregation
7. Bugfix decisions

### Discussion:

**1** - Identification of Missing Features
- We reviewed the current project requirements and identified missing features. Each missing feature was discussed in detail.

**2** - Adapting Mobile UI from WEB-UI
- We discussed the process of adapting the mobile interface from the web version. The design will prioritize user-friendly navigation and consistent styling with the existing web UI. We also reviewed the importance of maintaining responsiveness and considered platform-specific features that could enhance the mobile experience.

**3** - Project Architecture Review
- The team revisited the existing project architecture, debating whether it is feasible to make any significant changes at this point. After brainstorming, it was agreed that the current architecture is generally sound but may require minor adjustments for scalability and performance.

**4** - ER Diagram Update
- We reviewed the current ER diagram and made updates based on the discussed changes, particularly focusing on the recommendation system and the integration of new features. The diagram was refined to better represent the relationships between the newly introduced entities.

**5** - Back-End Design Decisions
- Design documents were reviewed, and the team discussed back-end design decisions. How the new features will be implemented and affect the existing architecture is discussed. 

**6** - Project Presentation Preparation
- We discussed the upcoming project presentation, dividing tasks among the team members. Each participant will present their respective part of the project. 

**7** - Bugfix Decisions
- The team reviewed existing bugs and made decisions on which ones should be prioritized for fixing. 

### Actions:
- **Yunus Emre**: Update the ER diagram based on new features and changes discussed. **Deadline**: 23.10.2024
- **Team**: Open individual issues for the identified missing features.
- **Team**: Each member will prepare and practice their section for the project presentation.


## Meeting Notes 6:

- **Date**: 11.11.2024
- **Place of Meeting**: Zoom
- **Participants**: Whole Team

### Meeting Agenda:
1. Review of Completed Features and Pending Tasks
2. Database Population Using Scripts
3. Unit Testing and Task Segregation
4. Mobile-View Adjustments and Required Imports
5. Data Population for Recommendation and Activity Stream
6. Error Handling System
7. Testing and Bug Reproduction
8. Merging Development Branch to Main

### Discussion:

**1** - Review of Completed Features and Pending Tasks  
- Each participant provided updates on the features they’ve worked on, and we discussed what is missing in terms of frontend implementation for activity, invitations, and the global image system. The global image system will be merged soon, and there is confidence in the progress so far.

**2** - Database Population Using Scripts  
- The team discussed the use of scripts to populate the database, which is being done for various features, ensuring data consistency for testing and further feature development.

**3** - Unit Testing and Task Segregation  
- We addressed the need for unit testing, focusing on segregating tasks to make the implementation smoother. Discussions were held on how to write the necessary unit tests for the newly added features.

**4** - Mobile-View Adjustments and Required Imports  
- The adjustments needed for mobile-view were reviewed, specifically what imports would be required to support responsiveness and better user experience across devices.

**5** - Data Population for Recommendation and Activity Stream  
- The population of data for recommendation systems and activity streams was discussed, emphasizing the importance of real and diverse data for accurate testing and feature validation.

**6** - Error Handling System  
- It was noted that there is a global error handling infrastructure in place. Using the code `dispatch(setErrorMessage(string))`, error pop-ups are displayed on the frontend, which should be user-friendly and understandable.

**7** - Testing and Bug Reproduction  
- The team is revisiting the application to test the new features and reproduce previously reported bugs, ensuring that they are resolved with the latest updates.

**8** - Merging Development Branch to Main  
- The decision was made to merge the development branch into the main branch after thorough testing and bug verification.

### Actions:
- **Ahmet Dolma**: Finalize reporting system and image frontend.
- **Ahmet Özmüş**: Implement enum-template relation and finalize integration.
- **Nilay Aydın**: Complete advanced search integration and activity stream frontend.
- **Mehmet Oğuz Özüer**: Implement comment deletion and editing functionality.
- **Cankut Er**: Continue with community and post recommendation development.
- **Team**: Complete unit tests for respective features.
- **Team**: Prepare for final testing before merging to main.
