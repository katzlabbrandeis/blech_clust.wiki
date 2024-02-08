Mahalanobis Distance accounts for direction of variance in Gaussians.<br><br>
Autosorting in `blech_clust` merges clusters if the average Mahalanobis distance of all points in a cluster (relative to another cluster) is below a specified threshold. The merging is carried out if either the cluster a->b or b->a average distance is below the threshold.<br><br>
As an example, clusters with a->b distance of 2.29 and b->a distance of 3.86 will be merged given a threshold of 3, even though one of the distances is greater than the threshold.
 
The plots below are intended to visually give a sense of what this average Mahalanobis distance represents. 

First value in title of each subplot indicates average Mahalanobis distance of blue cluster relative to red cluster.<br>
Second value indicates average Mahalanobis distance of red cluster relative to blue cluster.<br><br>
![mahal_dist_test](https://github.com/abuzarmahmood/blech_clust/assets/12436309/8e1bf35b-b59f-4272-b40d-f3fcf101628c)
