### アイテム取得API ###

<table>
<th>POST</th>
<td>/v1/me/items/add</td>
</table>
このAPIをコールすることで指定したアイテムを取得することができる。


<p>
現在、取得できるアイテムは20ポイント（アイテムID:98）のみ
</p>




- **概要**
ユーザにアイテムを付与する
- **URL**
GET /v1/me/items/add
- **認証**
あり
- **パラメータ**
あり

- **リクエストサンプル（curl）**
```
$ curl 'http://zapp.mzs.j-comi.com/v1/me/items' \
-H 'X-Zapp-Version: 1.0.0' \
-H 'X-Zapp-OS: android' \
-H 'X-Zapp-Code: 48965ff71bb56f01408ce6cea798ba36025d8b3f'
```

- **レスポンス**

| レスポンス名 | 型 | 説明 |
|:----|:----|:----|
| items/item_id | integer | アイテムID |
| items/name | string | アイテム名 |
| items/heart | integer | 所持アイテムで回復するハート合計数 |
| items/count | integer | 所持アイテム数 |
| total_heart | integer | すべての所持アイテムを使って回復するハート総数 |
| expires | string / null | 所持アイテムが期限切れする最短の時間 |

アイテムを所持している場合
```
HTTP/1.1 200 OK
Content-Type: application/json; charset="UTF-8"

{
    "items":[
        {
            "item_id": 1,
            "name": "200ハート",
            "heart": 400,
            "count": 2
        },
        {
            "item_id": 4,
            "name": "100ハート",
            "heart": 0,
            "count": 0
        },
        {
            "item_id": 3,
            "name": "50ハート",
            "heart": 0,
            "count": 0
        },
        {
            "item_id": 99,
            "name": "その他",
            "heart": 150,
            "count": 2
        }
    ],
    "total_heart": 550,
    "expires": "2016-03-11T11:42:11+09:00"
}
```
アイテムを所持していない場合
```
HTTP/1.1 200 OK
Content-Type: application/json; charset="UTF-8"

{
    "items":[
        {
            "item_id": 1,
            "name": "200ハート",
            "heart": 0,
            "count": 0
        },
        {
            "item_id": 4,
            "name": "100ハート",
            "heart": 0,
            "count": 0
        },
        {
            "item_id": 3,
            "name": "50ハート",
            "heart": 0,
            "count": 0
        },
        {
            "item_id": 99,
            "name": "その他",
            "heart": 0,
            "count": 0
        }
    ],
    "total_heart": 0,
    "expires": null
}
```

