```python
docker-compose up queue store api
docker-exec -it feluda_api python server.py
docker-exec -it python -m unittest test_index_api_as_client.py
```