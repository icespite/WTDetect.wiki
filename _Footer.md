# RQ: The Structure and Content Features of PTG (Review-B, C)
On the basis of original Table 6, we add the column of _Reference_, which reflects the literature we referred to select the existing features. Notably, _New_ in column _Reference_ means the the newly implemented features.

**Table 6: The structure features and content features of PTG**
|Feature Type|Feature Name|Description|Reference|
|-------|-------|-------|-------|
|Structure|Graph Size|The number of nodes, the number of edges, the ratio of nodes and edges, the number of subgraphs|[1]|
|Structure|Graph Density|The average density of all subgraphs|New|
|Structure|Average Connectivity|The average of the in-degree and out-degree of all nodes in the graph|New|
|Structure|Source and Sink Nodes|The number of all Source nodes and Sink nodes in the graph|New|
|Structure|Degree of Source Nodes|The average in-degree, average out-degree, average sum of in-degree and out-degree, and average connectivity of Source nodes|New|
|Structure|Degree of Sink Nodes|The average in-degree, average out-degree, average sum of in-degree and out-degree, and average connectivity of Sink nodes|New|
|Structure|Child Nodes of Source Nodes|The average number of child nodes of all Source nodes|New|
|Structure|Parent Nodes of Sink Nodes|The average number of parent nodes of all Sink nodes|New|
|Structure|Eccentricity of Source Nodes|The average eccentricity of Source nodes in the graph|New|
|Structure|Number of Source Nodes Owned by Sink Nodes|The maximum number of Source nodes owned by Sink nodes and the minimum number of Source nodes owned by Sink nodes in the graph|New|
|Structure|Connected Components|The number of nodes, the number of edges, and the ratio of nodes and edges of the maximal strongly connected subgraph|New|
|Content|Name of Source Nodes|The name of Source nodes represented in vector form|[2]|
|Content|Name of Sink Nodes|The name of Sink nodes represented in vector form|[2]|
|Content|Name of Child Nodes of Source Nodes|The concatenated name of child nodes of Source nodes represented in vector form|New|
|Content|Name of Child Nodes of Sink Nodes|The concatenated name of child nodes of Sink nodes represented in vector form|New|
|Content|Position of Source Nodes|The position and length of Source nodes and their child nodes in the code|[3]|
|Content|Position of Sink Nodes|The position and length of Sink nodes and their child nodes in the code|[3]|
|Content|Type of Source Nodes|Source nodes that read local caches are marked as 0, and other Source nodes are marked as 1|New|
|Content|Type of Sink Nodes|Sink nodes that write to local storage are marked as 0, and Sink nodes that transmit data over the network are marked as 1|New|

[1] Iqbal, Umar, et al. "Adgraph: A graph-based approach to ad and tracker blocking." 2020 IEEE Symposium on security and privacy (SP). IEEE, 2020.

[2] Iqbal, Umar, Steven Englehardt, and Zubair Shafiq. "Fingerprinting the fingerprinters: Learning to detect browser fingerprinting behaviors." 2021 IEEE Symposium on Security and Privacy (SP). IEEE, 2021.

[3] Su, Junhua, and Alexandros Kapravelos. "Automatic discovery of emerging browser fingerprinting techniques." Proceedings of the ACM Web Conference 2023. 2023.