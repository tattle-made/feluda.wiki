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
cd feluda/
```

## Step 2 - Setting up Environment Variables
* Create a new file called `development.env` in the `src` folder.
* Copy the contents from `/src/.env-template` into the `development.env` file
* Replace the value of `MQ_USERNAME` with the value of `RABBITMQ_DEFAULT_USER` and `MQ_PASSWORD` with the value of `RABBITMQ_DEFAULT_PASS` from `docker-compose.yml`.
* The `development.env` file should look like this now.
```env
MQ_USERNAME=admin
MQ_PASSWORD=Admin123
MQ_HOST=rabbitmq
AWS_ACCESS_KEY_ID=XXXXXX
AWS_SECRET_ACCESS_KEY=XXXXXX
AWS_BUCKET=XXXXX
S3_CREDENTIALS_PATH = XXXXX/XXXXX
GOOGLE_APPLICATION_CREDENTIALS="credentials.json"
ES_HOST=es
ES_USERNAME=XXXXX
ES_PASSWORD=XXXXX
ES_IMG_INDEX=imgsearch
ES_TXT_INDEX=txtsearch
ES_VID_INDEX=vidsearch
``` 

## Step 3 - Building the Docker Containers
* The next step is to build the `Docker Containers`. Run the following command to bring up the docker containers.
```sh
docker-compose up
```
> [!TIP]
> To just bring up the <u>relevant</u> docker containers, you can also run `docker-compose up queue store api`

* Now to install the operators and see Feluda in action, we have to exec into the `feluda_api` docker container. 
```sh
docker exec -it feluda_api /bin/zsh
```





