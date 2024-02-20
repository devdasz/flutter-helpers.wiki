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
## Step 2: Making repository class
In this class, all api calling function implementation details are created. Return a Future of model that is expected.

So, getting a list of todo looks like:
```
class TodoRepository{
Future<List<TodoModel>> getAllTodos() async{
  try{
     var url = Uri.https('jsonplaceholder.typicode.com', '/todos');
  var response = await http.get(url);
  if(response.statusCode!=200){
    print("Something went wrong");
    return [];
  }

  final _decodedResp = json.decode(response.body);
  final List<TodoModel> _todos = _decodedResp.map<TodoModel>((x)=> TodoModel.fromMap(x)).toList();
  return _todos;
  }catch(e){
    print(e.toString());
    return [];
  }
 
}
}
```
Many projects might have abstracted the https client to work with authentication and easy to use.

Example with apiBaseHelper,
```
Future<List<TodoModel>> getAllTodos() async{
  
    final ApiBaseResponse response = await apiBaseHelper
        .get(API.TODO );
 
    if (response.error == true) {
         Fluttertoast.showToast(
        msg: response.message ?? "Unable to get", toastLength: Toast.LENGTH_LONG);
      return [];
      
    }
     final _decodedResp =response.body ;
  final List<TodoModel> _todos = _decodedResp.map<TodoModel>((x)=> TodoModel.fromMap(x)).toList();
  return _todos;
  }
```
**Note:** endpoints are typically different file like API.dart. For showing error message, we are using FlutterToast.
