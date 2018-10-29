Let 2 persons assess the relevancy of the top 10 documents for 5 different queries. Compute Cohen's kappa. Determine the average precision at 10 for your system based on these 5 queries, and the two relevance assesments. Also plot the P@10 (for both judges) for each query, showing differences in hard and easy queries.
Describe clearly how you solved differences in judgements. 
Create your queries in the following format:
<topic number="6"  >
    <query>kcs</query>
    <description>Find information on the Kansas City Southern railroad.
    </description>

</topic>

<topic number="16"  >
    <query>arizona game and fish</query>
    <description>I'm looking for information about fishing and hunting
    in Arizona.
    </description>
</topic>
So, both provide the actual query, and a description of the information need that was behind the query. 
Give a small set of clear guidelines for judging the results, and let your judges follow these guidelines. 
It is far more interesting to have difficult queries (both for the search engine and for the judges) than to have queries on which all ten retrieved documents are relevant. So, try to create a good list of information needs. 
Change the ranking of your system, compute the average precision at 10 using your 5 queries, compare the results to your old system, and EXPLAIN what is going on.

## General

The final product is sadly rushed and has quite some room for improvement. Given more time (By starting sooner) we would have created a more user friendly UI with room to fully implement an advanced search and show a fully interactive wordcloud. The product provides a basic implementation of a search engine based in a terminal. 

## Kappa

![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/kappa.png)
![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/kappa-excel.png)

## Queries

```
<topic number="1"  >
    <query>kaas</query>
    <description>Find question about cheese.
    </description>

</topic>

<topic number="2"  >
    <query>voetbal</query>
    <description>Find question about soccer
    </description>

</topic>

<topic number="3"  >
    <query>computer</query>
    <description>Find question about computers
    </description>

</topic>

<topic number="4"  >
    <query>konijn</query>
    <description>Find question about rabbits
    </description>

</topic>

<topic number="5"  >
    <query>banaan</query>
    <description>Find question about bananas
    </description>

</topic>
```