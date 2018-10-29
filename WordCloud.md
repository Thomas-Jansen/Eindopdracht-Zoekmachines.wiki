# Wordcloud

## What did we do and why

We used a python wordcloud package to create a wordcloud from the most common words in the result of the queries excluding a few common words. This package provided a  fast and easy way to create a wordcloud and gave us time to focus on finishing the product.

## Evaluation

Our wordcloud is a nice collection of related words found in the results of a query but these are not the most relevant words for the user. In the future we would filter more of the common words out of the wordcloud and make full use of the elasticsearch "significant text aggregation" functionality to create a more usefull wordcloud.

![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/simple-search-b.png)