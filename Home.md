### About
Stream tweets which mention COVID19 related terms and have their user location non-empty, and analyse the sentiment per area.

### The team
The team consists of:
* Ioannis Pavlopoulos
* Ioannis Panagiotakis
* Ilias Tsoumas
* Ion Androutsopoulos

### Next steps
1. Deploy to a server to start saving the tweets.
2. Start annotation for sentiment (+/-) and emotions (anger, anticipation, disgust, fear, joy, sadness, surprise, trust).
3. Set up a site to show live a map with sentiments/emotions over time.
4. Improve the sentiment classifier (now using [vader](https://github.com/cjhutto/vaderSentiment)) or employ an emotions classifier (e.g., [a lexicon based](http://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm)) 

### Deliverables
* D1: COVID19-specific sentiment/emotions classifier for english and greek tweets.
* D2: Site to monitor the sentiment/emotions per area across time.

### Milestones
* M1: Start saving all the COVID19-related tweets [expected by April 15].
* M2: Complete an annotation task of 2K tweets about COVID19 (1K per language).
* M3: Assess several sentiment/emotions classifiers.
* M4: Build new systems that will outperform the baselines in both languages.