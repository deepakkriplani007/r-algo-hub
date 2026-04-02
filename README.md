# R-Algo: Comprehensive Algorithms and Data Structures Library in R

A comprehensive collection of algorithms and data structures implemented in R. This repository contains implementations of various algorithmic paradigms and machine learning techniques.

## 📚 Repository Structure

### Classification Algorithms
Supervised learning algorithms for classification tasks:
- `decision_tree.r` - Decision Tree implementation
- `gradient_boosting_algorithms.r` - Gradient Boosting
- `knn.r` - K-Nearest Neighbors
- `light_gbm.r` - LightGBM implementation
- `logistic_regression.r` / `logistic_regression_2.r` - Logistic Regression
- `naive_bayes.r` - Naive Bayes classifier
- `random_forest.r` - Random Forest ensemble method
- `svm.r` - Support Vector Machine
- `xgboost.r` - XGBoost implementation

### Clustering Algorithms
Unsupervised learning algorithms for clustering:
- `k_means.r` / `kmeans_clustering.r` - K-Means clustering
- `dbscan_clustering.r` - DBSCAN clustering
- `gmm.r` - Gaussian Mixture Models
- `heirarchical_clustering.r` - Hierarchical clustering

### Data Manipulation
Utilities for data transformation and encoding:
- `label_encode.r` - Label encoding for categorical variables
- `one_hot_encode.r` - One-hot encoding
- `shorten.vector.r` - Vector shortening utilities

### Data Preprocessing
Data preparation and feature engineering:
- `data_normalization_standardization.r` - Normalization and standardization techniques
- `data_processing.r` - General data processing utilities
- `dimensionality_reduction_algorithms.r` - Dimensionality reduction techniques
- `k_folds.r` - K-Fold cross-validation
- `pca.r` - Principal Component Analysis

### Data Structures
Fundamental data structure implementations:
- `binary_search_tree.r` - Binary Search Tree
- `Queue/` - Queue implementation
- `Stack/` - Stack implementation

### Dynamic Programming
Solutions to classic dynamic programming problems:
- `coin_change.r` - Coin change problem
- `kadanes_algo.r` - Kadane's algorithm for maximum subarray
- `longest_common_subsequence.r` - LCS
- `longest_increasing_subsequence.r` - LIS
- `matrix_chain_multiplication.r` - Matrix chain multiplication
- `minimum_path_sum.r` - Minimum path sum
- `subset_sum.r` - Subset sum problem
- `travelingSalesman_bitmask.r` - Traveling Salesman Problem (bitmask DP)
- `0/` - 0/1 Knapsack problem variations

### Graph Algorithms
Graph traversal and optimization algorithms:
- `a_star_search.r` - A* search algorithm
- `bellman_ford_shortest_path.r` - Bellman-Ford algorithm
- `bidirectional_bfs.r` - Bidirectional BFS
- `breadth_first_search.r` - BFS
- `bridge_detector.r` - Bridge detection in graphs
- `depth_first_search.r` - DFS
- `dijkstra_shortest_path.r` - Dijkstra's algorithm
- `dinic_max_flow.r` - Dinic's maximum flow algorithm
- `floyd_warshall.r` - Floyd-Warshall algorithm
- `hamilitonian_cycle.r` - Hamiltonian cycle detection
- `iddfs.r` - Iterative Deepening DFS
- `johnson_shortest_paths.r` - Johnson's shortest paths algorithm
- `kosaraju_scc.r` - Kosaraju's strongly connected components
- `kruskal_mst.r` - Kruskal's Minimum Spanning Tree
- `prim_mst.r` - Prim's Minimum Spanning Tree

### Linked List Algorithms
Linked list implementations and techniques:
- `singly_linked_list.r` - Singly linked list
- `doubly_linked_list.r` - Doubly linked list
- `circular_linked_list.r` - Circular linked list
- `two_pointer_technique.r` - Two-pointer technique for linked lists

### Mathematics
Mathematical algorithms and utilities:
- `amicable_numbers.r` - Amicable numbers
- `armstrong_number.r` - Armstrong number checker
- `bisection_method.r` - Root finding using bisection method
- `catalan_numbers.r` - Catalan number generation
- `euclidean_distance.r` - Euclidean distance calculation
- `extended_euclidean_algorithm.r` - Extended Euclidean algorithm
- `factorial.r` - Factorial computation
- `fibonacci.r` - Fibonacci sequence
- `first_n_fibonacci.r` - First N Fibonacci numbers

### Regression Algorithms
Supervised learning algorithms for regression:
- `linear_regression.r` / `linearregressionrawr.r` - Linear regression
- `multiple_linear_regression.r` - Multiple linear regression
- `ann.r` - Artificial Neural Networks
- `anova_oneway.r` - One-way ANOVA

### Search Algorithms
Algorithms for searching within arrays and strings:
- `binary_search.r` - Binary search
- `linear_search.r` - Linear search
- `exponential_search.r` - Exponential search
- `interpolation_search.r` - Interpolation search
- `jump_search.r` - Jump search
- `ternary.search.r` - Ternary search
- `rabin.karp.string.search.r` - Rabin-Karp string matching
- `z.algorithm.search.r` - Z-algorithm for pattern matching

### Sorting Algorithms
Various sorting algorithm implementations:
- `bubble_sort.r` - Bubble sort
- `selection_sort.r` - Selection sort
- `insertion_sort.r` - Insertion sort
- `binary_insertion_sort.r` - Binary insertion sort
- `merge_sort.r` - Merge sort
- `quick_sort.r` - Quick sort
- `heap_sort.r` - Heap sort
- `counting_sort.r` - Counting sort
- `bucket_sort.r` - Bucket sort
- `radix_sort.r` - Radix sort
- `shell_sort.r` - Shell sort
- `cocktail_sort.r` - Cocktail/Shaker sort
- `comb_sort.r` - Comb sort
- `cycle_sort.r` - Cycle sort
- `gnome_sort.r` - Gnome sort
- `odd_even_sort.r` - Odd-even sort
- `pancake_sort.r` - Pancake sort
- `bitonic_sort.r` - Bitonic sort
- `intro_sort.r` - Introspective sort

### String Manipulation
String processing and manipulation algorithms

## 🚀 Usage

Each file contains an R implementation of the respective algorithm. You can:

1. **Source individual files** in your R environment:
   ```r
   source("path/to/algorithm.r")
   ```

2. **Use the algorithms** directly in your code after sourcing

3. **Study the implementations** to understand how each algorithm works

## 📋 Requirements

- R (version 3.x or higher)
- Required packages depend on specific algorithms (typically: `stats`, `utils`, etc.)

## 💡 Learning Resources

This repository is ideal for:
- Learning fundamental algorithms and data structures
- Understanding different machine learning approaches
- Practicing algorithmic problem-solving
- Reference implementations in R

## 📝 Notes

- Each file is self-contained with its implementation
- Some algorithms may have multiple variations or approaches
- Refer to individual files for specific function signatures and usage examples


---

**Happy Learning! 🎓**
