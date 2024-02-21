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

    //this handle when server sends error flag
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
**Note:** endpoints are typically different file like API.dart. For showing error message, we are using FlutterToast. When we are using **FutureBuilder** in UI, try-catch block may be skipped for get requests. FutureBuilder can handle error. We will see that soon.

## Step 3: UI screen
* We are using a **FutureBuilder** to render list as per API call.
* Our screen has two filter. Always try to use **enum** as filter state.
* We have refresh function that syncs with selected filter.
* Always use a key where filtering & sorting are used. Try not to use UniqueKey() as it will render in every build.

**Note:** In this example UI is kept as less as possible to understand codes easily
```
// Using enhanched enum for filtering
// this way we can add aditional data with enum

enum TodoStatusFilter{
  Completed("Finished"),
  NotCompleted("Remaining")
   ;
  const TodoStatusFilter(this.label);
  final String label;
}
class MyHomePage extends StatefulWidget {
  final String title;

  const MyHomePage({
    super.key,
    required this.title,
  });

  @override
  State<MyHomePage> createState() => _MyHomePageState();
}

class _MyHomePageState extends State<MyHomePage> {

Future<List<TodoModel>>? _todoListFuture;
TodoStatusFilter _selectedStatusFilter = TodoStatusFilter.Completed;
 
  @override
  void initState() {
    super.initState();
    // fetching data at initial    
      getData();
    
  }
  //Abstracting data fetching, setState is not needed when called in initState
  getData(){
    _todoListFuture = TodoRepository().getAllTodos();
  }
  
 //When we have to refresh screen   
  refresh(){
    setState(){
       getData();
    }
  }
  
  //this handles all filtering and sorting
  List<TodoModel> filterData(List<TodoModel> source){
    List<TodoModel> _temp = [];
   //filter as per status
    switch(_selectedStatusFilter){
      case TodoStatusFilter.Completed:
        _temp = source.where((e)=>e.completed==true).toList();
      break;
       case TodoStatusFilter.NotCompleted:
          _temp = source.where((e)=>e.completed==false).toList();
      break;
      
    }
    return _temp;
    
  }
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(widget.title),
      ),
      body:FutureBuilder(
      // Don't call Future here, pass a future variable 
      // otherwise Future call(API call) will happen in every build
      future: _todoListFuture,
      builder: (context, snapshot) {
                  switch (snapshot.connectionState) {
            case ConnectionState.none:
            case ConnectionState.active:
            case ConnectionState.waiting:
              return CircularProgressIndicator();
            case ConnectionState.done:
              
                if (snapshot.hasError){
                  return Text("Something went wrong");
                }
                // This holds alll data                  
                final List<TodoModel> _todos = snapshot.data!;
                //This helps to render as per filter & sort                 
                final List<TodoModel> _renderingList = filterData(_todos);
              return Column(
              children: [
                Row(
                children: [
                  Text("Total todos: ${_todos.length}"),
                  SizedBox(width:10),
                  Text("Showing: ${_renderingList.length}")
                ],
                ),
                Row(
                children: TodoStatusFilter.values.map((e)=>ChoiceChip(
                  label: Text(e.label),
                  selected:_selectedStatusFilter==e ,
                  onSelected: (value){
                    if(value == true)
                    setState(() {
                      
                      _selectedStatusFilter = e;
                    });
                  },
                )).toList(),
                )
                ,
                //ListView has lazy loading by default, 
                // to use it properly give it a bounded height
                // and do not use shrinkwrap inside singlechildscrollview
                Expanded(
                child: 
                  _renderingList.isEmpty ?Center(child: Text("Empty list"),) :
                  ListView.builder(
                itemCount:_renderingList.length ,
                itemBuilder: (context, index) {
                  final _singleTodo  = _renderingList[index];
                  return ListTile(
                  //Always a key where filtering & sorting are used
                    key: _singleTodo.id != null ? ValueKey(_singleTodo.id):UniqueKey(),
                    leading: Text("${index+1}"),
                    title: Text(_singleTodo.title ?? ""),
                    subtitle: Text("Completed: ${_singleTodo.completed}"),
                  );
                },
                ),)
              ],
              );
          
          }
      },)
      
    );
  }
}

```
