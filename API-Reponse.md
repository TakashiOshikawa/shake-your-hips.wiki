# API Reponse wiki

## 形式
* 説明
* API URL
* POSTパラメータ
* レスポンス値

<br><br>

## ユーザがTODOをPOSTする時に使うAPI
* API URL<br>
  ```
  http://なんとかdomain/v1/todo/create
  ```

* POSTパラメータ<br>
  ```
  1. todo_title: String(TODOのタイトル)
  2. user_name: String(投稿したユーザのニックネーム)
  3. description: String(TODOの説明)
  4. deadline: String(TODOの期限)
  5. progres_status: Int(TODOのステータス 1: 未着手, 2: 進行中, 3: 完了)
  ```

* レスポンス値
  ```JSON
  {
    "todo_id": "Int",
    "todo_title": "String",
    "description": "String",
    "deadline": "String",
    "progres_status": "Int",
    "request_status": "Int"
  }
  ```

<br><br><br><br><br>


```Scala
def add(x: Int): Int => {
   x*x
}
```

```JSON
{
  "data": 111,
  "obj": {
    "aaa": 222,
    "bbb": 333
  }
}
```