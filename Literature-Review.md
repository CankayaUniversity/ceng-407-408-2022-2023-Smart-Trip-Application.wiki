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
> Dijkstra's algorithm is a graph search algorithm that solves the single-source shortest path problem for a graph with nonnegative edge weights, producing a shortest path tree. It is often used in routing and as a subroutine in other graph algorithms. The algorithm works by starting at a given "source" node and iteratively visiting the nodes that are closest to the source, updating their distances from the source as it goes. Once all reachable nodes have been visited, the algorithm has found the shortest path from the source to all other nodes in the graph. It was conceived by computer scientist Edsger W. Dijkstra in 1956 and published three years later. The algorithm exists in many variants; Dijkstra's original variant found the shortest path between two nodes, but a more common variant fixes a single node as the "source" node and finds shortest paths from the source to all other nodes in the graph, producing a shortest-path tree.

In a trip application, Dijkstra's algorithm can be used to find the shortest path between two locations. For example, if a user wants to find the shortest route between their current location and a nearby restaurant, the algorithm can be used to find the shortest path based on the distance between the locations. The algorithm can also be used to find the shortest path between two locations taking into account other factors such as traffic conditions or the availability of certain amenities along the way. For example, if a user is looking for the shortest route to a restaurant that is wheelchair-accessible, the algorithm can be used to find the shortest path based on the distance and the availability of wheelchair-accessible routes. Additionally, the algorithm can be used to find the shortest path to a destination that has multiple possible routes, allowing the user to choose the route that best meets their needs and preferences.

![image](https://user-images.githubusercontent.com/57957472/210866205-6f8a0bb9-420a-4726-827a-3fe3d33d69de.png)
<pre>
`
function Dijkstra(Graph, source):
  dist[source] ← 0
  for each vertex v in Graph:
    if v ≠ source
      dist[v] ← inf
      prev[v] ← undefined
  Q ← the set of all nodes in Graph
  while Q is not empty:
    u ← vertex in Q with smallest distance in dist[]
    if dist[u] = inf
      break
    remove u from Q
    for each neighbor v of u:
      alt ← dist[u] + length(u, v)
      if alt < dist[v]
        dist[v] ← alt
        prev[v] ← u
  return dist[], prev[]
`
</pre>
### 3.2 A* Algorithm
>A* is a graph search algorithm that is used to find the shortest path between two vertices in a graph. It is an extension of Dijkstra's algorithm that also uses a heuristic function to guide the search. The heuristic function estimates the cost of the optimal path from the current vertex to the goal vertex, and the algorithm uses this estimate to guide the search towards the goal.

In a trip application, A* can be used to find the shortest path between two locations. For example, if a user wants to find the shortest route between their current location and a nearby restaurant, the algorithm can be used to find the shortest path based on the distance between the locations and the estimated time required to travel between the locations. The algorithm can also be used to find the shortest path between two locations taking into account other factors such as traffic conditions or the availability of certain amenities along the way.

Pseudocode for A* algorithm
<pre>
`
function A*(start, goal)
    closedSet := {}
    openSet := {start}
    gScore := map with default value of Infinity
    gScore[start] := 0
    fScore := map with default value of Infinity
    fScore[start] := heuristic_cost_estimate(start, goal)
    while openSet is not empty
        current := the node in openSet having the lowest fScore[] value
        if current = goal
            return reconstruct_path(cameFrom, current)
        openSet.Remove(current)
        closedSet.Add(current)
        for each neighbor of current
            if neighbor in closedSet
                continue
            tentative_gScore := gScore[current] + dist_between(current, neighbor)
            if neighbor not in openSet
                openSet.Add(neighbor)
            else if tentative_gScore >= gScore[neighbor]
                continue
            cameFrom[neighbor] := current
            gScore[neighbor] := tentative_gScore
            fScore[neighbor] := gScore[neighbor] + heuristic_cost_estimate(neighbor, goal)
    return failure

function reconstruct_path(cameFrom, current)
    total_path := [current]
    while current in cameFrom
        current := cameFrom[current]
        total_path.append(current)
    return total_path
`
</pre>

### 3.3 Breadth First Search
>Breadth-first search (BFS) is an algorithm for traversing or searching a graph. It begins at the root node and explores all the neighboring nodes at the present depth level before moving on to the nodes at the next depth level. BFS is used to explore all the nodes reachable from the source vertex. It is used to find the shortest path between a starting node and a goal node in an unweighted graph.

In a trip application, BFS can be used to find the shortest path between two locations. For example, if a user wants to find the shortest route between their current location and a nearby restaurant, the algorithm can be used to find the shortest path based on the number of hops (edges traversed) between the locations. The algorithm can also be used to find the shortest path between two locations taking into account other factors such as the availability of certain amenities along the way. For example, if a user is looking for the shortest route to a restaurant that is wheelchair-accessible, the algorithm can be used to find the shortest path based on the number of hops and the availability of wheelchair-accessible routes. Additionally, the algorithm can be used to find the shortest path to a destination that has multiple possible routes, allowing the user to choose the route that best meets their needs and preferences.
<pre>
`
procedure BFS(G, start_v) is
    let Q be a queue
    label start_v as discovered
    Q.enqueue(start_v)
    while Q is not empty do
        v := Q.dequeue()
        for all edges from v to w in G.adjacentEdges(v) do
            if w is not labeled as discovered then
                label w as discovered
                Q.enqueue(w)

`
</pre>
### 3.4 Bellman-Ford Algorithm
>The Bellman-Ford algorithm is an algorithm that can be used to find the shortest paths from a source vertex to all other vertices in a weighted graph. It is similar to Dijkstra's algorithm, but it can handle graphs with negative edge weights as well as graphs with negative cycles (cycles with a total weight that is negative). The algorithm works by iteratively relaxing the edges of the graph, starting with the source vertex and working outward. At each iteration, the algorithm updates the distances of the vertices by taking the minimum of the current distance and the distance of the neighboring vertex plus the weight of the edge connecting the two vertices. The algorithm repeats this process until it has completed |V| - 1 iterations, where |V| is the number of vertices in the graph. If the algorithm detects a negative cycle during one of the iterations, it returns an error indicating that no solution exists.

In a trip application, the Bellman-Ford algorithm can be used to find the shortest path between two locations, taking into account both positive and negative edge weights. For example, if a user wants to find the shortest route between their current location and a nearby restaurant, the algorithm can be used to find the shortest path based on the distance between the locations, taking into account any detours or delays along the way. The algorithm can also be used to find the shortest path between two locations taking into account other factors such as traffic conditions or the availability of certain amenities along the way.

Pseudocode for Bellman-ford algorithm
<pre>
`
procedure BellmanFord(list vertices, list edges, vertex source)
   for each vertex v in vertices:
       distance[v] := inf
       predecessor[v] := null
   distance[source] := 0
   for i from 1 to size(vertices)-1:
       for each edge (u, v) with weight w in edges:
           if distance[u] + w < distance[v]:
               distance[v] := distance[u] + w
               predecessor[v] := u
   for each edge (u, v) with weight w in edges:
       if distance[u] + w < distance[v]:
           error "Graph contains a negative-weight cycle"
   return distance[], predecessor[]
`
</pre>

### 3.5 Floyd-Warshall Algorithm
>The Floyd-Warshall algorithm is an algorithm for finding the shortest paths in a weighted graph with positive or negative edge weights (but with no negative cycles). It is a dynamic programming algorithm that computes the shortest path between all pairs of nodes in a graph. The algorithm works by iteratively updating the distances between the nodes, starting with a distance matrix that contains the weights of the edges between the nodes. At each iteration, the algorithm compares the distances between the nodes through each intermediate node and updates the distance matrix with the minimum distance. The algorithm repeats this process until it has completed |V| - 1 iterations, where |V| is the number of vertices in the graph.

In a trip application, the Floyd-Warshall algorithm can be used to find the shortest path between any two locations in the graph. For example, if a user wants to find the shortest route between their current location and a nearby restaurant, the algorithm can be used to find the shortest path based on the distance between the locations, taking into account any detours or delays along the way. The algorithm can also be used to find the shortest path between two locations taking into account other factors such as traffic conditions or the availability of certain amenities along the way.
<pre>
`
procedure FloydWarshall()
   for each vertex v in vertices:
       for each vertex u in vertices:
           for each vertex w in vertices:
               if distance[u][w] > distance[u][v] + distance[v][w]:
                   distance[u][w] := distance[u][v] + distance[v][w]
`
</pre>

## 4. RELATED WORKS
### 4.1  SitOrSquat: Restroom Finder
> SitOrSquat, powered by Charmin, aims to help people find public restrooms near them or where they intend to travel and includes countries other than the United States. It allows users to access and save bathroom information wherever they go. Users contribute all toilet contents. Their database currently contains over 100,000 bathrooms.[5] SitOrSquat additionally makes use of Facebook Connect. If Facebook is used to log in, using this application may send private information about the user or device to Facebook. Users of SitOrSquat can include images in their reviews. The fact that SitOrSquat is run by a well-known consumer brand makes it noteworthy. Taking a cue from related, non-bathroom-focused businesses like Yelp, encouraging smartphone users to contribute their evaluations and images of public restrooms adds a social element to the app that keeps users interested through user-generated content. The Apple App Store and Google Play for Android devices both provide free downloads of the application.[6]

### 4.2  Flush: A Public Restroom Finder App
> Flush is a free application that has 190,000 public restrooms stored in its database. Mr. Ruston, one of the developers of the app, said he created the app in the hope that it would be useful for people with conditions such as Crohn's and Irritable Bowel Syndrome and would also be popular with tourists. The main purpose of the Flush application is to find the closest restroom in the current location of a person due to his/her urgent needs. It also works and it's getting harder and harder to find free restrooms. The flush Toilet Finder application was created to solve this problem. The app uses the phone's GPS to show if there are free and disabled restrooms around the world. Users can find the closest restrooms in the location they set by navigating the maps inside the application. While searching for the nearest restrooms, they can search by filters such as those that charge a fee or show whether they have access or only show places with restrooms for the disabled. In addition, when they select a restroom, they can request directions to that restroom from their location. Users can also add public restrooms that are missing from the database to the application. This application, which works even offline, can be used in emergencies even without an internet connection. In addition, this mobile application with a global database is free for IOS and Android.[7][8]

### 4.3 Yelp
> Yelp is a publicly traded American company headquartered in San Francisco, California. The company has developed the Yelp.com website and Yelp mobile app. Once you access your Yelp location service, select any category and list things close to you on maps with a high rating. There is an option to comment on anything in the categories. and users can see previously made comments. To give a few examples of the categories in this mobile application, which shows almost everything nearby according to the location of the users:
It can be listed as Restaurants, Home Service, Auto Repair, Dry Cleaning, Phone Repair, Bars, Hair Salons, Gyms, Massage, and Shopping. Users can sign up with their Facebook, google, apple, or e-mail accounts. The database of the application includes countries other than the United States, and the Apple App Store and Google Play for Android and IOS devices provide free downloads of the application.[9]

### 4.4 Tuvaletler Bulucu
> Tuvaletler Bulucu is a free-to-use application in the Play Store for Android devices. The app currently has more than 100.000 downloads while having a rate of 2 out of 5 which is a sign of a bad user experience. The app uses Google Maps API to show available locations and toilets on the map. While the application interface is looking great, the app is asking users to report a toilet place. The user must report the toilet with his e-mail, toilet location, and an optional comment. Then the report is sent for review, and no other information is asked of the user, just the location and e-mail are required to report an available toilet. Also, maybe because of the lack of the reviewing phase or data collection, there are limited places with toilets according to the app in the capital city of Turkey, Ankara. That points to the rating of the app which is relatively low compared to the other apps on Play Store because the app isn't useful or effective at all.[11]

![toilet](https://user-images.githubusercontent.com/57957472/201465135-f7b8f87d-3f8e-4172-8f69-70616c5e3385.png)

## 5. CONCLUSION

There are numerous examples of toilet finder applications available on the market. However, the goal of this project is for users to be able to access a wealth of information about specific features, such as the quality/availability of toilet paper, soap, and so on, and to make decisions based on the comments made by other users. At the same time, mobile application development tools will be used, and we hope to create an easy and useful user interface. As a result, we hope that passengers will be able to enter the toilet of their choice and choose based on their own criteria in a comfortable manner during their journey.

## 6. REFERENCES
[1] Clement Serao, "WaterAid launched an innovative app launched to easily locate public toilets across Bangladesh", https://www.wateraid.org/bd/media/wateraid-launched-an-innovative-app-launched-to-easily-locate-public-toilets-across, 2018.

[2] Sema Ereren, "WC krizleri", https://www.haberturk.com/wc-krizleri-1974621, 2018.

[3] Wikipedia, "PathFinding", https://en.wikipedia.org/wiki/Pathfinding

[4] Tong Pan & Shuk Ching Pun-Cheng, "A Discussion on the Evolution of the Pathfinding Algorithms" https://www.preprints.org/manuscript/202008.0627/v1, 2020

[5] P&G Productions, "SitOrSquat: Restroom Finder", https://appadvice.com/app/sitorsquat-restroom-finder/511855507, 2012.

[6] Robert Williams, "P&G’s Charmin revamps mobile app for finding clean restrooms", https://www.marketingdive.com/news/pgs-charmin-revamps-mobile-app-for-finding-clean-restrooms/503837/, 2017.

[7] "Flush: A Public Restroom Finder App", https://apps.apple.com/us/app/flush-toilet-finder-map/id955254528

[8] "Flush: A Public Restroom Finder App", https://play.google.com/store/apps/details?id=toilet.samruston.com.toilet&hl=en_US&gl=US&pli=1

[9] "Yelp", https://www.yelp.com/](https://www.yelp.com/)

[10]  "Yelp: App", https://apps.apple.com/us/app/yelp-food-delivery-reviews/id284910350

[11] "Tuvaletler Bulucu", https://play.google.com/store/apps/details?id=de.pnpq.toiletlocator

[https://deliverypdf.ssrn.com/delivery.php?ID=645078002070014001011006103031120064049002040059035036071125126006005093004071017091100000007125053063114121084107064027092076033029000036017108125029083088024096116048054021070076004025029076089094026092087079109091110082028073076117066120106021084127&EXT=pdf&INDEX=TRUE](https://deliverypdf.ssrn.com/delivery.php?ID=645078002070014001011006103031120064049002040059035036071125126006005093004071017091100000007125053063114121084107064027092076033029000036017108125029083088024096116048054021070076004025029076089094026092087079109091110082028073076117066120106021084127&EXT=pdf&INDEX=TRUE)

https://ieeexplore.ieee.org/abstract/document/761757