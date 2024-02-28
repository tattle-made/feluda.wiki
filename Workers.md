All the worker files can be found at `src/worker/` folder.

----
## Video Worker
This is a test worker that begins a `Rabbit MQ` queue, video operator is ran on the file and the output vector is stored in `elasticsearch`

### Getting the worker running
1. Modify the `docker-compose.yml` file to include a container for the `worker`.
```yml
  worker:
    container_name: feluda_worker
    build:
      context: ./src
      dockerfile: worker/vidvec/Dockerfile.test_video_worker
      target: debug
    volumes:
      - ./src:/app
    env_file: ./src/development.env
    ports:
      - 7000:7000
      - 5678:5678
    command: tail -f /dev/null
    depends_on:
      store:
        condition: service_started
      queue:
        condition: service_started
```
2. Start the docker container
```sh
docker-compose up
```
3. Exec into the feluda_api container and install relevant python libraries
```sh
docker exec -it feluda_api /bin/sh
```
4. Run the worker 
First run the `worker/test_worker.py` file. Make sure you are in the `/app` folder in the docker container. 
```sh
python -m worker.vidvec.test_video_worker
```
Keep the worker running and in a new termainl run the `test_writer` file, that sends media files to the worker
```sh
python -m worker.vidvec.test_video_writer
```

### Manual Dev Testing of RabbitMQ Disconnecting
- To test if the worker and try reconnecting to RabbitMQ when MQ crashes, follow the below steps
Separately bring up the docker containers 
```sh
docker-compose up -d store
docker-compose up -d queue
docker-compose up -d worker
```
Bring down the `queue` docker container to stop RabbitMQ
```sh
docker-compose up -d --scale queue=0
```
Check the worker logs, it will show an disconnection error and try reconnecting.

To bring the `queue` docker container back up
```sh
docker-compose up -d --scale queue=0
```
Now the worker should start working and it will re-queue the media files
