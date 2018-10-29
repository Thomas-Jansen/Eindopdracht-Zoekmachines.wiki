The basic search engine we know and love from google

## What did we do and why

We eventually chose to work with the cloud implementation of elasticsearch. This was usefull for our group because using the cloud meant that all members of the group could work without having to install elasticsearch on their own machine. In doing this we had to retrieve the data from the cloud and perform a search within the textfields using elasticsearch. After having done that we return the results as hyperlinks to the user, taking them to the right webpage. 

## What worked and what didnt

At first we tried to run elasticsearch locally at one of the computers but a combination of issues with uploading data to this local instance of elasticsearch and issues with the fact that we could essentially only work on the computer with the local instance made us switch to the cloud version. 

When using the cloud we have not been able to find an API call which would allow for us to do a call from javascript, limiting us in the foundations and appearance of our SERP. It now looks rather sad. But we feel that the work has been done. Due to our lack of javascript we have chosen to ask for the user input in the terminal, which works very well. 

## Evaluation

Had we used JavaScript as main programming language we would have been able to achieve a SERP looking more like those we are used to. Having not done this, we have to ask for the user input in a different way than a search bar on a webpage. But despite these faults we have been able to produce a Search Engine capable of advanced search in a database of webpages. 

![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/simple-search-a.png)
![alt text](https://github.com/Thomas-Jansen/Eindopdracht-Zoekmachines/blob/master/screenshots/simple-search-b.png)