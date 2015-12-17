# API Reponse wiki

## 形式
* 説明
* API URL
* HTTP Method
* POSTパラメータ
* レスポンス値

<br><br>

## ユーザがTODOをPOSTする時に使うAPI
* API URL<br>
  ```
  http://yaraneba.org/v1/todos
  ```

* HTTP Method
  ```
  POST
  ```

* POSTパラメータ<br>
  ```
  1. todo_title: String(TODOのタイトル)
  2. user_name: String(投稿したユーザのニックネーム)
  3. description: String(TODOの説明)
  4. deadline: String(TODOの期限)
  ```

* レスポンス値
  ```JSON
  {
    "todo_id": "Int",
    "user_name": "String",
    "todo_title": "String",
    "description": "String",
    "deadline": "String",
    "progres_status": "Int(TODOのステータス 1: 未着手, 2: 進行中, 3: 完了)",
    "request_status": "Int"
  }
  ```

<br><br>

## タイムラインを投稿順に指定件数づつ取得するAPI
* API URL<br>
  ```
  http://yaraneba.org/v1/todos/件数/開始位置
  ```

* HTTP Method
  ```
  GET
  ```

* POSTパラメータ<br>
  ```
  無し
  ```

* レスポンス値
  ```JSON
  {
    "todos": {
      "todoのid": {
        "todo_id": "Int",
        "todo_title": "String",
        "description": "String",
        "deadline": "String",
        "progres_status": "Int"
      },
      "todoのid": {
        "todo_id": "Int",
        "todo_title": "String",
        "description": "String",
        "deadline": "String",
        "progres_status": "Int"
      },
      "…": "todoがAPIで指定した件数入る"
    },
    "end_point": "Int",
    "request_status": "Int"
  }
  ```

<br><br>

## TODOの進行状況を変更する時に使うAPI(未着手、進行中、完了)
* API URL<br>
  ```
  http://yaraneba.org/v1/todos/TODOのID/progress
  ```

* HTTP Method
  ```
  PUT
  ```

* POSTパラメータ<br>
  ```
  1. progress_status: Int (進行状況 1: 未着手, 2: 進行中, 3: 完了)
  ```

* レスポンス値
  ```JSON
  {
    "todo_id": "Int",
    "request_status": "Int"
  }
  ```


<br><br>


## TODOの内容(タイトル、説明文、締切)を変更する時に使うAPI
* API URL<br>
  ```
  http://yaraneba.org/v1/todos/TODOのID/contents
  ```

* HTTP Method
  ```
  PUT
  ```

* POSTパラメータ<br>
  ```
  1. todo_title: String
  2. description: String
  3. deadline: String
  ```

* レスポンス値
  ```JSON
  {
    "todo_id": "Int",
    "todo_title": "String",
    "description": "String",
    "deadline": "String",
    "request_status": "Int"
  }
  ```


<br><br>


## TODOを削除する時に使うAPI
* API URL<br>
  ```
  http://yaraneba.org/v1/todos/TODOのID
  ```

* HTTP Method
  ```
  DELETE
  ```

* POSTパラメータ<br>
  ```
  無し
  ```

* レスポンス値
  ```JSON
  {
    "todo_id": "Int",
    "request_status": "Int"
  }
  ```


<br><br><br><br><br>




