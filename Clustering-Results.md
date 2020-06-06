### Of the clustering algorithms used, Kmeans, Birch and MiniBatchKmeans show the most precise clusters.

The k as in the **number of clusters** for Kmeans and MiniBatch was found by using Elbow Method. The Elbow Method is one of the most popular methods to determine this optimal value of k. In cluster analysis, the elbow method is a heuristic used in determining the number of clusters in a data set. The method consists of plotting the explained variation as a function of the number of clusters, and picking the **elbow of the curve** as the number of clusters to use.

For more information on determining k using elbow method, click [here](https://www.geeksforgeeks.org/elbow-method-for-optimal-value-of-k-in-kmeans/)

The results of Affinity propogation, Agglomerative clustering, DBSCAN, BIRCH, Kmeans, MiniBatchKmeans and Spectral clustering are shown below: 


- **Affinity Propogation:**


Affinity Propogation shows one of the worst clusters with 59 clusters.

![Affinity Propogation](https://github.com/1hef001/NewsCluster/blob/master/data/Aff.PNG)

Moving on to DBSCAN


- **DBSCAN:**


DBSCAN is also not accurate since it has only 5 clusters.


![DBSCAN](https://github.com/1hef001/NewsCluster/blob/master/data/DBSCAN.PNG)


- **Agglomerative Clustering:**

Clusters are not unique. Clustering is inaccurate. Ref cluster #6 & #7.

![Agglomerative Clustering](https://github.com/1hef001/NewsCluster/blob/master/data/Agg.PNG)


- **Spectral Clustering:**

Spectral is more accurate than agglomerative, DBSCAN and Affinity propogation. 

![Spectral Clustering](https://github.com/1hef001/NewsCluster/blob/master/data/Spec.PNG)



- **Birch Clustering:**

Even though better than its other counterparts, cluster elements are still not unique.

![Birch Clustering](https://github.com/1hef001/NewsCluster/blob/master/data/Birch.PNG)



- **KMeans:**

![KMeans](https://github.com/1hef001/NewsCluster/blob/master/data/KMeans.PNG)



- **MiniBatchKMeans:**

![MiniBatchKMeans](https://github.com/1hef001/NewsCluster/blob/master/data/MiniKm.PNG)



Kmeans and MiniBatch Kmeans show some good clusters. It is more accurate than the others.