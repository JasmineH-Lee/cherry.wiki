# Request
* Method: **POST**
* Url: /user/brand/_new
* Params:
    * title [必须] 用户id
    * name_en [必须] 品牌英文名
    * name_cn [必须] 品牌中文名
    * founder [必须] 创始人
    * since [必须] 始于
    * country [必须] 国家
    * industry [必须] 行业
    * logo [必须] 品牌logo
    * bg_image [必须] 背景图
    * founder_bg [必须] 创始人背景
    * brand_bg [必须] 品牌背景
    * brand_culture [必须] 品牌文化
    * brand_identify [必须] 品牌辨识

# Response:
```json
{
  "code": 0,
  "message": "success",
  "data": 1
}
```