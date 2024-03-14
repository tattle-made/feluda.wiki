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
WSGI_HOST=localhost
WSGI_DEBUG=True
``` 

## Step 3 - Building the Docker Containers
* The next step is to build the `Docker Containers`. Run the following command to bring up the docker containers.
```sh
docker-compose up
```
> [!TIP]
> To just bring up the <u>relevant</u> docker containers, you can also run `docker-compose up queue store api`
* To verify if every service is up, visit the following URLs:

elasticsearch: http://localhost:9200/

rabbitmq UI: http://localhost:15672/

* Now to install the operators and see Feluda in action, we have to exec into the `feluda_api` docker container. 
```sh
docker exec --user python -it feluda_api /bin/sh
```

## Step 4 - Installing Packages for Operators.
* After entering the `feluda_api` container, the next step is to install python libraries for the operators you want to see in action. 
* Each operator has to be <u>installed separately</u>.
* Let's say you wish to install the `image vec` and `video vec` operator. 
```sh
. ./venv/bin/activate
cd core/operators
pip install -r image_vec_rep_resnet_requirements.txt 
pip install -r vid_vec_rep_resnet_requirements.txt
pip install -r audio_vec_embedding_requirements.txt
```
* This will install all the required python libraries for each needed operator.
* To update the packages, see detailed documentation for it [below](https://github.com/tattle-made/feluda/wiki/Setup-Feluda-Locally#updating-pacakges).
### Running the Test for the Operator
* To properly check if the operator has been installed and working properly, you can run the test for the operator. 
```sh
cd core/operators
python -m unittest test_<operator>.py
```
* A detailed test documentation can be found [here](https://github.com/tattle-made/feluda/wiki/Test-and-Benchmark#operator-tests).

## Step 5 - Seeing Feluda in Action
* The best way to see the working of Feluda is by running `tests`.
* Lets run a test that indexes (stores) and searches for `media files`.
* Make sure you are inside the `feluda_api` docker container, and in the `src` folder i.e. the `/app` folder in docker.
```sh
# start the server
python server.py
# keep the server running and in a new terminal
python -m unittest tests.test_index_api_as_client
```
* You can verify that the server is running by opening: http://localhost:7000/
* This test will store (index) media files into Elasticsearch. Now we run the test to search for these files
```sh
# start the server (if not already done)
python server.py
# next in a new terminal
python -m unittest tests.test_search_api_as_client
```
-------
#### :computer: Feluda is now successfully running and setup locally for development.
-------
## Updating Pacakges
1. Update packages in `src/requirements.in` or operator specific requirements file: `src/core/operators/<operator>_requirements.in`.
2. Use `pip-compile` to generate `requirements.txt`.
3. Follow the steps below to generate `requirements.txt`

- Use a custom `tmp` directory to avoid memory issues.
- Do not use `--generate-hashes` flag for `pip-compile` since the cpu version of `pytorch` is being used from official repository as it is not available in `pypi`. `pip-compile` will manually generate the hash for the architecture specific file and the code will not be compatible with other architectures.
- If an operator defaults to a higher version than allowed by feluda core `requirements.txt`, manually edit the `<operator>_requirements.txt` to the compatible version. Then run `pip install`. If it runs without errors, the package version is valid for the operator. 

```sh
cd src/
pip install --upgrade pip-tools
TMPDIR=<temp_dir> pip-compile --verbose --emit-index-url --emit-find-links --find-links https://download.pytorch.org/whl/torch_stable.html requirements.in

# Updating operators
cd src/core/operators/
TMPDIR=<temp_dir> pip-compile --verbose --emit-index-url --emit-find-links <OPERATOR>_requirements.in
```
### Updating specific packages in `requirements.txt`
This is useful to update dependencies e.g. when using `pip-audit`
```sh
TMPDIR=<temp_dir> pip-compile --verbose --find-links https://download.pytorch.org/whl/torch_stable.html --upgrade-package <package>==<version> --upgrade-package <package>
```




