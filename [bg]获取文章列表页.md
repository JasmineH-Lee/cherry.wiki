# Request
* Method: **GET**
* Url: /article
* Params:
    * title [非必须] 标题
    * author [非必须] 作者

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "id": 2,
      "title": "888",
      "image": "",
      "author": "888",
      "content": "8888",
      "mtime": "2018-05-22 18:06:12",
      "ctime": "2018-05-22 18:05:53",
      "is_like": 0
    },
    {
      "id": 1,
      "title": "222",
      "image": "",
      "author": "111",
      "content": "222",
      "mtime": "2018-05-22 18:05:44",
      "ctime": "2018-05-22 18:05:44",
      "is_like": 1
    }
  ]
}
```