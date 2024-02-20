In this page we are going to fetch data from API, display in screen with filters.
For demo purpose we are using [Jsonplaceholder](https://jsonplaceholder.typicode.com/todos) fake API:

`https://jsonplaceholder.typicode.com/todos`
## Step 1.
Make the data model and add JSON serialization. This should be a file called `todo_model.dart`
From API we are getting a array of todo obsjects like 

` {
        "userId": 1,
        "id": 1,
        "title": "delectus aut autem",
        "completed": false
    }`
