# Intro
There are 3 basic ways how you can get something from the API. The easiest method to call the API from Python is the [requests](https://requests.readthedocs.io/en/latest/) library. The HTTP methods that need to be used are specified on the left and also on the right

![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202553399-9d199b0a-e256-4d2b-8f49-88d59661be7d.png)

And the query method you need to use is specified in the middle

![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202553627-9258b671-73d6-41d3-95ac-bc5ae7afdffd.png)

The parameters you need to give to me API are placed also in the middle. More in detail on them later

![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202554423-f2315fa7-c818-4d66-84f1-042d07bcb4e9.png)

The result that you will get is located on the right. `Note: there might be several results based on a given input. To see all of them use the dropdown menu`

![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202555672-4d5b5dec-1705-4b33-adc4-e3538dd5ec7f.png)


# Preparation
In order to the API, we need first of all to import the library and define an URL. For now, the only way to access the API is accessible through the local host `http://127.0.0.1:8000`. 

```python
import requests

URL = "http://127.0.0.1:8000{}"
```
# Query methods
## Query parameters
![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202565920-60dce1f6-e556-415d-899a-6c60f299b379.png)
To specify the query parameters you can define a dictionary with the parameter name as a key and the value as a value, and then use a `param` argument inside a function
```python
#parameters
params = {"email_or_username": "test", "password": "test"}
# request
r = requests.post(URL.format("/login_query"), params=params)
# result as a dict
r.json()
```
## Request Body Schema
![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202566109-d8b6c28a-d43a-496f-8db3-1a37ee39c2b2.png)
In order to specify the body schema `(payload)` you also need to use a dictionary, but instead of `param` argument you have to use `json`
```python
# parameters
data = {"username": "test", "email": "test@test.com", "password": "test"}
# request
r = requests.post(URL.format("/login"), json=data)
# result as a dict
r.json()
```
An example of the json can be seen on the right. `Note: This example is only shown for this method`
![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202557157-98d9ad69-87f3-4e77-a4ca-000b62b7d8b1.png)

## Path parameters
![Screenshot 2022-11-17 213018](https://user-images.githubusercontent.com/45918782/202566268-9738b999-2e39-401a-b3c2-f3977e5530df.png)
The path parameters are a part of the URL and can be specified in the URl
```python
# request
r = requests.get(URL.format("/get_user/1"))
#                                     ⬆️
#                                     "1" is a path parameter. Basically, they are a part of the path,
#                                         and this case the API is expecting a user id which should be specified
#                                         after /get_user i.e. "/get_user/<user_id>" (just an example)
# result as a dict
r.json()
```
