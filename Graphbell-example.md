## graphbell example

Below a toy example is shown where GraphCASE is used to map a simple graph into a 2-dimensionan representation including information from the local neighbourhood, nodes labels and edge labels. The graph on the right show a directed graph consisting of two cliques (fully connected) of size 10 connected via a path of size 10. the nodes have two labels (refer to table for details) and the egdes have one weight label. The edge color indicates the edge weight.  

The plot on the right shows the convertion of the graph into a 2 dimensional embedding. Dimension 1 is plotted on the x-axis and dimension 2 is plotted on the y-axis. The color coding of the points is equal to the color coding of the nodes in the left graph. Note that the embeding of the nodes on the path are in the upper right corner and the nodes of the cliques are in the lower left corner. This matches with our intuition as the neighbourhood of the clique nodes can be considered the opposite of the neighbourhood of the path nodes. Additionally, the representation of the clique nodes are close to each other but do slightly differ. This difference reflects the difference in node labels. 


<table style="width:100%">
  <tr>
    <th><img src="https://github.com/tonyPo/GraphCase/blob/feature/experiments/graphbell.png?raw=true" alt="Graph bell" width="350"/></th>
    <th><img src="https://github.com/tonyPo/GraphCase/blob/feature/experiments/embed_graphbell.png?raw=true" alt="Graph bell embedding" width="350"/></th>
  </tr><tr>
    <th>Graph bell</th><th>2-dim embedding of graph bell</th>
  </tr>
</table>

| Node id | label1 | label2 | in_degree | out_degree | embed1    | embed2    |
|---------|--------|--------|-----------|------------|-----------|-----------|
| 0       | 0.5    | 1      | 9         | 9          | -0.970663 | -0.231435 |
| 1       | 0.75   | 0      | 9         | 9          | -0.483411 | -0.950652 |
| 2       | 0.5    | 1      | 9         | 9          | -0.970663 | -0.231435 |
| 3       | 0.75   | 0      | 9         | 9          | -0.483411 | -0.950652 |
| 4       | 0.5    | 1      | 9         | 9          | -0.970663 | -0.231435 |
| 5       | 0.75   | 0      | 9         | 9          | -0.483411 | -0.950652 |
| 6       | 0.5    | 1      | 9         | 9          | -0.970663 | -0.231435 |
| 7       | 0.75   | 0      | 9         | 9          | -0.483411 | -0.950652 |
| 8       | 0.5    | 1      | 9         | 9          | -0.970663 | -0.231435 |
| 9       | 0.75   | 0      | 9         | 10         | -0.41521  | -0.692267 |
| 10      | 0.25   | 0.5    | 1         | 1          | 0.855261  | 0.947554  |
| 11      | 0.25   | 0.5    | 1         | 1          | 0.931877  | 0.971912  |
| 12      | 0.25   | 0.5    | 1         | 1          | 0.931877  | 0.971912  |
| 13      | 0.25   | 0.5    | 1         | 1          | 0.931877  | 0.971912  |
| 14      | 0.25   | 0.5    | 1         | 1          | 0.931876  | 0.971911  |
| 15      | 0.25   | 0.5    | 2         | 0          | 0.931845  | 0.971898  |
| 16      | 0.25   | 0.5    | 1         | 1          | 0.931876  | 0.971911  |
| 17      | 0.25   | 0.5    | 1         | 1          | 0.931877  | 0.971912  |
| 18      | 0.25   | 0.5    | 1         | 1          | 0.931877  | 0.971912  |
| 19      | 0.25   | 0.5    | 1         | 1          | 0.931877  | 0.971912  |
| 20      | 0.25   | 0.5    | 1         | 1          | 0.855261  | 0.947554  |
| 21      | 0.75   | 0      | 9         | 10         | -0.41521  | -0.692267 |
| 22      | 0.5    | 1      | 9         | 9          | -0.649429 | -0.208938 |
| 23      | 0.75   | 0      | 9         | 9          | -0.134379 | -0.941366 |
| 24      | 0.5    | 1      | 9         | 9          | -0.649429 | -0.208938 |
| 25      | 0.75   | 0      | 9         | 9          | -0.134379 | -0.941366 |
| 26      | 0.5    | 1      | 9         | 9          | -0.649429 | -0.208938 |
| 27      | 0.75   | 0      | 9         | 9          | -0.134379 | -0.941366 |
| 28      | 0.5    | 1      | 9         | 9          | -0.649429 | -0.208938 |
| 29      | 0.75   | 0      | 9         | 9          | -0.134379 | -0.941366 |
| 30      | 0.5    | 1      | 9         | 9          | -0.649429 | -0.208938 |

### reproduce example
This results can be reproduced by running the "/experiments/graph_bell_analysis.py" file.

