# Request
* Method: **GET**
* Url: /brand/detail
* Params:
    * id [必须] 品牌id

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "title": "Feiyue",
    "name_en": "Feiyue",
    "name_cn": "飞跃",
    "founder": "",
    "since": "1930年代",
    "icountryd": "中国",
    "industry": "运动品牌",
    "logo": "",
    "bg_image": "",
    "is_like": 2,
    "info_list": [
      {
        "mean": "品牌背景",
        "field": "brand_bg",
        "value": "具有86年历史的中国Original ..."
      },
      {
        "mean": "品牌文化",
        "field": "brand_culture",
        "value": "如今要买“飞跃”已经不太容易了..."
      },
      {
        "mean": "品牌辨识",
        "field": "brand_identify",
        "value": "Feiyue目前在法国、英国、..."
      }
    ]
  }
}
```