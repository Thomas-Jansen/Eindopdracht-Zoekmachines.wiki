Let a user be able to search in several fields, also in several fields simulteanously. Queries like "return articles with a title about XXX and which are about YYY in the period ZZZ" should be possible.

## What did we do and why

In order to create a search engine we have had to clean the data set given. This had to be done to be able to work with the given data without having to go through them one by one. This is done in the cleanCsv.py file. Once this hase been done we upload the code using the script commented out underneath our main file. This puts our data into elastic cloud which we can then acces anywhere. After which we ensured the advanced search by caturing all the categories from the database. When the user chooses advanced search and chooses a category, we then limit the search to documents only in this category. If the user chooses two catergories we will search within the two. 

Afterwards we will be able to get the information out and manipulate it by using the search function from the elastic cloud API. We have chosen to make it based from the terminal as this allows the user more freedom in choosing the search options and also let's us run it from one script. This is done for all types of searches. 

## What worked and what didnt

We have been able to programme a workable SE, how ever the user input is done through the terminal as opposed to done through an HTML file, due to some restrictions. We propose this to be a priority, might we continue with this project. The advanced search was done by getting a list of categories from the database and then finding all that matched the chosen category. This worked very well for us, exept when some information is stored in correctly in the database or has not been given a category. Doing a search we would miss these articles. 

## Evaluation

We have found that the advanced search works in the means given to us by the database. However, we feel that it is possible to do a better advanced search when using the semantics in the question tekst fields. Though, our work does give the user the ability to specify in which field to look, getting better and more targeted results. 

![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/advanced-search-a.png)
![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/advanced-search-b.png)