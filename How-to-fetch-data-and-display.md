In this page we are going to fetch data from API, display in screen with filters.
For demo purpose we are using [Jsonplaceholder](https://jsonplaceholder.typicode.com/todos) fake API:

`https://jsonplaceholder.typicode.com/todos`
## Step 1: Creating data model
Make the data model and add JSON serialization. This should be a file called `todo_model.dart`
From API we are getting a array of todo obsjects like 

```
 [
    {
        "userId": 1,
        "id": 1,
        "title": "delectus aut autem",
        "completed": false
    },
    {
        "userId": 1,
        "id": 2,
        "title": "quis ut nam facilis et officia qui",
        "completed": false
    }
 ]
```
So, model class looks like :
```
import 'dart:convert';


class TodoModel {
    int? userId;
    int? id;
    String? title;
    bool? completed;

    TodoModel({
        this.userId,
        this.id,
        this.title,
        this.completed,
    });
factory TodoModel.fromMap(Map<String, dynamic> json) => TodoModel(
        userId: json["userId"],
        id: json["id"],
        title: json["title"],
        completed: json["completed"],
    );
factory TodoModel.fromJson(String str) => TodoModel.fromMap(json.decode(str));
}
```
Only added fromMap & fromJson as per requirement. For a long object, [Quicktype](https://app.quicktype.io/) tool may be used. Though they provide slightly different name for methods.

**Note:** We are making all value _nullable_ so that even any case server sends null, our application will work well. Otherwise json parsing will throw exception.
