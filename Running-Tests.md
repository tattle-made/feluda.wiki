Tests are an essential part of Feluda as they make sure all the functions like `index`, `search`, `health` etc are working properly or not. 

## Test - Index API as client
* This test will make sure if multi-modal data like text, image and video is `indexed` in `elasticsearch`
* Navigate to the `tests` folder at `src/api/tests`.
* The test is named as - `test_index_api_as_client.py`.
```sh
python -m unittest test_index_api_as_client.py
```

## Test - Search API as client
* This test will make sure if indexed data can be `searched` in `elasticsearch`
* Navigate to the `tests` folder at `src/api/tests`.
* The test is named as - `test_search_api_as_client.py`.
```sh
python -m unittest test_search_api_as_client.py
```

## Test Operators
### Image Vector Resnet
* The tests checks if the vector dimensions of an image are being extracted properly. 
* Navigate to the `operators` folder at `src/api/core/operators`.
* The test is named as - `test_image_vec_rep_resnet.py`.
```sh
python -m unittest test_image_vec_rep_resnet.py
```

### Video Vector Resnet
* The tests checks if the vector dimensions of a video are being extracted properly. 
* Navigate to the `operators` folder at `src/api/core/operators`.
* The test is named as - `test_vid_vec_rep_resnet.py`.
```sh
python -m unittest test_vid_vec_rep_resnet.py
```
