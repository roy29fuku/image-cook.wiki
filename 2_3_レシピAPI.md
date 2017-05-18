# 入出力
## 入力
- 材料

|Name|type|description|
|---|---|---|
|ingr|array of string|材料|

## 出力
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