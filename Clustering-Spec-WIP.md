# Overview

```mermaid
sequenceDiagram
    Client->>EmbeddingOperator: file_1
    EmbeddingOperator->>Client: embedding_1
    Client->>EmbeddingOperator: file_2
    EmbeddingOperator->>Client: embedding_2
    Client->>EmbeddingOperator: file_3
    EmbeddingOperator->>Client: embedding_3
    Client->>ClusteringOperator: embeddings
    ClusteringOperator->>Client: clusters
```

Client could be a Feluda Worker or any other entity using and orchestrating Feluda operators. 

## Acceptance Criteria 
- Run using file on disk for experimentation and debugging
- Run using file on s3 when in cloud

## Questions For Aatman 
1. lets separate embedding generation and storage from clustering
	1. embeddings are reusable and can be generated sequential
	2. might reduce the memory consumption and operational requirement for a clustering operator
2. all our Clustering is embedding based, lets namespace it as cluster_embedding_*

## Separation of Concerns
Proposed Responsibilities
```
worker
	read file one line at a time
		get embeddings from db
	run operator(embeddings)
	store result in a file (local and s3)
operator(embeddings):: 
	return [{label_1: [post_a, post_b, post_c ...]}]
	and raw_output by a function
``` 
