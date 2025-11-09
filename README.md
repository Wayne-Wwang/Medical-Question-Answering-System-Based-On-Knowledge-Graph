# Medical Question Answering System Based On Knowledge Graph

This project builds a **disease-centered medical knowledge graph** from scratch and implements an **automatic question-answering (QA) and analytics system** based on that graph.

------

## 1. Project Overview

Knowledge graphs are a popular research direction in **Natural Language Processing (NLP)** and have been widely applied across domains such as **education, healthcare, law, and finance**.

This project focuses on the **medical domain**, constructing a vertical, disease-centered medical knowledge graph using data from medical websites.
 The graph contains approximately **44,000 entities** and **300,000 relationships**, covering diseases, symptoms, drugs, foods, examinations, and other related information.
 Based on this graph, an **automated QA system** was built to provide interactive medical question answering.

The project consists of two major components:

1. Construction of a medical knowledge graph based on vertical medical websites
2. Development of an automatic question-answering system powered by the graph

------

## 2. Implementation Details

### 2.1 Knowledge Graph Construction

**Framework:**
 The project adopts a business-driven knowledge graph construction framework, including:

- Web data collection and preprocessing
- Dictionary-based text segmentation and entity recognition
- Relationship extraction
- Graph storage and querying using **Neo4j**

**Storage Scale:**

- Total entities: **~44,000**, covering 7 main categories:
   *Disease, Symptom, Drug, Food, Check (Medical Test), Department, Producer*
- Total relationships: **~300,000**, across 11 relation types such as
   *belongs_to, has_symptom, common_drug, recommend_drug, do_eat, no_eat, need_check,* etc.

**Attribute Types:**
 Each entity includes attributes such as name, description, cause, prevention, cure duration, treatment method, cure rate, and susceptible population.

------

### 2.2 Automatic Question Answering System

**Architecture:**
 The QA system uses a rule-based pipeline implemented in Python. It classifies question types, parses entities and relationships, and queries the Neo4j graph using **Cypher**.

**Main Components:**

- `question_classifier.py`: Determines the type of question (e.g., symptoms, causes, treatments)
- `question_parser.py`: Parses key entities and intent from user input
- `chatbot_graph.py`: Executes Cypher queries on the knowledge graph and returns answers

**Supported Question Types:**
 The system supports 18 question categories, such as:

- Disease symptoms
- Possible diseases for given symptoms
- Causes of diseases
- Complications
- Recommended or restricted foods
- Common or recommended drugs
- Required medical checks
- Prevention methods, treatment duration, cure probability, and susceptible populations

**Example:**
 User: “What are the symptoms of breast cancer?”
 System: “The symptoms of breast cancer include: breast lumps, nipple discharge, pain, liver enlargement, nipple retraction, etc.”

------

## 3. Results and Performance

- Constructed a **disease-centered medical knowledge graph** with ~44K entities and ~300K relations.
- Implemented a QA system capable of answering **18 types of medical questions**.
- The entire pipeline (data collection, graph building, QA system) was completed in about **3 days**:
  - Data collection and preprocessing: 1 day
  - Graph construction and database setup: 0.5 day
  - QA module development: 1.5 days
- The system can be deployed quickly using Neo4j and Python.
- Data is stored in `data/medical.json` and should not be used for commercial purposes.

------

## 4. Limitations and Future Work

- The system currently outputs long text for attributes such as disease causes and prevention.
   Future work could introduce **event extraction** to represent these attributes in structured form.
- Integrating neural-based QA models could further improve answer quality and flexibility.

------

## 5. Summary

This project demonstrates a **complete pipeline** for constructing and utilizing a domain-specific knowledge graph.
 It bridges **data engineering, NLP, and information retrieval**, providing a foundation for intelligent medical QA and data-driven health analytics.