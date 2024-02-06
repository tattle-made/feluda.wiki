# Memory Profiling
Feluda uses [memray](https://github.com/bloomberg/memray) for memory profiling. To profile a specific operator, install feluda core `requirements.txt` and then
```
# for a specific operator
$ python3 -m memray run -o vid_vec_rep_resnet.bin vid_vec_rep_resnet.py
# Analyze using flamegraph
$ python3 -m memray flamegraph vid_vec_rep_resnet.bin
```

# CPU Profiling
Feluda uses [pyinstrument](https://github.com/joerick/pyinstrument) for cpu profiling. See known issues with docker code. To profile a specific operator, install feluda core `requirements.txt` and then
```
# for a specific operator
$ pyinstrument -r speedscope -o speedscope_vid_vec_rep_resnet.json vid_vec_rep_resnet.py
# load the json file here to view flamegraph - https://www.speedscope.app/
```

### cProfile
To profile code using `cProfile`. Make the following changes in the code. 
In the `video vec` operator, add a `if __name__ == "__main__":` block.
```python
# import required libraries
import cProfile
import pstats
from io import StringIO

# if block at the end of the operator
if __name__ == "__main__":
    file_path = {"path": r"/path/to/video/file"}
    initialize(param=None)
    profiler = cProfile.Profile()
    profiler.enable()
    run(file_path)
    profiler.disable()
    result_stream = StringIO()
    stats = pstats.Stats(profiler, stream=result_stream).sort_stats('cumulative')
    stats.print_stats()
    print(result_stream.getvalue())
```
The output will be the results of the profiled code. We can also save the output in a `txt` file like this
```sh
python vid_vec_rep_resnet.py > output.txt
```

### Time
to find how long the `run` function takes, we can try a simple approach as well. 
```python
import time

start_time = time.time()
run(file_path)
end_time = time.time()
duration = end_time - start_time
```

# Dockerization

The Dockerfiles in `src/api-server` and `src/indexer` implement multistage builds to reduce image size (from approximately 5 gb each to 1.6 gb each). Since both the server and indexer have the same dependencies, it could be useful to push the first stage of their Docker builds to Dockerhub as a separate image, and then pull that image in the Dockerfiles.

Building the first stage and pushing it to a Dockerhub repository -

```
cd src/api-server
docker build --target builder -t username/repository:tag .
docker push -t username/repository:tag
```

And then replacing the following code in both the Dockerfiles -

```
FROM python:3.7-slim as builder

RUN apt-get update \
    && apt-get -y upgrade \
    && apt-get install -y \
        --no-install-recommends gcc build-essential \
        --no-install-recommends libgl1-mesa-glx libglib2.0-0 \
        # Vim is only for debugging in dev mode. Uncomment in production
        vim \
    && apt-get purge -y --auto-remove \
        gcc build-essential \
        libgl1-mesa-glx libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

RUN pip install --upgrade pip

COPY requirements.txt /app/requirements.txt
WORKDIR /app
RUN pip install --user -r requirements.txt
```

with -

```
FROM username/repository:tag AS builder
```

Note that this builder image would need to be rebuilt if there is any change in the dependencies.

