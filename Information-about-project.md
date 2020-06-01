### Information

-   Used the Elbow Method to find the number of clusters and found the optimal number of clusters to be 12. - [ref](https://www.geeksforgeeks.org/elbow-method-for-optimal-value-of-k-in-kmeans/)

-   ###### News Sources

         https://timesofindia.indiatimes.com/
         https://www.thehindu.com/
         https://www.bbc.com/news
         https://www.theguardian.co.uk/
         https://www.hindustantimes.com/
         https://indianexpress.com/
         https://www.dailypioneer.com
         https://www.deccanherald.com/
         https://www.telegraphindia.com/
         https://www.dnaindia.com/
         https://www.deccanchronicle.com/
         https://www.asianage.com/
         https://economictimes.indiatimes.com/
         https://www.tribuneindia.com/

-   The news clustering is based on [newspaper3k](https://pypi.org/project/newspaper3k/) module.
    The module does not make use of RSS feeds for its sources.

-   ###### Sample Output
```
Affinity Propogation:

![Affinity Propogation](https://github.com/1hef001/NewsCluster/blob/master/data/Aff.PNG)

Agglomerative Clustering:

![Agglomerative Clustering](https://github.com/1hef001/NewsCluster/blob/master/data/Agg.PNG)

Birch Clustering:

![Birch Clustering](https://github.com/1hef001/NewsCluster/tree/master/data/Birch.PNG)

DBSCAN:

![DBSCAN](https://github.com/1hef001/NewsCluster/tree/master/data/DBSCAN.PNG)

KMeans:

![KMeans](https://github.com/1hef001/NewsCluster/tree/master/data/KMeans.PNG)

MiniBatchKMeans:
![MiniBatchKMeans](https://github.com/1hef001/NewsCluster/tree/master/data/MiniKm.PNG)

Spectral Clustering:
![Spectral Clustering](https://github.com/1hef001/NewsCluster/tree/master/data/Spec.PNG)
```