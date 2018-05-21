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
    "info_list": [
      {
        "mean": "品牌背景",
        "field": "brand_bg",
        "value": "具有86年历史的中国Original Sneaker —— Feiyue ，品牌名称Feiyue意味着\"flying forward\"，而其穿着的舒适感更是无可比拟。..."
      },
      {
        "mean": "品牌文化",
        "field": "brand_culture",
        "value": "如今要买“飞跃”已经不太容易了，而“回力”也许还能在某个小城镇的小店里摸索得到，“解放鞋”在一些军品商店虽然还能觅得踪影，但是要找到“天狼”这个新款则更难。..."
      },
      {
        "mean": "品牌辨识",
        "field": "brand_identify",
        "value": "Feiyue目前在法国、英国、荷兰和比利时销售，价格为50欧元。产品系列的命名大多来自中国武术，比如经典款Shaolin Soul（少林精神）和变化出的白色、黑色等款式，..."
      }
    ]
  }
}
```