Not related to DimSum, but things that I find interesting

### TOC . 
1. [Robust Spectral Clustering](#robust-spectral-clustering)
1. [Domain Rules](#domain-rules)
1. [Funda Mentals](#funda-mentals)

## Detailed Notes

### Robust Spectral Clustering

Paper: [link](https://dl.acm.org/citation.cfm?id=3098156)  
Group: TMU, Technical University of Munich [link](https://www.kdd.in.tum.de/en/home/) .  
Key concepts :
Works around noise issues in spectral clustering.  
2 latent factor - clean, corrupt.  
Goal optimize eigenspace of laplacian.   
Approach: Model: Sparse latent decomposition, normalized laplacians. Algos: Eigen perturbation, Multi Dimensional Knapsack. Experiments: Local purity and global separation.

### Domain Rules
improving learning with domain rules, [video](https://youtu.be/b8ABJZ7lfXU) , not much progress, modified loss function to bias towards some domain things, alpha beta 

## Funda Mentals
1. [eigenvalues and eigenvectors](https://medium.com/fintechexplained/what-are-eigenvalues-and-eigenvectors-a-must-know-concept-for-machine-learning-80d0fd330e47) vector that does not change with scaling, so great generalisation and yet expresses the data well
1. [graph laplacian](https://samidavies.wordpress.com/2016/09/20/whats-up-with-the-graph-laplacian/) like partial differential equations discretized in the natural way
1. k-means, density-based clustering, Normalized mutual information NMI, silhoutte coefficient . 
1. Spectral clustering basics [link](https://arxiv.org/pdf/0711.0189.pdf)
