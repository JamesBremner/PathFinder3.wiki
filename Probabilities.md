### Algorithm

IF A and B are independent events with probability PA and PB

Probability of A AND B both happening is PA * PB

Probability of A OR B OR both happening is PA + PB - PA * PB

<pre>
- Mark all nodes 'uncalculated'
- LOOP over nodes
    - IF node has outlinks but no inlinks
        - LOOP over all paths from node to end node
            - LOOP PN over nodes in path
                 - LOOP I over inlinks to PN
                     - IF source node on I  'uncalculated'
                         - BREAK out of PN loop
                     - SET IP(I) = I probability * source node probability
                 - ENDLOOP I 
                 - IF 0 inlinks
                     - SET PN probability = 1
                 - IF 1 inlinks
                     - SET PN probability = IP[0]
                 - IF 2 inlinks
                     - SET PN probability = IP[0] + IP[1] - IP[0] * IP[1]
                 - IF inlinks > 2
                     - ask user to refactor input
                     - STOP
                 - IF PN = end node
                     - OUTPUT end node probability
                     - STOP
</pre>

If a node has more then 2 inlinks, it can be refactored by adding intermediate nodes

e.g.

![image](https://user-images.githubusercontent.com/2046227/199071096-a5b82db0-af98-4fcc-a7c2-28a43c7d6021.png)


          


