# Request
* Method: **GET**
* Url: /user/article
* Params:
    * user_id [必须] 用户id

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "attr_id": 1,
      "type": 1,
      "status": 0,
      "mtime": "2018-05-20 07:07:18",
      "ctime": "2018-05-20 07:07:18",
      "title": "Feiyue",
      "name_en": "Feiyue",
      "name_cn": "飞跃",
      "founder": "",
      "since": "1930年代",
      "country": "中国",
      "industry": "运动品牌",
      "image": "",
      "founder_bg": "",
      "brand_bg": "具有86年历史的中国Original ...",
      "brand_culture": "如今要买“飞跃”已经不太容易了...",
      "brand_identify": "Feiyue目前在法国、..."
    }
  ]
}
```