### Workflow

Generate a report listing total sales and total sentiment of products during campaign duration for each of the specified campaign. Besides, the sentiment score of each user is weighted by their influence.

### Pictorial workflow

The workflow in summary:
![alt-text] (RelationalTextGraphWorkflow-part1.png)

The detailed workflow to compute the TwitterRank. Notice that, before we conduct the actual Twitter Rank computation, there will be several steps for computing the Transit Matrix used by the TwitterRank algorithm.  
![alt-text] (RelationalTextGraphWorkflow-part2.png)