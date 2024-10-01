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
