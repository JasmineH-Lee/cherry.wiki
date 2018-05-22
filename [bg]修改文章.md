# Request
* Method: **POST**
* Url: /user/article/_edit
* Params:
    * id [必须] 文章id
    * title [非必须] 标题
    * author [非必须] 作者
    * image [非必须] 背景图片
    * content [非必须] 文章内容

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": 1
}
```