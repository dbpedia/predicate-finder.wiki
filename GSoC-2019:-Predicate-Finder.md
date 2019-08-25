

**Predicate Detection using Word Embeddings for Question Answering over Linked Data**\
**Student:** Yajing Bian\
**Mentors:** Ram G Athreya, Rricha Jalota, Ricardo Usbeck\
**Proposal:** [Predicate Finder](https://summerofcode.withgoogle.com/serve/5527864630312960/)

# Project Description
Question answering (QA) approaches allow users to query RDF datasets in natural language, which could be completed via three steps: identifying named entities, detecting predicates and generating SPARQL queries. Aiming on predicate detecting step, this project identifies the KB relations that queries in natural language refers to.

# Core Capabilities
The main task is building a mapping between natural language questions and knowledge base predicates. For instance, given a query ”What was the university of the rugby player who coached the Stanford rugby teams during 1906-1917?”, we could get results as "headcoach" and "university", for that mentioned query could be represented as following two triples:
* < 190617 Stanford rugby teams, headcoach, ?x >
* < ?x, university, ?ans >

## Available Scope
As one of the requirements of our project, this system could be adapted to both simple queries and complex queries. Give a illustration of these two kinds of queries:\
### Simple query
Queries can be answered using a SPARQL query with a single triple pattern. Such as ”What is the capital of France?”
### Complex query
queries involve multiple triples, or COUNT/ASK keywords, or both of them, which exhibit large syntactic and structural variations. Nested relational clauses are also common. Such as ”What was the university of the rugby player who coached the Stanford rugby teams during 1906-1917?”
## DataSet
The specified dataset of our project, [LC-QuAD](https://github.com/AskNowQA/LC-QuAD), contains 5000 questions, of which simple queries accounts for 18%.
Reference: Trivedi, Priyansh, et al. ”Lc-quad: A corpus for complex question answering over knowledge graphs.” International Semantic Web Conference. Springer, Cham, 2017.

# Implementation
Our predicate detecting system could be divided into the following sub-tasks:
1. **Entity linking**: Execute entity linking to identify a topic entity in the question
and retrieve top-k candidate entities from DBpedia.
2. **Build candidate predicate sets**: Employ a predicate detector to predict the potential DBpedia relations that could exist between the entities in the question and the answer entities.
3. **Predicate detection**: Find the golden predicate(s) of given query from its corresponding candidate sets mentioned above.
The main contribution of this work is to build a predicate detection model, which consists of building a mapping between natural language questions and knowledge base predicates. In addition, a baseline is available for comparison.

## Baseline
### Basic Idea
![baseline](https://github.com/dbpedia/predicate-finder/blob/master/baseline.png)
As shown in pic, the baseline process can be divided into following three steps:
+ **Entity linking**: Using existing entity linking tools.
+ **Build candidate predicate sets**: For each top-K candidate entity, we collect all predicates occurring in triples from DBpedia whose subject is given candidate entity. 
+ **Predicate detection**:\
[TAB]1. Remove predicate word(s) from given query, and calculate its 1-gram and 2-gram embedding simultaneously as query representation(QR).
[TAB]2. For a candidate predicate, its representation(PR) is composed of the word's embedding and its label's embedding. Calculate the similarity between PR and QR, which could be considered as the score S of that predicate.
[TAB]3. Multiply S and the idf score of predicate. Set this result as its final score.
[TAB]4. Find the predicate with highest final score if given query is simple. If not, decompose that query and categorize decomposable questions into two types: parallel and nested. When complex questions contain a nested relation clause, execute the sub-questions in order of syntactic dependency. For these sorted sub-questions, the answer of a former question will act as the topic entity of the next sub-question. Repeating the procedure 2, 3 until the predicates of all sub-questions are detected.
 
### How to Operate
`python baseline.py`
or
`python complex_baseline.py`
## Predicate Detection Model
### Basic Idea
![The workflow of the joint inference framework for question answering over linked data.](https://github.com/dbpedia/predicate-finder/blob/master/model.png)
+ Consult the entity linking and candidate predicate sets building steps in the chapter "baseline".
+ **Predicate detection**: 
Use a joint model to find a globally optimal entity-predicate assignment from local predictions. For a given entity-predicate pair, we extract the following features which are passed to the XGBoost ranker as input:
Question-Entity Similarity. We use the similarity score between the question and entity which returned by DBpedia Spotlight as a feature.
[TAB]1. Question-Predicate Similarity. We use the similarity score between the question and predicate which returned by the predicate detection module as a feature.
[TAB]2. Question-Relation Embedding Similarity. We use the similarity score between the question embedding and relation embedding as a feature. The question embeddings are trained by our MGNN model and the relation embeddings are pre-trained by TransE model.
* Question-Predicate Overlap Number. We use the number of word overlaps be- tween the question and DBpedia predicate name as a feature.
* Question-Predicate Jaro-Winkler Distance. We use the Jaro-Winkler distance between the words in question and the predicate name in DBpedia as a feature.
* Question-Predicted Answer Similarity. For each entity-predicate pair, we generate the corresponding query to retrieve the answers, and we use the semantics similarity score between the question and answer entity description as a feature.
![MGNN](https://github.com/dbpedia/predicate-finder/blob/master/mgnn.jpg)

# Tools and Technologies
## Language
* Python 3.7
* PyTorch
* SPARQL
## Tools
* Falcon
* DBpedia Spotlight


# Timeline
[A detailed timeline updated over time](https://github.com/dbpedia/predicate-finder/wiki/Timeline)




