# Request
* Method: **GET**
* Url: /brand
* Params:
    * title   [非必须] 标题
    * name_en [非必须] 英文名
    * name_cn [非必须] 中文名
    * founder [非必须] 创始人

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": [
    {
      "id": 1,
      "title": "Feiyue",
      "name_en": "Feiyue",
      "name_cn": "飞跃",
      "founder": "",
      "since": "1930年代",
      "country": "中国",
      "industry": "运动品牌",
      "image": "",
      "founder_bg": "",
      "brand_bg": "具有86年历史的中国Original...",
      "brand_culture": "如今要买“飞跃”已经不太容易了，而“回力”也许还...",
      "brand_identify": "Feiyue目前在法国、...",
      "mtime": "2018-05-20 07:07:18",
      "ctime": "2018-05-20 07:07:18"
    },
    {
      "id": 2,
      "title": "Alexander Wang",
      "name_en": "Alexander Wang",
      "name_cn": "亚历山大王",
      "founder": "Alexander Wang",
      "since": "2004年",
      "country": "美国",
      "industry": "设计师品牌",
      "image": "''",
      "founder_bg": "亚历山大·王 (Alexander Wang) ...",
      "brand_bg": "亚历山大·王(AlexanderWang)是纽约最红...",
      "brand_culture": "从04年开始，亚历山大·王 (Alexander Wang) 创建自己...",
      "mtime": "2018-05-20 17:16:17",
      "ctime": "2018-05-20 17:16:17"
    }
  ]
}
```