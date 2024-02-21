Tests are an essential part of `Feluda` as they make sure all the core components like `server`, `store` and `queue` are working properly.

# Test
> [!IMPORTANT]  
> All the `test` files can be located at the `src/tests` folder. All the **tests** should be **run** from the `src` folder.

## Index and Search Tests as Client
The index and search tests as client are needed to make sure if a media file (image and video) are being stored into elasticsearch properly and can be searched as well. 

To run the tests:
```sh
# start the server
cd src
python server.py
# next in a new terminal
cd src
python -m unittest tests.test_index_api_as_client
```
This test will store (index) media files into elasticsearch. Now we run the test to search for these files
```sh
# start the server
cd src
python server.py
# next in a new terminal
cd src
python -m unittest tests.test_search_api_as_client
```
## Elasticsearch Tests
* These tests will make sure data is being indexed and stored in `elasticsearch`
* The `server` doesn't have to be started to run these tests. Make sure you are in the `src` folder
### ES Vec Test
```sh
python -m unittest tests.test_es_vec
```
### ES Video Test
```sh
python -m unittest tests.test_video_es_vec
```
### ES Audio Test
```sh
python -m unittest tests.test_audio_es_vec
```
## Test Operators
### Image Vector Resnet
* The tests checks if the vector dimensions of an image are being extracted properly. 
```sh
cd src/core/operators
python -m unittest test_image_vec_rep_resnet
```
### Video Vector Resnet
* The tests checks if the vector dimensions of a video are being extracted properly. 
```sh
cd src/core/operators
python -m unittest test_vid_vec_rep_resnet.py
```

# Benchmark
> [!IMPORTANT]  
> All the benchmark test files can be located at the `src/benchmark` folder. All the **files** should be **run** from the `src` folder. The benchmark tests help us assess the `throughput` of Feluda on AWS EC2 containers. 


