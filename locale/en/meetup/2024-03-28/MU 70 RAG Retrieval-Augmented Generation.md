---
schema_version: 1
uid: 01M02JG1VRRDR6AZSFV47R8CAM
titre: MU 70 RAG Retrieval-Augmented Generation
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- intelligence-artificielle
- rag
- llm
- meetup
resume: 'Introduction to RAG presented at the meetup: principle of document retrieval prior to generation.'
niveau: debutant
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-03-28
date_modification: 2024-04-03
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VR8NC6TJSM57P3JXRY
empreinte_source: 9ae8e8e2bb4e86286cce94e98cc1ad5b
---
RAG, or Retrieval-Augmented Generation, is a technique in the field of artificial intelligence, particularly in natural language processing (NLP), that combines information retrieval methods with text generation models to improve the quality and relevance of responses provided by question-answering systems or chatbots.

The idea behind RAG is relatively simple but powerful. Instead of generating a response to a question directly from a pre-trained language model, RAG begins by searching through a large corpus of texts (such as Wikipedia or a specific set of documents) to find the most relevant passages related to the question asked. These passages are then used as additional context by the generation model to produce a more accurate, detailed, and informed response.

The RAG process can be divided into two main stages:

1. **Information Retrieval (Retrieval)**: At this stage, the model uses a question or prompt as a query to search through a document database and retrieve the most relevant text fragments. This retrieval is typically performed using semantic search models that can understand the meaning of the question and find meaningful matches within the documents.

2. **Text Generation (Generation)**: The retrieved passages from the first stage are then used as a form of enhancement or context for a text generation model. This model, often based on architectures like Transformer, generates a response by considering both the original question and the specific information extracted from the retrieved documents.

The RAG approach enables the creation of dialogue and question-answering systems that are not only capable of generating coherent and grammatically correct responses but are also well-informed and contextually appropriate. This makes the responses more precise and useful, especially for questions requiring specific expertise or detailed knowledge.

RAG represents a significant advancement in the field of conversational AI, as it effectively combines natural language understanding capabilities with access to a vast amount of information, paving the way for more sophisticated and performant applications.