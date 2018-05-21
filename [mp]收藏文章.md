# Request
* Method: **POST**
* Url: /user/article/_like
* Params:
    * user_id [必须] 用户id
    * attr_id [必须] 关联id

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "user_id": 1,
    "attr_id": 1,
    "type": 2
  }
}
```