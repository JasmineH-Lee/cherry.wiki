# Request
* Method: **GET**
* Url: /brand/menu
* Params:
    * name_en [必须] 英文名
    * name_cn [必须] 中文名

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "letter": "A",
      "list": [
        {
          "name_en": "Alexander Wang",
          "name_cn": "亚历山大王"
        }
      ]
    },
    {
      "letter": "F",
      "list": [
        {
          "name_en": "Feiyue",
          "name_cn": "飞跃"
        }
      ]
    }
  ]
}
```