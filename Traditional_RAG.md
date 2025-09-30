RAG
Retrieval-Augmented Generation (RAG) is the process of optimizing the output of a large language
model, so it references an authoritative knowledge base outside of its training data sources before
generating a response. Large Language Models (LLMs) are trained on vast volumes of data and use

Data parsing
how do you read the unstructured data and structured data that is present inside the documents and how do you chunk this data.

Embedding model
convert the text to vectors. Then we can apply algorithms like similarity search. We can use different embedding models(gemini,openai)

Data----> Parsing----> Embeddings----> (vector DB)
this vector DB is called as knowledge base.

User Query ----> converted to vector embedding----> parse to Knowledge base----> Do Searches like (similarity search)---> get the information from knowledge base ---> send to LLM
Context + prompt => given as instruction to LLM ----> Answer
