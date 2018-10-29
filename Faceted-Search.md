## What did we do and why
For faceted search we used the categories in which the questions are divided. This was the only discriminating factor between questions. First the user searches for a query and the program returns a list of categories of which the user can choose one. The program uses that input to search again, while filtering out all other documents.

## What worked and what didn't
The categories are saved as numbers and not as words, which means that the program has to translate the category numbers into words the user can understand. This did work, but required a lot of hard coding.


## Evaluation

If there was more time, we would have made the result page dynamic and interactive, using jquery. Than the categories could have been displayed on the webpage and be clickable to filter the result on the go.

![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/facetted-search-a.png)
![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/facetted-search-b.png)