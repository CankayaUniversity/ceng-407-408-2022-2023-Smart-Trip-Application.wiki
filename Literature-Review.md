##  CONTENTS

***
> Öz

> Abstract

> Introduction

> Strategy of Program

> Integration of Google Maps Information

> Related Works

> Conclusion

> References


***

## ÖZ

> Yolda kullanılabilir, temiz ve müsait tuvaletler bulmak, özellikle kadınlar, çocuklar ve yaşlılar olmak üzere günlük taşıtlar için büyük bir zorluktur ve genellikle bir sağlık ve güvenlik sorunudur. Ayrıca dışarıda tuvalete gidememe fobisi olarak tanımlanan 'tuvalet kaygısı' günümüzde maalesef hala birçok insanı rahatsız etmektedir. Mayo Clinic'e göre, tuvalet krizi geçirmek uykunuzun kalitesini etkileyebilir, bu da seyahat etmenizi zorlaştırabilir ve hatta sosyal fobiye neden olabilir. Bu durum göz önünde bulundurularak, bu proje, belirli bir aralıktaki diğer kullanıcılar tarafından sağlanan temizlik, doluluk vb. kriterlere göre derecelendirmelerle birlikte mevcut tuvalet olanaklarını gösterecek bir mobil uygulama geliştirmeyi amaçlamaktadır. Bu yazımızda tuvalet uygulamalarının önemini, kullanacağımız araçların arkasındaki mantığı, ilgili çalışmaları ve arka planlarını inceliyor ve tartışıyoruz.
Ayrıca, en popüler iki mobil uygulama platformu olan Android ve iOS'u araştırıyoruz.

> Anahtar Kelimeler: Ionic, Java, Angular, Mobil Uygulama, Google Haritalar

##  ABSTRACT



> Finding usable, clean, and available restrooms on the road is a major challenge for daily commuters, particularly women, children, and the elderly, and is commonly a health and security concern.[1] In addition, the 'WC anxiety', which is described as the phobia of not being able to go to the toilet outside, unfortunately still troubles many people today. According to Mayo Clinic, having a WC crisis can affect the quality of your sleep, which can make it difficult for you to travel and even cause a social phobia.[2] Considering these situations, this project aims to develop a mobile application that will display available restroom facilities along with ratings based on criteria such as cleanliness, occupancy, etc. provided by other users within a given range. In this article, we examine and discuss the significance of restroom applications, the rationale behind the tools we will use, and related works and their backgrounds. Furthermore, we survey the two most popular mobile application platforms, Android and iOS.

> Keywords: Ionic, Java, Angular, Mobile Application, Google Maps




##  1. INTRODUCTION 

> Today, as technology develops, people can find answers to their problems due to a lot of information on the internet, and developing technology becomes a part of our lives. However, people do not always have access to accurate information. The frequency and accuracy of applications used especially while traveling are very low. Therefore, our main goal in our project called Smart Trip Application is to ensure that people have access to accurate and secure information even while traveling and to develop a mobile application that increases the quality of life. Users' may have urgent needs during travel or maybe people with various ailments. Therefore, our application, it is aimed to meet the needs of people by showing the closest clean toilets according to the location. Smart Trip Application provides an interface that includes facilities with toilets and then basic needs, along with the ratings provided by other users in the given range by accessing the location information in your region. Information reliability will be ensured due to the fact that the information is constantly updated, and thus users will be able to access the right information on time and in place wherever they are.
The organization of this document reflects what the relevant technologies are that we can use to build our solution.

## 2. STRATEGY OF PROGRAM 
### 2.1 Advantage & Disadvantage of Existing System
> In the tourism sector, news sources including newspapers, magazines, radio, and other straightforward methods that are readily accessible are the primary sources of tourist information. But the issue is that while travelers are on the move, they cannot quickly access travel information. Even if today's mobile devices are becoming more intelligent than PCs, they still have the following drawbacks: a small screen and tiny keyboard, a CPU with restricted processing power, memory with limited storage capacity, and a slow and unreliable Internet connection. Recent mobile devices frequently contain a travel guide application. However, these mobile devices' applications operate slowly as a result of constant bandwidth acquisition. As a result, using a mobile device is extremely challenging, and the amount of content that can be displayed on a mobile device's screen is constrained.

### 2.2 Basic Concept of Application
> The application shows detailed texts for users on the go, whether there are clean toilets suitable for use on the route, and people can meet their needs more easily and can objectively interpret and evaluate the facilities they stop at. In addition, tourists have problems in reaching places where they can meet their needs while traveling. Therefore, we intend to investigate how to set up a Smart Trip Application system to solve this problem.

### 2.3 Basic Concept of the Smart Trip Application

> The Smart Trip application aims to address the limitations of existing systems by providing detailed information about clean and accessible toilets along a user's travel route. The application allows users to easily find suitable restrooms, interpret and evaluate the facilities they encounter, and meet their needs more efficiently. The primary focus is on assisting tourists who face difficulties in accessing restroom facilities during their travels. The application intends to create a Smart Trip Application system to provide a solution to this problem.


## 3. Integration of Google Maps Information



### 3.1 Mapping Capabilities

> In the field of routing and navigation, classic algorithms such as Bellman-Ford, Dijkstra, and A* have been widely studied and applied. However, these algorithms typically work on static, predefined graphs and may not be optimally suited for the dynamic, real-world conditions that a location-based mobile application like Smart Trip Application needs to handle. These conditions can include real-time traffic, road closures, and varying routes, all of which can significantly impact the accuracy and efficiency of route suggestions. Google Maps is a widely used and trusted mapping platform that provides comprehensive location information. Integrating Google Maps into a toilet locator application can offer users a familiar and robust mapping interface for locating nearby toilets.

Consequently, we have decided to leverage the Google Maps API for our project. The Google Maps API is a well-established, robust solution for providing real-time location-based services. It includes features such as directions, distance calculation, and location search, and it incorporates real-time data, making it more suitable for our application than traditional static algorithms. Using Google Maps API also allows us to focus on the core features of our application, like restroom availability and user reviews, without reinventing the wheel for navigation and location services. Furthermore, Google Maps is a globally recognized platform with comprehensive coverage, which will be helpful for ensuring the usability and reliability of our app across different regions and countries in the future.

### 3.2 Navigation and Directions

> Leveraging Google Maps' navigation capabilities, a toilet locator application can provide directions to guide users to the nearest restroom. This feature can be particularly beneficial for individuals who are unfamiliar with the surroundings or have mobility challenges. 

By integrating Google Maps information, our application can benefit from the extensive database and functionality offered by Google Maps. It provides users with accurate and reliable location data, seamless navigation, and additional features that contribute to a more comprehensive and user-friendly experience.


## 4. RELATED WORKS
### 4.1  SitOrSquat: Restroom Finder
> SitOrSquat, powered by Charmin, aims to help people find public restrooms near them or where they intend to travel and includes countries other than the United States. It allows users to access and save bathroom information wherever they go. Users contribute all toilet contents. Their database currently contains over 100,000 bathrooms.[3] SitOrSquat additionally makes use of Facebook Connect. If Facebook is used to log in, using this application may send private information about the user or device to Facebook. Users of SitOrSquat can include images in their reviews. The fact that SitOrSquat is run by a well-known consumer brand makes it noteworthy. Taking a cue from related, non-bathroom-focused businesses like Yelp, encouraging smartphone users to contribute their evaluations and images of public restrooms adds a social element to the app that keeps users interested through user-generated content. The Apple App Store and Google Play for Android devices both provide free downloads of the application.[4]

### 4.2  Flush: A Public Restroom Finder App
> Flush is a free application that has 190,000 public restrooms stored in its database. Mr. Ruston, one of the developers of the app, said he created the app in the hope that it would be useful for people with conditions such as Crohn's and Irritable Bowel Syndrome and would also be popular with tourists. The main purpose of the Flush application is to find the closest restroom in the current location of a person due to his/her urgent needs. It also works and it's getting harder and harder to find free restrooms. The flush Toilet Finder application was created to solve this problem. The app uses the phone's GPS to show if there are free and disabled restrooms around the world. Users can find the closest restrooms in the location they set by navigating the maps inside the application. While searching for the nearest restrooms, they can search by filters such as those that charge a fee or show whether they have access or only show places with restrooms for the disabled. In addition, when they select a restroom, they can request directions to that restroom from their location. Users can also add public restrooms that are missing from the database to the application. This application, which works even offline, can be used in emergencies even without an internet connection. In addition, this mobile application with a global database is free for IOS and Android.[5][6]

### 4.3 Yelp
> Yelp is a publicly traded American company headquartered in San Francisco, California. The company has developed the Yelp.com website and Yelp mobile app. Once you access your Yelp location service, select any category and list things close to you on maps with a high rating. There is an option to comment on anything in the categories. and users can see previously made comments. To give a few examples of the categories in this mobile application, which shows almost everything nearby according to the location of the users:
It can be listed as Restaurants, Home Service, Auto Repair, Dry Cleaning, Phone Repair, Bars, Hair Salons, Gyms, Massage, and Shopping. Users can sign up with their Facebook, google, apple, or e-mail accounts. The database of the application includes countries other than the United States, and the Apple App Store and Google Play for Android and IOS devices provide free downloads of the application.[7][8]

### 4.4 Tuvaletler Bulucu
> Tuvaletler Bulucu is a free-to-use application in the Play Store for Android devices. The app currently has more than 100.000 downloads while having a rate of 2 out of 5 which is a sign of a bad user experience. The app uses Google Maps API to show available locations and toilets on the map. While the application interface is looking great, the app is asking users to report a toilet place. The user must report the toilet with his e-mail, toilet location, and an optional comment. Then the report is sent for review, and no other information is asked of the user, just the location and e-mail are required to report an available toilet. Also, maybe because of the lack of the reviewing phase or data collection, there are limited places with toilets according to the app in the capital city of Turkey, Ankara. That points to the rating of the app which is relatively low compared to the other apps on Play Store because the app isn't useful or effective at all.[9]

![toilet](https://user-images.githubusercontent.com/57957472/201465135-f7b8f87d-3f8e-4172-8f69-70616c5e3385.png)

## 5. CONCLUSION

There are numerous examples of toilet finder applications available on the market. However, the goal of this project is for users to be able to access a wealth of information about specific features, such as the quality/availability of toilet paper, soap, and so on, and to make decisions based on the comments made by other users. At the same time, mobile application development tools will be used, and we hope to create an easy and useful user interface. As a result, we hope that passengers will be able to enter the toilet of their choice and choose based on their own criteria in a comfortable manner during their journey.

## 6. REFERENCES
[1] Clement Serao, "WaterAid launched an innovative app launched to easily locate public toilets across Bangladesh", https://www.wateraid.org/bd/media/wateraid-launched-an-innovative-app-launched-to-easily-locate-public-toilets-across, 2018.

[2] Sema Ereren, "WC krizleri", https://www.haberturk.com/wc-krizleri-1974621, 2018.

[3] P&G Productions, "SitOrSquat: Restroom Finder", https://appadvice.com/app/sitorsquat-restroom-finder/511855507, 2012.

[4] Robert Williams, "P&G’s Charmin revamps mobile app for finding clean restrooms", https://www.marketingdive.com/news/pgs-charmin-revamps-mobile-app-for-finding-clean-restrooms/503837/, 2017.

[5] "Flush: A Public Restroom Finder App", https://apps.apple.com/us/app/flush-toilet-finder-map/id955254528

[6] "Flush: A Public Restroom Finder App", https://play.google.com/store/apps/details?id=toilet.samruston.com.toilet&hl=en_US&gl=US&pli=1

[7] "Yelp", https://www.yelp.com/](https://www.yelp.com/)

[8]  "Yelp: App", https://apps.apple.com/us/app/yelp-food-delivery-reviews/id284910350

[9] "Tuvaletler Bulucu", https://play.google.com/store/apps/details?id=de.pnpq.toiletlocator

[https://deliverypdf.ssrn.com/delivery.php?ID=645078002070014001011006103031120064049002040059035036071125126006005093004071017091100000007125053063114121084107064027092076033029000036017108125029083088024096116048054021070076004025029076089094026092087079109091110082028073076117066120106021084127&EXT=pdf&INDEX=TRUE](https://deliverypdf.ssrn.com/delivery.php?ID=645078002070014001011006103031120064049002040059035036071125126006005093004071017091100000007125053063114121084107064027092076033029000036017108125029083088024096116048054021070076004025029076089094026092087079109091110082028073076117066120106021084127&EXT=pdf&INDEX=TRUE)

https://ieeexplore.ieee.org/abstract/document/761757