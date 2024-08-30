# Overview
## Goal
Feluda does a good job of encapsulating Machine Learning and DSP tools. We want to define a spec that researchers can take and implement to integrate with Feluda. This entails describing data formats of the input that they must forward to Feluda and the result they should expect from Feluda.

In the past we have done so for Operators that work on a single file at a time. Though relatively undocumented, we have had some success with standardizing it for all supported media types. Now as we build a new class of Operators that are used to process a collection of files, we should document it with more rigour, to enable use of the clustering features across Tattle projects and also by independent researchers doing similar work. 

## Intended Workflow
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
- Every operator should have a test for the first 2
- **Spec** : Document the input and output data structure for a clustering operator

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

# Clustering Worker
A worker is used to deploy operators at scale. It brings all the other component's of Feluda like Queue, Store etc together.

## Overview of What should happen.
- A worker will first receive all the files from the client. The files received will have some information like `id`, `url`, `media type` for each file. The input of the worker is documented below
- Once, the worker receives the file, it will have 2 different workflows to handle audio and video files, and will do the following:
  - Step 1 - what we will now have is a collection of `dict` for `n` number of videos and audios.
  - Step 2 - First the media file will be downloaded from the `url`. (using Media Factory functions for audio and video respectively)
  - Step 3 - Next, the embedding's for that media file will be extracted from the respective embedding operators (CLIP for video and CLAP for audio)  
  - Step 4 - Clustering operator will be run on the embedding's
  - Step 5 - t-SNE reduction operator will be run on the embedding's
  - Step 6 - the output of the clustering and reduction will be sent back to the client. 

## Detailed breakdown of steps with input and output

### Step 1 - sending files to w


- input - will be a json` file which will contain information for all media files. 