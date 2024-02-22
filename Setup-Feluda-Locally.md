```python
docker-compose up queue store api
docker-exec -it feluda_api python server.py
docker-exec -it python -m unittest test_index_api_as_client.py
```
## Overview
<u>to be added</u>

## Prerequisites
- Python
- Docker
- git

## Step 1 - Cloning the Repository
First step is to clone the repo. 
```sh
git clone https://github.com/tattle-made/feluda.git
```

## Step 2 - Basic Setup
* Create a new file called `development.env` in the `src` folder.
* Copy the contenets from `/src/.env-template`
Set environment variables by replacing the credentials in `/src/api/.env-template` with your credentials. Rename the file to `development.env`.


