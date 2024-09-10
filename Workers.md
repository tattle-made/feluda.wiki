A worker is used to deploy operators at scale. All the worker files can be found at `src/worker/` folder.

# Video Worker
This is a test worker that begins a `Rabbit MQ` queue, video operator is ran on the file and the output vector is stored in `elasticsearch`

## Getting the worker running
1. Modify the `docker-compose.yml` file.
<details>
  <summary>(<i>click to expand</i>) Add container's for the <code>worker</code>, <code>postgres</code> and add the <code>venv</code> volume.</summary> 

```yml
  worker:
    container_name: feluda_worker
    build:
      context: ./src
      dockerfile: worker/vidvec/Dockerfile.video_worker
      target: production
      args:
        - "UID=${UID:-1000}"
        - "GID=${GID:-1000}"
    volumes:
      - ./src:/home/python/app/
      - venv:/home/python/app/venv/
    env_file: ./src/development.env
    command: tail -f /dev/null
    depends_on:
      store:
        condition: service_started
      queue:
        condition: service_started

  postgres:
    container_name: postgres
    image: postgres@sha256:49fd8c13fbd0eb92572df9884ca41882a036beac0f12e520274be85e7e7806e9 # postgres:16.2-alpine3.19
    volumes:
      - ./data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: "tattle"
      POSTGRES_PASSWORD: "tattle_pw"
      POSTGRES_DB: "tattle_db"
    ports:
      - "5432:5432"

  pgadmin:
    container_name: pgadmin
    image: dpage/pgadmin4@sha256:18cd5711fc9a7ed633a5c4b2b1a8f3e969d9262a94b8166c79fe0bba52697788 # dpage/pgadmin4:8.4
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@email.com
      PGADMIN_DEFAULT_PASSWORD: adminpassword
    ports:
      - "5050:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    depends_on:
      - postgres
    restart: always

volumes:
    pgadmin_data: {}
```

</details>

- For a pre-built ARM image, run the following command first and use the following docker compose file settings. Refer [this](https://github.com/tattle-made/feluda/wiki/Optimization#docker-multi-arch-builds)

<details>
    <summary><i>Run these commands to setup dockerfiles for ARM image.</i></summary>

```
$ docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```

- Modify the `worker` container inside the docker-compose like this

```yml
  worker:
    image: <built-arm-image>
    platform: linux/arm64
    container_name: feluda_worker
    volumes:
      - /usr/bin/qemu-aarch64-static:/usr/bin/qemu-aarch64-static
    env_file: ./src/development.env
    command: tail -f /dev/null
    depends_on:
      store:
        condition: service_started
      queue:
        condition: service_started
```

</details>

2. Start the docker container
```sh
docker-compose up store queue worker postgres pgadmin
```
3. Exec into the feluda_worker container and install relevant python libraries
```sh
docker exec --user python -it feluda_worker /bin/sh
```

> [!NOTE]  
> You can now run all the tests inside the worker, apart from those requiring `python server.py` and tests for other operators. Follow the instructions [listed here](https://github.com/tattle-made/feluda/wiki/Test-and-Benchmark).

4. Run the worker  
Make sure you are in the `/app` folder in the docker container. Then run the `worker/vidvec/video_worker.py` file using the following command :  
```sh
python -m worker.vidvec.video_worker
```
Keep the worker running and in a new terminal run the `video_payload_writer` script, that sends payload(containing the media urls) to the worker
```sh
python -m worker.vidvec.video_payload_writer
```

### Manual Dev Testing of RabbitMQ Disconnecting
- To test if the worker and try reconnecting to RabbitMQ when MQ crashes, follow the below steps. 

1. Bring up the docker containers individually. 
```sh
docker-compose up -d store
docker-compose up -d queue
docker-compose up -d worker
```

2. Run the worker
```sh
docker exec --user python -it feluda_worker /bin/sh
python -m worker.vidvec.video_worker
```

3. Run the writer
```sh
docker exec --user python -it feluda_worker /bin/sh
python -m worker.vidvec.video_payload_writer
```

4. The writer will add 15 messages to the queue, which the worker processing serially. While this processing is happening, you should bring down the `queue` container to stop RabbitMQ
```sh
docker-compose up -d --scale queue=0
```
Check the worker logs, it will show an disconnection error and try reconnecting.

5. To bring the `queue` docker container back up
```sh
docker-compose up -d --scale queue=1
```
Now the worker should reconnect to RabbitMQ and start consuming messages where it left off.

## Related Links for Video Worker

1. [Github actions](https://github.com/tattle-made/feluda/blob/main/.github/workflows/docker-push-vidvec-worker-staging.yml)
2. [Images on Dockerhub](https://hub.docker.com/r/tattletech/feluda-operator-vidvec/tags) 


# Audio Worker
This is a test worker that begins a Rabbit MQ queue, audio operator is ran on the file and the output vector is stored in `elasticsearch`
## Getting the worker running
1. Modify the `docker-compose.yml` file to include a container for the `worker`.

<details>
  <summary>(<i>click to expand</i>) Add container's for the <code>worker</code>, <code>postgres</code> and add the <code>venv</code> volume.</summary> 

```yml
  worker:
    container_name: feluda_worker
    build:
      context: ./src
      dockerfile: worker/audiovec/Dockerfile.audio_worker
      target: production
      args:
        - "UID=${UID:-1000}"
        - "GID=${GID:-1000}"
    volumes:
      - ./src:/home/python/app/
      - venv:/home/python/app/venv/
    env_file: ./src/development.env
    command: tail -f /dev/null
    depends_on:
      store:
        condition: service_started
      queue:
        condition: service_started

  postgres:
    container_name: postgres
    image: postgres@sha256:49fd8c13fbd0eb92572df9884ca41882a036beac0f12e520274be85e7e7806e9 # postgres:16.2-alpine3.19
    volumes:
      - ./data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: "tattle"
      POSTGRES_PASSWORD: "tattle_pw"
      POSTGRES_DB: "tattle_db"
    ports:
      - "5432:5432"

  pgadmin:
    container_name: pgadmin
    image: dpage/pgadmin4@sha256:18cd5711fc9a7ed633a5c4b2b1a8f3e969d9262a94b8166c79fe0bba52697788 # dpage/pgadmin4:8.4
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@email.com
      PGADMIN_DEFAULT_PASSWORD: adminpassword
    ports:
      - "5050:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
    depends_on:
      - postgres
    restart: always

volumes:
    pgadmin_data: {}
```

</details>

2. Start the docker container
```sh
docker-compose up store queue worker postgres pgadmin
```
3. Exec into the feluda_worker container and install relevant python libraries
```sh
docker exec --user python -it feluda_worker /bin/sh
```

> [!NOTE]  
> You can now run all the tests inside the worker, apart from those requiring `python server.py` and tests for other operators. Follow the instructions [listed here](https://github.com/tattle-made/feluda/wiki/Test-and-Benchmark).

4. Run the worker  
Make sure you are in the `/app` folder in the docker container. Then run the `worker/audiovec/audio_worker.py` file using the following command :  
```sh
python -m worker.audiovec.audio_worker
```
5. Keep the worker running and in a new terminal run the `audio_payload_writer` script, that sends payload(containing the media urls) to the worker
```sh
python -m worker.audiovec.audio_payload_writer
```
### Manual Dev Testing of RabbitMQ Disconnecting
Follow similar steps as the `Video Wokrer` listed [here](https://github.com/tattle-made/feluda/wiki/Workers#manual-dev-testing-of-rabbitmq-disconnecting)

# Media Worker
This is a common worker for video and audio both. This worker can be expanded in the future to support multiple media files

1. Modify the `docker-compose.yml` file as described in the [Video Worker](https://github.com/tattle-made/feluda/wiki/Workers#video-worker) section to include a container for the `worker` and add the `venv` volume. Make sure you update the `dockerfile` location correctly. 

2. Start the docker container
```sh
docker-compose up store queue worker postgres pgadmin
```
3. Exec into the feluda_worker container and install relevant python libraries
```sh
docker exec --user python -it feluda_worker /bin/sh
```
4. Run the worker  
Make sure you are in the `/app` folder in the docker container. Then run the `worker/media/media_worker.py` file using the following command :  
```sh
python -m worker.media.media_worker
```
Keep the worker running and in a new terminal run the `media_payload_writer` script, that sends payload(containing the media urls) to the worker. This payload writer can send both audio and video files. This media type has be to be a argument of the commnad
```sh
# send video files
python -m worker.media.media_payload_writer video
# send audio files
python -m worker.media.media_payload_writer audio
```

### Input and Output of the Hash Worker
**Input** - A `json` has to be sent on the queue. The format of json should look like this
```
payload = {
    "id": <UUID(could be any id)>,
    "path": <URL_OF_MEDIA_FILE(could be a https url or a aws bucket key)>,
    "media_type": <MEDIA_TYPE(video/audio)>,
}
```
> [!NOTE]  
> The value of `media_type` key in the payload json should either be `video` or `audio` based on the media type. 

- Take a look at the `worker/media/media_payload_writer.py` file to understand the format of the data sent to the worker.

**Output** - The media worker will send a general report with the `status`, `id` and `status code` (as a json) to the `report-queue` (please see below for exact queue names).
- These are the fields in the json
```python
def make_report_indexed(data, status, crc_value=None):
    report = {}
    report["indexer_id"] = 1
    report["post_id"] = data["id"]
    report["media_type"] = data["media_type"]
    report["crc_value"] = crc_value
    report["status"] = status
    report["status_code"] = 200
    return json.dumps(report)
```
1. If the worker successfully process the media item (VIDEO) and indexes it to Elasticsearch, these will be the values of the main json fields. 
```
id - ID send in the index queue payload json
status - "indexed" <STR>
status_code - 200
```
2. If the media item is a audio file
```
id - ID send in the index queue payload json
status - "audio_not_supported" <STR>
status_code - 200
```
3. If there is some error in the worker
```
id - ID send in the index queue payload json
status - "failed" <STR>
status_code - 400
```

### Queue Names
1. The `Index Queue` should be called == `embedding-index-queue`. 
  - This is the Queue in which the worker will receive the media files.
2. The `Report Queue` should be called == `embedding-report-queue`.
  - This is the Queue in which the worker will send reports after processing the media item. 

	

# Hash Worker
1. Modify the `docker-compose.yml` file as described in the [Video Worker](https://github.com/tattle-made/feluda/wiki/Workers#video-worker) section to include a container for the `worker` and add the `venv` volume. Make sure you update the `dockerfile` location correctly.

2. Make sure the config file has the correct structure, refer to the config [dataclass file](https://github.com/tattle-made/feluda/blob/main/src/core/config.py) to know what exact structure it should follow. To know the names of the queue's for respective workers, this comment in the discussion is helpful - https://github.com/tattle-made/DAU/discussions/60#discussioncomment-8856965

3. Start the docker container
```sh
docker-compose up
```
3. Exec into the feluda_worker container
```sh
docker exec --user python -it feluda_worker /bin/sh
```
4. Run the worker  
Make sure you are in the `/app` folder in the docker container. Then run the `worker/hash/hash_worker.py` file using the following command :  
```sh
python -m worker.hash.hash_worker
```
Keep the worker running and in a new terminal run the `hash_payload_writer` script, that sends payload(containing the media urls) to the worker. This payload writer can send both audio and video files. This media type has be to be a argument of the commnad
```sh
# send video files
python -m worker.hash.hash_payload_writer video
# send audio files
python -m worker.hash.hash_payload_writer audio
```
### Input and Output of the Hash Worker
**Input** - A `json` has to be sent on the queue. The format of json should look like this
```
payload = {
    "id": <UUID(could be any id)>,
    "path": <URL_OF_MEDIA_FILE(could be a https url or a aws bucket key)>,
    "media_type": <MEDIA_TYPE(vidoe/audio)>,
}
```

Take a look at the `worker/hash/hash_payload_writer.py` file to understand the format of the data sent to the worker.

**Output** - The hash worker will store the hash value along with other things, and send that (as a json) to the `report-queue`.
These are the fields in the json
```python
def make_report_indexed(data, status, hash_value=None):
    report = {}
    report["indexer_id"] = 1
    report["post_id"] = data["id"]
    report["media_type"] = data["media_type"]
    if hash_value is not None:
        report["hash_value"] = hash_value
    report["status"] = status
    report["status_code"] = 200
    return json.dumps(report)
```

### DockerHub Image and Tag of the Hash Worker
The docker image and tag can be found at [tattletech/feluda-operator-hash](https://hub.docker.com/r/tattletech/feluda-operator-hash/tags)

1. For Production, we use the following image and tag
```sh
# AMD
docker pull tattletech/feluda-operator-hash:worker-amd64-v<VERSION_NUMBER>
# ARM
docker pull tattletech/feluda-operator-hash:worker-arm64-v<VERSION_NUMBER>
```

2. For staging, we use the following image and tag
```sh
# AMD
docker pull tattletech/feluda-operator-hash:worker-amd64-latest
# ARM
docker pull tattletech/feluda-operator-hash:worker-arm64-latest
```

# Clustering Worker Documentation

The Media Clustering Worker processes both audio and video files, performing clustering and dimensionality reduction (using t-SNE) on the extracted embeddings. It integrates several operators, including audio and video embedding operators, clustering operators, and a dimension reduction operator.

## 1. Modify the `docker-compose.yml` File
<details>
  <summary>(click to expand) modify container's for the worker</summary>
  
   ``` worker:
    container_name: feluda_worker
    build:
      context: ./src
      dockerfile: worker/clustering_media/Dockerfile.clustering_media_worker
      target: production
      args:
        - "UID=${UID:-1000}"
        - "GID=${GID:-1000}"
    volumes:
      - ./src:/home/python/app/
      - venv:/home/python/app/venv/
    env_file: ./src/development.env
    command: tail -f /dev/null
    depends_on:
      store:
        condition: service_started
      queue:
        condition: service_started
```
</details>

## 2. Starting the Worker

To get the clustering worker up and running, follow these steps:

1. **Start Docker Container**  
Run the following command to spin up the Docker container for the worker:
   ```sh
   docker-compose up 
   ```

2. Execute into the Worker Container
Once the container is up, execute into the `feluda_worker` container to access the worker environment:
   ```bash
   docker exec --user python -it feluda_worker /bin/sh
   ```

3. **Run the Clustering Worker**  
Run the clustering worker using the following command:
   ```bash
   python -m worker.clustering_media.clustering_media_worker
   ```

Keep the worker running to process the clustering tasks.

## 3. Sending Payloads to the Worker
To send media files (audio or video) to the clustering worker, use the payload writer script. This script allows you to send media files for clustering processing.

   ```bash
   python -m worker.clustering_media.clustering_media_payload_writer 
   ```

## 4. Input and Output of the Clustering Worker

### **Input**:
The worker expects a JSON payload with the following structure:

```json
{
    "path": "https://path_to_your_media_payload.json",
    "video": {
        "n_clusters": 3,
        "tsne": true
    },
    "audio": {
        "n_clusters": 3,
        "tsne": false
    }
}

```
- `path`: URL or an aws bucket key to the media payload JSON file. This file contains the details of the media files to be processed.
- `video`: Configuration for video processing:
    * `n_clusters`: Number of clusters for video embeddings.
    * `tsne`: Boolean flag indicating whether to apply t-SNE dimensionality reduction for video embeddings.
- `audio`: Configuration for audio processing:
    * `n_clusters`: Number of clusters for audio embeddings.
    * `tsne`: Boolean flag indicating whether to apply t-SNE dimensionality reduction for audio embeddings.

#### **Media Payload Format**:
The media payload JSON file referenced by the `path` contains an array of media file objects. Each object includes:
- `path`: URL or an aws bucket key to the media file (either audio or video).
- `id`: A unique identifier for the media file.
- `media_type`: The type of the media, either "audio" or "video".
```json
[
    {
        "path": "<URL_OF_MEDIA_FILE(could be a https url or a aws bucket key)>",
        "id": "<UUID(could be any id)",
        "media_type": "<MEDIA_TYPE(video/audio)>"
    }
]

```
### **Output**:
The Clustering Worker processes the media files, generates embeddings, applies clustering, and performs dimension reduction. It then sends the results as a JSON report to a report queue. The report contains the following fields:

```json
{
  "clustering_results": {
    "audio": {
      "cluster_0": ["<UUID1>", "<UUID2>", "..."],
      "cluster_1": ["<UUID3>", "<UUID4>", "..."]
    },
    "video": {
      "cluster_0": ["<UUID5>", "<UUID6>", "..."],
      "cluster_1": ["<UUID7>", "<UUID8>", "..."]
    }
  },
  "dim_reduction_results": {
    "audio": [
      {"payload": "<UUID1>", "reduced_embedding": ["x1", "y1"]},
      {"payload": "<UUID2>", "reduced_embedding": ["x2", "y2"]}
    ],
    "video": [
      {"payload": "<UUID5>", "reduced_embedding": ["x5", "y5"]},
      {"payload": "<UUID6>", "reduced_embedding": ["x6", "y6"]}
    ]
  },
  "status": "indexed",
  "status_code": 200
}
```
### 5. **Queue Names**
1. The `Index Queue` should be called == `clustering-media-index-queue`.
- This is the Queue in which the worker will receive the media files.
2. The `Report Queue` should be called == `clustering-media-report-queue`.
- This is the Queue in which the worker will send reports after processing the media item.

> [!NOTE]
> The current dimension reduction operator uses the t-SNE algorithm and is initialized with `perplexity: 5` due to the limited number of samples available for testing during local development. For production environments, where more data is typically available, it is recommended to adjust the perplexity to a higher value (e.g., 30) to better capture the global structure of the data.
