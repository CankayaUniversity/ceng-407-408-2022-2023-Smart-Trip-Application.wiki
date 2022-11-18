##  CONTENTS

***
> Öz

> Abstract

> Introduction

> Strategy of Program

> Pathfinding Algorithms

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

## 3. PATHFINDING ALGORITHMS
> Games, navigation apps, logistics, and even in real life, while we are moving it, is no surprise to encounter pathfinding. Pathfinding or pathing is the plotting, by a computer application, of the shortest route between two points. It is a more practical variant of solving mazes.[3] This field of research is based heavily on search algorithms for finding the shortest path on a weighted graph. There are many search algorithms that are effective. However, several optimal search algorithms are generally used, preferred, and more efficient for finding the shortest path.
The problem of finding the best path or route between two places with a single criterion of the shortest distance, least time, or cost has been widely studied over the years. Many optimal path algorithms and their optimizations are proposed to compute the best or optimal option in any cost or weight, among which Dijkstra’s Algorithm is the most orthodox.[4] The following section contains an explanation of widely known and used pathfinding algorithms.

### 3.1  Dijkstra’s Algorithm 
> Named for its creator, Edsger Dijkstra, Dijkstra’s algorithm was first proposed in 1959 and is the immediate precursor of A*. The basic process is to assign each node a distance value, at first set to zero for the initial node and infinity for all other nodes. All nodes are marked as unvisited and the initial, node is marked as the current node. All nodes that are neighbors to the current node are examined and their distance D from the initial node is calculated through the current node is calculated (D = distance from the current node to a neighbor node + distance from the initial node to the current node). This value is equivalent to A*’s g(x) value and is calculated the same way. If this new distance D is less than the previously recorded distance D for that node, the new distance value replaces the old distance value for that node. When all neighbors of the current node are examined, the current node is marked as visited and will not be looked at again. The neighbor node with the lowest distance value is marked as the new current node and the process repeats until the target is marked as visited or all nodes are marked as visited without the target being found. Dijkstra’s algorithm can also be considered to be a special case of the A* algorithm, where the h(x) value is always equal to zero. Dijkstra’s algorithm, however, does not make use of the open and closed lists that A* does.[5] Dijkstra's Algorithm works on the basis that any subpath B -> D of the shortest path A -> D between vertices A and D is also the shortest path between vertices B and D.
![image](https://user-images.githubusercontent.com/57957472/201452977-2a1ea59a-aa11-4c1b-b828-3d80972a4bf9.png)
Djikstra used this property in the opposite direction i.e we overestimate the distance of each vertex from the starting vertex. Then we visit each node and its neighbors to find the shortest subpath to those neighbors. The algorithm uses a greedy approach in the sense that we find the next best solution hoping that the end result is the best solution for the whole problem.[6]


` Pseudocode for Dijkstra’s algorithm[6]

     function dijkstra(G, S)

      for each vertex V in G

        distance[V] <- infinite

        previous[V] <- NULL

        If V != S, add V to Priority Queue Q

    distance[S] <- 0

    while Q IS NOT EMPTY

        U <- Extract MIN from Q

        for each unvisited neighbor V of U

            tempDistance <- distance[U] + edge_weight(U, V)

            if tempDistance < distance[V]

                distance[V] <- tempDistance

                previous[V] <- U

    return distance[], previous[]
`

### 3.2 A* Algorithm
>The A* search algorithm is generally regarded as the de facto standard in-game pathfinding. It was first described in 1968 by Peter Hart, Nils Nilsson, and Bertram Raphael. For every node in the graph, A* maintains three values: f(x), g(x), and h(x). g(x) is the distance, or cost, from the initial node to the node currently being examined. h(x) is an estimate or heuristic distance from the node being examined to the target. The value of g(x) is the distance from the initial node to the current node through all previous nodes traversed to get to that point. Therefore if A* is examining node C as a possible next step in the path after traversing node B, then the g(x) value of node C is equal to the distance from the origin A to node B, plus the distance from node B to node C. This makes the g(x) value for a given node equal to the actual distance required to travel from the origin to that node, through all preceding nodes. h(x) is an estimate of the distance from the current node to the node located at the target. f(x) is the sum of g(x) and h(x). A* also maintains an “open list,” which is a list of all unvisited nodes, and a “closed list,” or a list of visited nodes. At the beginning of the search, all nodes are on the open list, and the initial node is marked as current. The values of g(x), h(x), and f(x) are calculated for each of its neighbors. If the new f(x) value of a node being examined is less than the previous f(x) value for that node, the new f value replaces the old f value. The current node is moved from the open list to the closed list, the neighbor node with the lowest f(x) value is marked as the new current node, and the process repeats until the target is added to the closed list, or there are no more nodes on the open list.[5]

Pseudocode for A* algorithm[7]

`
    
    1. Let P = starting point.

    2. Assign f, g, and h values to P.

     3. Add P to the Open list. At this point, P is the only node on the Open list.

      4. Let B = the best node from the Open list (i.e. the node that has the lowest f-value).

        a. If B is the goal node, then quit – a path has been found.

        b. If the Open list is empty, then quit – a path cannot be found
 
       5. Let C = a valid node connected to B.

       a. Assign f, g, and h values to C.

       b. Check whether C is on the Open or Closed list.

         i. If so, check whether the new path is more efficient (i.e. has a lower f-value).

       1. If so update the path.

        ii. Else, add C to the Open list.

       c. Repeat step 5 for all valid children of B.

        6. Repeat from step 4.
`

### 3.3 Breadth First Search
>Breadth-first search (BFS) is an algorithm for searching a tree data structure for a node that satisfies a given property. It starts at the tree root and explores all nodes at the present depth prior to moving on to the nodes at the next depth level. Extra memory, usually a queue, is needed to keep track of the child nodes that were encountered but not yet explored.[8]

`
    
    Pseudocode for Breadth First Search[o]

     create a queue Q
 
      mark v as visited and put v into Q
 
       while Q is non-empty 

     remove the head u of Q 

    mark and enqueue all (unvisited) neighbors of u
`

### 3.4 Bellman-Ford Algorithm
>The Bellman-Ford algorithm is a graph search algorithm that finds the shortest path between a given source vertex and all other vertices in the graph. This algorithm can be used on both weighted and unweighted graphs. Like Dijkstra's shortest path algorithm, the Bellman-Ford algorithm is guaranteed to find the shortest path in a graph. Though it is slower than Dijkstra's algorithm, Bellman-Ford is capable of handling graphs that contain negative edge weights, so it is more versatile. It is worth noting that if there exists a negative cycle in the graph, then there is no shortest path. Going around the negative cycle an infinite number of times would continue to decrease the cost of the path (even though the path length is increasing). Because of this, Bellman-Ford can also detect negative cycles which is a useful feature.[9]

Pseudocode for Bellman-ford algorithm[10]

`
    
    Bellman-Ford(int v)

	d[i] = inf for each vertex i

	d[v] = 0

	for step = 1 to n

		for all edges like e

			i = e.first // first end

			j = e.second // second end

			w = e.weight

			if d[j] > d[i] + w

				if step == n

					then return "Negative cycle found"

				d[j] = d[i] + w`

### 3.5 Floyd-Warshall Algorithm
>The Floyd-Warshall algorithm is a shortest path algorithm for graphs. Like the Bellman-Ford algorithm or the Dijkstra's algorithm, it computes the shortest path in a graph. However, Bellman-Ford and Dijkstra are both single-source, shortest-path algorithms. This means they only compute the shortest path from a single source. Floyd-Warshall, on the other hand, computes the shortest distances between every pair of vertices in the input graph. Floyd-Warshall is extremely useful in networking, similar to solutions to the shortest path problem. However, it is more effective at managing multiple stops on the route because it can calculate the shortest paths between all relevant nodes. In fact, one run of Floyd-Warshall can give you all the information you need to know about a static network to optimize most types of paths. It is also useful in computing matrix inversions.[11]

Pseudocode for Floyd-Warshall algorithm

`
    
    for i = 1 to N

      for j = 1 to N

         if there is an edge from i to j

            dist[0][i][j] = the length of the edge from i to j

         else

            dist[0][i][j] = INFINITY

    for k = 1 to N

      for i = 1 to N
 
         for j = 1 to N

           dist[k][i][j] = min(dist[k-1][i][j], dist[k-1][i][k] + dist[k-1][k][j])`

## 4. RELATED WORKS
### 4.1  SitOrSquat: Restroom Finder
> SitOrSquat, powered by Charmin, aims to help people find public restrooms near them or where they intend to travel and includes countries other than the United States. It allows users to access and save bathroom information wherever they go. Users contribute all toilet contents. Their database currently contains over 100,000 bathrooms.[13] SitOrSquat additionally makes use of Facebook Connect. If Facebook is used to log in, using this application may send private information about the user or device to Facebook. Users of SitOrSquat can include images in their reviews. The fact that SitOrSquat is run by a well-known consumer brand makes it noteworthy. Taking a cue from related, non-bathroom-focused businesses like Yelp, encouraging smartphone users to contribute their evaluations and images of public restrooms adds a social element to the app that keeps users interested through user-generated content. The Apple App Store and Google Play for Android devices both provide free downloads of the application.[14]

### 4.2  Flush: A Public Restroom Finder App
> Flush is a free application that has 190,000 public restrooms stored in its database. Mr. Ruston, one of the developers of the app, said he created the app in the hope that it would be useful for people with conditions such as Crohn's and Irritable Bowel Syndrome and would also be popular with tourists. The main purpose of the Flush application is to find the closest restroom in the current location of a person due to his/her urgent needs. It also works and it's getting harder and harder to find free restrooms. The flush Toilet Finder application was created to solve this problem. The app uses the phone's GPS to show if there are free and disabled restrooms around the world. Users can find the closest restrooms in the location they set by navigating the maps inside the application. While searching for the nearest restrooms, they can search by filters such as those that charge a fee or show whether they have access or only show places with restrooms for the disabled. In addition, when they select a restroom, they can request directions to that restroom from their location. Users can also add public restrooms that are missing from the database to the application. This application, which works even offline, can be used in emergencies even without an internet connection. In addition, this mobile application with a global database is free for IOS and Android.[15][16]

### 4.3 Yelp
> Yelp is a publicly traded American company headquartered in San Francisco, California. The company has developed the Yelp.com website and Yelp mobile app, which publishes crowdsourced reviews of businesses. Once you access your Yelp location service, select any category and list things close to you on maps with a high rating. There is an option to comment on anything in the categories. and users can see previously made comments. To give a few examples of the categories in this mobile application, which shows almost everything nearby according to the location of the users:
It can be listed as Restaurants, Home Service, Auto Repair, Dry Cleaning, Phone Repair, Bars, Hair Salons, Gyms, Massage, and Shopping. Users can sign up with their Facebook, google, apple, or e-mail accounts. The database of the application includes countries other than the United States, and the Apple App Store and Google Play for Android and IOS devices provide free downloads of the application.[17]

### 4.4 Tuvaletler Bulucu
> Tuvaletler Bulucu is a free-to-use application in the Play Store for Android devices. The app currently has more than 100.000 downloads while having a rate of 2 out of 5 which is a sign of a bad user experience. The app uses Google Maps API to show available locations and toilets on the map. While the application interface is looking great, the app is asking users to report a toilet place. The user must report the toilet with his e-mail, toilet location, and an optional comment. Then the report is sent for review, and no other information is asked of the user, just the location and e-mail are required to report an available toilet. Also, maybe because of the lack of the reviewing phase or data collection, there are limited places with toilets according to the app in the capital city of Turkey, Ankara. That points to the rating of the app which is relatively low compared to the other apps on Play Store because the app isn't useful or effective at all.[19]

![toilet](https://user-images.githubusercontent.com/57957472/201465135-f7b8f87d-3f8e-4172-8f69-70616c5e3385.png)

## 5. CONCLUSION

There are numerous examples of toilet finder applications available on the market. However, the goal of this project is for users to be able to access a wealth of information about specific features, such as the quality/availability of toilet paper, soap, and so on, and to make decisions based on the comments made by other users. At the same time, mobile application development tools will be used, and we hope to create an easy and useful user interface. As a result, we hope that passengers will be able to enter the toilet of their choice and choose based on their own criteria in a comfortable manner during their journey.

## 6. REFERENCES
[1] Clement Serao, "WaterAid launched an innovative app launched to easily locate public toilets across Bangladesh", https://www.wateraid.org/bd/media/wateraid-launched-an-innovative-app-launched-to-easily-locate-public-toilets-across, 2018.

[2] Sema Ereren, "WC krizleri", https://www.haberturk.com/wc-krizleri-1974621, 2018.

[3] Wikipedia, "PathFinding", https://en.wikipedia.org/wiki/Pathfinding

[4] Tong Pan & Shuk Ching Pun-Cheng, "A Discussion on the Evolution of the Pathfinding Algorithms" https://www.preprints.org/manuscript/202008.0627/v1, 2020

[5] Nikhil Krishnaswamy, "Comparison of Efficiency in Pathfinding Algorithms in Game
Development" https://via.library.depaul.edu/cgi/viewcontent.cgi?article=1010&context=tr, 2009

[6] Programiz, "Dijkstra's Algorithm", https://www.programiz.com/dsa/dijkstra-algorithm

[7] Ross Graham, Hugh McCabe, Stephen Sheridan, "Pathfinding in Computer Games" https://arrow.tudublin.ie/cgi/viewcontent.cgi?article=1063&context=itbj, 2003

[8] Wikipedia, "Breadth-first Search", https://en.wikipedia.org/wiki/Breadth-first_search

[9] Brilliant, "Bellman-Ford Algorithm", https://brilliant.org/wiki/dijkstras-short-path-finder/

[10] Alexa Ryder, "Bellman-Ford Algorithm: Finding shortest path from a node", https://iq.opengenus.org/bellman-ford-algorithm/#pseudocode 

[11] Alex Chumbley, Karleigh Moore, Jack Yang, Eli Ross, Jimin Khim, "Floyd-Warshall Algorithm", https://brilliant.org/wiki/floyd-warshall-algorithm/

[12] Algorithmist, "Floyd-Warshall Algorithm", https://algorithmist.com/wiki/Floyd-Warshall%27s_algorithm

[13] P&G Productions, "SitOrSquat: Restroom Finder", https://appadvice.com/app/sitorsquat-restroom-finder/511855507, 2012.

[14] Robert Williams, "P&G’s Charmin revamps mobile app for finding clean restrooms", https://www.marketingdive.com/news/pgs-charmin-revamps-mobile-app-for-finding-clean-restrooms/503837/, 2017.

[15] "Flush: A Public Restroom Finder App", https://apps.apple.com/us/app/flush-toilet-finder-map/id955254528

[16] "Flush: A Public Restroom Finder App", https://play.google.com/store/apps/details?id=toilet.samruston.com.toilet&hl=en_US&gl=US&pli=1

[17] "Yelp", https://www.yelp.com/](https://www.yelp.com/)

[18]  "Yelp: App", https://apps.apple.com/us/app/yelp-food-delivery-reviews/id284910350

[19] "Tuvaletler Bulucu", https://play.google.com/store/apps/details?id=de.pnpq.toiletlocator

[https://deliverypdf.ssrn.com/delivery.php?ID=645078002070014001011006103031120064049002040059035036071125126006005093004071017091100000007125053063114121084107064027092076033029000036017108125029083088024096116048054021070076004025029076089094026092087079109091110082028073076117066120106021084127&EXT=pdf&INDEX=TRUE](https://deliverypdf.ssrn.com/delivery.php?ID=645078002070014001011006103031120064049002040059035036071125126006005093004071017091100000007125053063114121084107064027092076033029000036017108125029083088024096116048054021070076004025029076089094026092087079109091110082028073076117066120106021084127&EXT=pdf&INDEX=TRUE)

https://ieeexplore.ieee.org/abstract/document/761757





























