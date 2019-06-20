This page will be updated against actual conditions.

### Community Bonding Period (May 6th to May 26th)

* Have a meeting with mentors and understand the considerations.
* Introduce myself in Slack channel.
* Create GitHub repository.
* Set to work on Wiki page.

### Week1 (May 27th to June 2nd)

* Obtain pre-trained word embedding by using PyTorch-NLP package, including both FastText and GloVe. 
* Filter queries using the number of parameters in SPARQL template as a first attempt.
* Implement named entity recognition and entity linking step using queries obtained from the above part.
* Create a demo of data extracting, which is to find all the predicates of a given entity from DBpedia.
* Add .gitignore file and a script for dataset downloading.

### Week2 (June 3rd to June 9th)

* Complete the semantic part of query encoding step, which considers every query as a word sequence and obtain its embedding using a LSTM sequence.
* Obtain syntactic tree of queries using Stanford Core NLP.
* Distinguish wh-words in given query using a pre-defined dataset.
* Convert syntactic tree of every query into a word sequence representing its syntactic structure and obtain its embedding using a LSTM sequence.

### Week3

To be continued

* Implement a structure to obtain hierarchical feature embedding and answer type embedding, but the corresponding data fetching step has not completed yet.
* Complete a simple structure of MGNN, including training process and testing process. Input a query, the program could return a similarity between given query and a static predicate, for the SPARQL tool reports error sometimes.

### Week4 
* Complete the predicate part of MGNN and run the whole model.
* Have a basic first level evaluation of the entire system to establish a benchmark to improve upon in further weeks.

### Week5
* Include the ability to query and get the final result so that basic end-to-end evaluation is possible
* Obtain the features mentioned in 4.2.3 except “Question-Relation Embedding Similarity”.

### Week6

Label the training data used for joint inference step.

### Week7

Implement joint inference step described in 4.2.3 and evaluate the performance over simple queries in the datasets mentioned in 6.

### Week8

Adjust our model for the best performance.

### Week9

Complete the question decomposition module.

### Week10

Label the new training data obtained from complex queries.

### Week11

Run the system with all the queries and evaluate its performance using GERBIL.

### Week12

Sort out all the codes and documents.

