# Natural Language Processing, CSCE-4290/5290

							      Team Members:   Naga Srija Guntupalli
									      Pratyusha Daroor
									      Likitha Chamakura
									      Sowrab Sahini
# Questions

## 1)Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.

Stop words are commonly used in a language. Stop words commonly are “a”, “the”, “is”, “are”, etc. Stop words are commonly used in text mining and Natural Language Processing to eliminate any commonly used words. Stop words are used to eliminate unimportant words, thereby focusing on the important words. 
•	Stopwords aren’t necessary as they do not help in finding the real context or meaning of the sentence. Also, these words can be removed without any negative impact on the final output.
•	Removing stopwords can help in improving the performance as there are fewer and only meaningful words left. Thus, it could increase classification accuracy.

## 2) Based on high-frequency words what information you can extract from the graph?

High-frequency words are the words or tokens which appear most often in a text. The information we can extract from the graph by high-frequency words and using python is we can visualize the graph which words or tokens have appeared most in the graph. By this, we can visualize the words that had appeared the most and the least from the graph. Graphs help in scanning and comparing frequencies with a single pictorial interpretation of the entire distribution of the variable.

## 3)	Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?

Yes, we can provide different visualization for frequency distribution. With the help of histograms, bar graphs, charts, we can visualize frequency distribution. In Histograms we can visualize a frequency distribution of one category, it helps in identifying its value in each time interval.

## Code
`import urllib.request`
`from bs4 import BeautifulSoup`
`import nltk`
`nltk.download('stopwords')`
`from nltk.corpus import stopwords`
`import matplotlib.pyplot as plt`

`#urllib library used to read SpaceX wikipedia page`

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`
`html =  response.read()`

`#Beautiful Soup used to parse raw html data`
`soup = BeautifulSoup(html, "html5lib")`
`text = soup.get_text(strip = True)`
`tokens = [t for t in text.split()]`
`clean_tokens = tokens[:]`

`#NLTKs Frequency Distribution to count the word frequency`
`frequency = nltk.FreqDist(tokens)`
`keys =[]`
`values = []`

`for key,val in frequency.items():`
    `#Printing Values where frequency is greater than 5`
    `if val>5:`
        `print(str(key) + ':' +str(val))`
        `keys.append(key)`
        `values.append(val)`
    `else:`
        `tokens.remove(key)`

`#Plotting of graph without removing stopwords`
`frequency.plot(20,cumulative= False)`

`#After removal of stop words`
`for token in tokens:`
    `#Removing Tokens which contain digits`
    `if str(token).isdigit():`
        `clean_tokens.remove(token)`
    `#Removing stopwords in English langauge`
    `if token in stopwords.words('english'):`
        `clean_tokens.remove(token)`

`# Frequency calculation after removing stopwords`
`final = nltk.FreqDist(clean_tokens)`

`#Plotting first 10 high distribution words`
`final.plot(10,cumulative= False)`

`#Plotting Bar graph as form of frequency visualization`
`plt.bar(keys[0:10], values[0:10], color='green')`
`plt.show()`


## Before Removing Stop words     
![](https://github.com/nagasrija96/NLP-Assignment-1/blob/main/After%20Removing%20Stop%20words.png)

## After Removing Stop words
![](https://github.com/nagasrija96/NLP-Assignment-1/blob/main/Before%20removing%20Stop%20words.png)
        
## Visualization
![](https://github.com/nagasrija96/NLP-Assignment-1/blob/main/Visualization.png)


















