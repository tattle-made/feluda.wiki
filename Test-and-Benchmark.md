Tests are an essential part of `Feluda` as they make sure all the core components like `server`, `store` and `queue` are working properly.

# Test
> [!IMPORTANT]  
> All the `test` files can be located at the `src/tests` folder. All the tests should be run from 
### 1) Index API as client
* This test will make sure if multi-modal data like text, image and video is `indexed` in `elasticsearch`
* Navigate to the `tests` folder at `src/api/tests`. The test is named as - `test_index_api_as_client.py`.
```sh
python -m unittest test_index_api_as_client.py
```
### 2) Search API as client
* This test will make sure if indexed data can be `searched` in `elasticsearch`
* Navigate to the `tests` folder at `src/api/tests`. The test is named as - `test_search_api_as_client.py`.
```sh
python -m unittest test_search_api_as_client.py
```
### 3) ES Vec Test
* This test will make sure data is being indexed and stored in `elasticsearch`
* Make sure you are in the `src/api` folder or if you are running from docker, you should be in the `/app` folder
```sh
python -m unittest tests.test_es_vec.py
```

## Test Operators
### Image Vector Resnet
* The tests checks if the vector dimensions of an image are being extracted properly. 
* Navigate to the `operators` folder at `src/api/core/operators`.
* The test is named as - `test_image_vec_rep_resnet.py`.
```sh
python -m unittest test_image_vec_rep_resnet
```

### Video Vector Resnet
* The tests checks if the vector dimensions of a video are being extracted properly. 
* Navigate to the `operators` folder at `src/api/core/operators`.
* The test is named as - `test_vid_vec_rep_resnet.py`.
```sh
python -m unittest test_vid_vec_rep_resnet.py
```
