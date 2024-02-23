All the worker files can be found at `src/worker/` folder.

----
## Video Worker
This is a test worker that begins a `Rabbit MQ` queue, video operator is ran on the file and the output vector is stored in `elasticsearch`

### Getting the worker running
1. Modify the `docker-compose.yml` file to link the correct Dockerfile in `api` container
```yml
  api:
    container_name: feluda_api
    build:
      context: ./src/worker
      dockerfile: Dockerfile.test_worker
      target: debug
```
2. Start the docker container
```sh
docker-compose up
```
3. Exec into the feluda_api container and install relevant python libraries
```sh
docker exec -it feluda_api /bin/sh
```
Install libraries
```cd
pip install PyYAML dacite numpy elasticsearch pika opencv-python-headless scipy
pip install torch==2.2.0+cpu torchvision==0.17.0+cpu --find-links https://download.pytorch.org/whl/torch_stable.html
```
4. Run the worker 
First run the `worker/test_worker.py` file. Make sure you are in the `/app` folder in the docker container. 
```sh
python -m worker.test_worker
```
Keep the worker running and in a new termainl run the `test_writer` file, that sends media files to the worker
```sh
python -m worker.test_writer
```
