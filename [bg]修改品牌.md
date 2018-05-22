# Request
* Method: **POST**
* Url: /user/brand/_edit
* Params:
    * id [必须] 品牌id
    * title [非必须] 标题
    * name_en [非必须] 品牌英文名
    * name_cn [非必须] 品牌中文名
    * founder [非必须] 创始人
    * since [非必须] 始于
    * country [非必须] 国家
    * industry [非必须] 行业
    * logo [非必须] 品牌logo
    * bg_image [非必须] 背景图片
    * founder_bg [非必须] 创始人背景
    * brand_bg [非必须] 品牌背景
    * brand_culture [非必须] 品牌文化
    * brand_identify [非必须] 品牌辨识

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": 1
}
```