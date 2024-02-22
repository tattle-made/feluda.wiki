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

## Step 4 - Installing Packages for Operators.
* After entering the `feluda_api` container, the next step is to install python libraries for the operators you want to see in action. 
* Each operator has to be <u>installed separately</u>.
* Let's say you wish to install the `image vec` and `video vec` operator. 
```sh
cd core/operators
pip install -r image_vec_rep_resnet_requirements.txt 
pip install -r vid_vec_rep_resnet_requirements.txt
```
* This will install all the required python libraries for each needed operator.
* To update the packages, see detailed documentation for it [below](https://github.com/tattle-made/feluda/wiki/Setup-Feluda-Locally#updating-pacakges).


## Updating Pacakges
 





