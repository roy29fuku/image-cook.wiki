## 入出力
### 入力
- 材料

|Name|type|description|
|---|---|---|
|ingr|array of string|材料|

### 出力
- json

|Name|type|description|
|---|---|---|
|title|string|レシピのタイトル|
|ingr|list of list of string|(材料,分量)のリスト|
|img|string|画像のリンク|
|howto|list of string|手順|

---
```
{
    "title": "にんじんにんじん",
    "ingr": [
        [
            "にんじん",
            "1本"
        ],
        [
            "塩",
            "大さじ1"
        ],
        [
            "砂糖",
            "大さじ4"
        ]
    ],
    "img": "http://hogehoge.com",
    "howto": [
        "にんじんの皮をむきます",
        "塩をかけます"
    ]
}
```

##DB構成
レシピテーブル
(recipe)

|id(レシピ)|title|img|
|---|---|---|
|1|にんじんにんじん|http://hogehoge.com|


食材テーブル
(ingr)

|id(食材)|id(レシピ)|name|quantity|
|---|---|---|---|
|1|1|にんじん|1本|
|2|1|塩|大さじ1|


手順テーブル
(howto)

|id(手順)|id(レシピ)|proc(手順)|
|---|---|---|
|1|1|にんじんの皮をむきます|
|2|1|塩をかけます|