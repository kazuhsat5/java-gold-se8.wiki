### アイテム取得API ###

<table>
<th>POST</th>
<td>/v1/me/items/add</td>
</table>
このAPIをコールすることで指定したアイテムを取得することができる。

<p>
現在、取得できるアイテムは20ポイント（アイテムID:98）のみ
</p>

**リクエスト**

* item_id int required<br />
取得するアイテムのID

**サンプルリクエスト**
```
$ curl 'http://zapp.mzs.j-comi.com/v1/me/items' \
-H 'X-Zapp-Version: <App Version>' \
-H 'X-Zapp-OS: <OS>' \
-H 'X-Zapp-Code: <Access Token>' \
-X POST
```
<p style="color:red">aaaa</p>
レスポンス

id int
アイテム付与のID
app_user_id int
アイテムを付与したユーザのID
item_info array
付与したアイテムの詳細情報
point int
付与したアイテムから得られるポイント
used int
アイテム消費フラグ（付与した時点では未使用のため必ず0が返る）
expires String
アイテムの使用期限（Atomフォーマット）
created String
アイテム付与が行われた日時。
modified String
アイテム付与が更新された日時（createdと同じ値が返る）。
links array
このAPIのコールに関連するHATEOASリンク

サンプルレスポンス
```
{
    "id": "95",
    "app_user_id": null,
    "item_info": {
        "id": 98,
        "name": "ハート回復ボックス（20ハート）",
        "description": "20ハート回復できるアイテム",
        "point": 0
    },
    "point": 20,
    "used": 0,
    "expires": "2017-02-19T17:39:44+09:00",
    "created": "2016-08-23T17:39:44+09:00",
    "modified": "2016-08-23T17:39:44+09:00",
    "links": [
        {
            "rel": "self",
            "items": "http://zapp.kazuhsat.com/v1/me/items/add",
            "method": "POST"
        },
        {
            "rel": "list_items",
            "items": "http://zapp.kazuhsat.com/v1/me/items",
            "method": "GET"
        },
        {
            "rel": "use_items",
            "items": "http://zapp.kazuhsat.com/v1/me/items",
            "method": "POST"
        }
    ]
}
```
***

***

***
