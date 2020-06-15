# Welcome to the sentiment-analysis-tweets wiki!

In this wiki I outline the successes, problems, questions I have while developing this project.

## General Description of the Project
I aim to use the Twython Twitter API to retrieve tweets posted in relation to specific companies in the world (e.g., Amazon, Google, Tesla, Apple, Unilever etc.) that contain the keyword 'coronavirus'.

## Data Retrieving
The Twython Streamer is running nicely.

TO DO:
* How should I organize the tweets from different companies? (Each company gets a file or should I put all in the same file and get for each company a specific number of tweets)
* Get data only with hashtag, and emoticon?

## Data Preprocessing
First version of the preprocessing script is uploaded and it makes use of the modules regex, spacy.

TO DO:
1. Process punctuation
* !! -> interjection
* ?? -> questionmark
* ... -> elipsis

2. Process hashtag


## Data Labeling:
1.	What sentiment do I label? The general valence of the tweet or the valence of the opinion of the user?

TO DO:
* come up with a pattern for data labeling
* look into a corpora for lists of positive and negative words
    > Count Vector:

    > NLTK: http://www.nltk.org/_modules/nltk/corpus/reader/sentiwordnet.html
    > MPQA Subjectivity Lexicon: http://sentiment.christopherpotts.net/lexicons.html#resources
