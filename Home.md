# GSoC'19: Social Street Smart (final report)
Gitlab Link: [AOSSIE: Social street Smart](https://gitlab.com/aossie/social-street-smart)

***

## Motive for Project 
With the advent of Internet, the problems faced by the people have also grown. These include abusive languages, fake news articles, click-baits, malicious websites and security attacks. Fake news has become increasingly prevalent over the last few years. Fake news's adverse effect can be seen more and more as people’s reach to social media and to the internet is been increasing. Fake news is not only creating communal hatred but also, polarizing general elections. 
Click-bait waste a lot of productive time of people. These headlines are written in a very catchy manner such that people are tempted to click these links and they don’t contain any relevant information, hence making it necessary to warn a user about click-bait. _The aim of this project is to develop a Chrome Extension to make Internet a safer and more productive service for the users._

## Developer Manual
### Tech Stacks and skills used
* JavaScript, Chrome Extension Development(Node.js, Gulp packages, WebD)
* Python, Flask REST API, PostgreSQL Database, Flask-SQLAlchemy
* Good Hand on experience with Machine Learning and Natural Language Processing: NN, RNN, SVM, feature engineering, text processing, text similarity, Word and sentence Embeddings, etc.
* familiar with AWS instance and how to host API on it and universal port forwarding.

### Process flow Diagram
![image](/home/ad/Downloads/gsoc19.png)

### Modules
Divided into two parts:
1. **Frontend/ Chrome extension part**: Regular struct like all other chrome extensions. content scripts `facebook.js`, `twitter.js`, `newsWeb.js`, scraps news post and send it to server-side for its verification.
2. **Backend/ Server-side**:  
    *` Fake News/ML`: consist of all py script to test- processing, generate embedding, generate hand feature and model weight.
    * `Fake News/News_Scrapper`: scripts to scrap news and authentic news from two websites on a regular interval with help of News-please API.
    * `Fake News/ DB`: contain Postgres DB table definition to store news.
    * `Fake News/ Cache`: definition of Cache table to store the result from various source so that we don't need to call ML model always for the same post.
    * `Fake News/ application.py`: main Flask APP which handles post request, Scheduled scrapping of news, etc.
    * `Fake News/ API_manager.py` : app manager to handle DB migration and hosting. 


   

