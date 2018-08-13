Welcome to the query-knowledge-base-with-domain-specific-documents wiki!


# Short name: 
Querying a knowledge base for documents.

# Short Description:
Use Watson NLU, python NLTK, and IBM DSX to query a Knowledge Base and obtain required answers to questions related to a domain-specific document. 

# Introduction:
This pattern is a continuation of an earlier pattern- [Build a Knowledge Base with Domain Specific Documents](https://github.com/IBM/build-knowledge-base-with-domain-specific-documents) it starts with building a knowledge graph from domain-specific documents with a requirement of finding facts. This composite code pattern aims to query a knowledge base and obtain the desired answer to document-specific questions. This code pattern uses Waston Studio, Watson NLU, and Node-Red to provide an end to end solution for a user who wants answers to questions related to a document.

# Author:

* [Neha Setia](https://www.linkedin.com/in/nehasetia/), [Shikha Maheshwari](https://www.linkedin.com/in/shikha-maheshwari-b2352921/), [Vishal Chahal](https://developer.ibm.com/code/advocates/vishal-chahal), [Manjula Hosurmath](https://developer.ibm.com/code/advocates/manjula-hosurmath).


# Code:

* https://github.com/IBM/query-knowledge-base-with-domain-specific-documents/


# Demo

# Video:

* https://www.youtube.com/watch?v=qMUDB7k8x3I&feature=youtu.be


# Overview:

This composite pattern uses a knowledge base, built from the [Build a Knowledge Base with Domain Specific Documents](https://github.com/IBM/build-knowledge-base-with-domain-specific-documents) out of domain-specific documents in order to query and obtain the desired answer to document-specific questions. It uses Waston Studio, Watson NLU, and Node-Red to provide an end to end solution for a user who wants answers to questions related to a document.

This composite pattern demonstrates a methodology to derive insights from the knowledge graph with IBM Cloud, Watson services, Python NLTK, Python package Mammoth and IBM Data Science experience using the below code pattern:

* [Build knowledge base with domain-specific documents](https://github.com/IBM/build-knowledge-base-with-domain-specific-documents)

# Flow:
The management of unstructured data is recognized as one of the major unsolved problems in the information technology (IT) industry, the main reason is that the tools and techniques that have proved so successful transforming structured data into business intelligence and actionable information don’t work when it comes to unstructured data.

* The unstructured data is brought into a 3-tuple of entity-relationship-entity
* A knowledge graph is built out of the obtained entities and relationship
* A question is entered by the user on the UI.
* The question asked by the user through the UI is sent to the notebook through the Node-Red. Node red helps in integrating the UI with a notebook. 
* The question gets queried and a suitable response is sent back.
* The user receives the answer on the UI. 


# Included components:

* [IBM Watson Studio](https://datascience.ibm.com/): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Cloud Object Storage](https://www.ibm.com/cloud/object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost-effective apps and services with high reliability and fast speed to market.

* [Watson Natural Language Understanding](https://www.ibm.com/watson/services/natural-language-understanding/): An IBM Cloud service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.


# Featured Technologies:

* [Data Science](https://medium.com/ibm-data-science-experience): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.

* [Natural Language Processing](https://researcher.watson.ibm.com/researcher/view_group.php?id=147): Application of computational techniques to the analysis and synthesis of natural language and speech.

# Blog 

Title: Querying the knowledge Base and get the Insights about data.

There are many tutorials and few Code patterns around building the domain-specific knowledge base from a set of documents. However, standalone Knowledge graph is of no use if we are not able to extract insights about the domain data.

We have long past that age when search keywords were just strings! Words have much richer meanings attached to them than just being a curated set of English alphabets. Take a case where you have quite a few documents regarding the history of a cancer patient and you need a specific answer to these particular questions like When was cancer diagnosed? What were the early symptoms of cancer? This Code Pattern discusses the strategy to query the knowledge graph with the question and find the right answer to it. Hence it is finding the intent of the question, get the right answer. This code pattern uses Waston Studio, Watson NLU, and Node-Red to provide an end to end solution for a user who wants answers to questions related to a document.  

The Entities and Relations are extracted using Watson NLU API along with augmented rules provided by the user This graph will represent the important entities as nodes and the relationship between these nodes as relation edges. It is also known as a knowledge graph. When the user poses a question the questions is first represented in the form of POS tags. Using chunking we extract the nouns as entities and the verbs as relations. Using fuzzy logic techniques the entities and relations obtained from the question are searched for in the knowledge graph table. 

For detailed Algorithm, Check the section `Detailed Algorithm` of the Documentation of the Code Pattern [`Query Knowledge-base with Domain Specific Documents`](https://github.com/IBM/query-knowledge-base-with-domain-specific-documents#6-detailed-algorithm). For the entire Code, check the Code Pattern [`Query Knowledge-base with Domain Specific Documents`](https://github.com/IBM/query-knowledge-base-with-domain-specific-documents)

