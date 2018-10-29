https://discuss.elastic.co/t/word-cloud-from-elasticsearch-api/94099

Do one of the following:
* Represent the hits of a query with a wordcloud of 25-50 informative words. The wordcloud should somehow summarise what the collection has to say about the query. You may think of these words as words that you could add to the query in order to improve recall (blind relevance feedback/query expansion).
* Represent each document with a word-cloud.

## What did we do and why

We used a python wordcloud package to create a wordcloud from the most common words in the result of the queries excluding a few common words. This package provided a  fast and easy way to create a wordcloud and gave us time to focus on finishing the product.

## Evaluation