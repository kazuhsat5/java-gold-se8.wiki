### アイテム取得API ###

<table>
<th>POST</th>
<td>/v1/me/items/add</td>
</table>

ユーザにアイテムを付与する。
> Note: アイテム付与はAPIをコールしたユーザを対象に行われる。


**リクエスト**

* **item_id** int _required_<br />
付与するアイテムのID<br />
最大長：20

**サンプルリクエスト**
```
$ curl 'http://zapp.mzs.j-comi.com/v1/me/items' \
-H 'X-Zapp-Version: <App Version>' \
-H 'X-Zapp-OS: <OS>' \
-H 'X-Zapp-Code: <Access Token>' \
-X POST
```

**レスポンス**

* **id** int<br />
アイテム付与管理ID<br />
* **app_user_id** int<br />
付与対象のアプリユーザID<br />
* **item_info** array<br />
付与したアイテムの詳細情報
  * **id** int<br>
  アイテムID
  * **name** string<br>
  アイテム名
  * **description** string<br>
  説明
  * **point** int<br />
  ポイント
* **point** int<br />
付与したアイテムを使用することで得られるポイント
* **used** int<br />
アイテム消費フラグ<br />
値は「0」あるいは「1」のいずれかであり、付与時点では「0」のみとなる
* **expires** string<br />
アイテムの使用期限（Atom形式）
* **created** string<br />
アイテム付与データ作成日時（Atom形式）
* **modified** string<br />
アイテム付与データ更新日時（Atom形式）<br />
* **links** array<br />
このAPIのコールに関連するHATEOASリンク
  * **rel** string<br>
  続けて利用することが可能なURL
  * **href** string<br />
  リンク関係
  * **method** string<br />
  コールに求められるHTTPメソッド
  

**サンプルレスポンス**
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
