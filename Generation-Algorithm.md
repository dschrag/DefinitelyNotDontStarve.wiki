The world generation algorithm is similar to a BFS type search. Starting with a seed node, it marks all reachable empty nodes for growth. On growth, a node opens doors to whichever nodes have doors in its direction then randomly decides to open more doors as well. Then the process repeats. 

This process is carried out in the main level blueprint given a root node and general size limitations. 

