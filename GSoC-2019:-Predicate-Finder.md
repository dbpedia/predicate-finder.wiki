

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
The specified dataset of our project, LC-QuAD, contains 5000 questions, of which simple queries accounts for 18%.

# Implementation
Our predicate detecting system could be divided into the following sub-tasks:
* Entity linking: Execute entity linking to identify a topic entity in the question
and retrieve top-k candidate entities from DBpedia.
* Build candidate predicate sets: Employ a predicate detector to predict the potential DBpedia relations that could exist between the entities in the question and the answer entities.
* Predicate detection: Find the golden predicate(s) of given query from its corresponding candidate sets mentioned above.


## Timeline
[A detailed timeline updated over time](https://github.com/dbpedia/predicate-finder/wiki/Timeline)




