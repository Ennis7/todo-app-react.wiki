# To-do List React app
## How to start the project
* Download [Node.js](https://nodejs.org/en) if you haven't. 
* Go to GitHub and download the [Starter Folder](https://github.com/Ennis7/todo-app-react/tree/starter).
* Open the folder in Visual Studios code by going to **File --> Open Folder** and selecting the extracted todo-app-react folder.
* Open the Terminal in VS code by selecting the **Terminal** tab in the menu bar. 
* Type this command in the terminal to check if Node.js is installed - ``Node -v`` If there is an error, the user needs to install Node.js
* In the terminal enter:
``npm Install``
> This command is used in node.js projects to install dependencies and libraries to ensure the project has all the required files to run. 
* to check if npm is installed properly, run this command in the terminal- ``Npm -v`` 
* If there is an error, you need to open PowerShell as Administrator.
* Go to the terminal shortcut and right click. Then pick Run as administrator.
* In the terminal add the code below one at a time.

``Get-ExecutionPolicy``

``Set-ExecutionPolicy RemoteSigned``




* Next enter ``npm run dev`` in the terminal to start the development server. 
* After the command runs, Click or copy the Local Server url into a browser to display the app. (Example of link but yours can look different) - 

> http://localhost:5173/ 

This starter folder includes some base code and files to create the To-do List app. This lab will focus on building the component pages and the codes required to create the logic behind each app functionality. 

### 1. Setting Up Form Layout
***

* open up **TodoForm.jsx**
* In the TodoForm.jsx file, update the return statement to render the form layout for adding tasks. 
```` ruby
return (
   //This is where the task are entered to be added to the list
   <form className='TodoForm' onSubmit={handleSubmit}>
       <input
       type="text"
       className='todo-input'
       // Binding the value of the input to the state variable.
       value={value}
       placeholder='enter task'
       // on every keystroke update state value with current input value
       onChange={(e) => setValue(e.target.value)}/>
<button type='submit' className='todo-btn'>Add Task</button>
   </form>
 )
````
The TodoForm.jsx page should look like this. (Here is An example of the [TodoForm.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/TodoForm.jsx)) 

> In this code, we define a `<form>` element that includes an input field and a submit button. The `<input>` field is a controlled component. This means its value is directly tied to the value state variable. The **value={value}** attribute ensures that the input field reflects the state. For state management, The onChange handler updates the value state with the current input whenever the user types something. This makes the input field responsive to user input. Overall this code sets up the layout for entering a task. The input field is controlled by the value state and every time the user types, the state is updated. The submit button adds the task by invoking the handleSubmit function.

### 2.) Edit Task Form 
***
* Open up EditTodoForm.jsx 
* update the return statement to render the form layout for editing tasks with this code.
```` ruby
return (
   <form className='TodoForm' onSubmit={handleSubmit}>
   <input
   type="text"
   className='todo-input'
   // Binding the value of the input to the state variable.
   value={value}
   placeholder='Update task'
   // on every keystroke update state value with current input value
   onChange={(e) => setValue(e.target.value)}/>
   <button type='submit' className='todo-btn'>Update Task</button>
   </form>
 )

````

The completed [EditTodoForm.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/EditTodoForm.jsx) file should look like this. 

> Similar to the task creation form, we have a `<form>` element that includes an input field and a submit button. However, this form is designed for editing an existing task. The `<input>` field is a controlled component, just like in the "Add Task" form. The `value={value`} binds the input's value to the state variable value, ensuring that the field reflects the current state. When the user clicks this button, it triggers the handleSubmit function, which processes the edited task (e.g., updating it in the task list).

### 3.) Add a Heading
***
* Open TodoWrapper.jsx 
* Add the following `<h1>` inside the div: 
```` ruby
<h1>List:</h1>
````
> This adds a heading above your to-do list.

### 4.) State Management Functions 
***
* In the TodoWrapper.jsx file, we will define several functions to manage the state of our list of tasks (todos). These functions will use React's useState hook to manage the state, and each function will perform a specific task, such as adding, editing, completing, or deleting todos. 

Below `const TodoWrapper = () => {` add in the code below.


```` ruby
     // This uses React’s useState hook to create a state variable (todos) with an initial empty array.   
const [todos, setTodos] = useState([])
   // function that calls the todos state setter and adds new todo to the list of current todos.
   const addTodo = todo => {
       setTodos([...todos, {id: uuidv4(), task: todo,
           completed: false, isEditing: false}
       ])
   }
   // function that calls the todos state setter and marks the currently checked todo as complete based on the todo id.
   const toggleComplete = id => {
       setTodos(todos.map(todo => todo.id === id ?
           {...todo, completed: !todo.completed} : todo
       ))
   }
   // function that calls the todos state setter and deletes the selected todo based on the todo id.
   const deleteTodo = id => {
       setTodos(todos.filter(todo => todo.id !== id))
   }
   // function that calls the todos state setter and allows you to set the selected todo in edit mode.
   const editTodo = id => {
       setTodos(todos.map(todo => todo.id === id ? {
           ...todo, isEditing: !todo.isEditing} : todo
       ))
   }
   // function that calls the todos state setter and allows you to edit the selected todo task name.
   const editTask = (task, id) => {
       setTodos(todos.map(todo =>
           todo.id === id ? {...todo, task, isEditing: !todo.isEditing} : todo
       ))
   }

````
>  These functions handle adding, completing, deleting, and editing tasks. **`addTodo(todo)`** takes a **`todo`** as an argument, generates a unique id using **`uuidv4()`**, and sets the completed and isEditing properties to false by default. The **`setTodos`** function is used to update the state with the new todo added to the existing list. 

> The **toggleComplete** function toggles the completed status of a todo. It takes the id of the todo and maps through the current todos array. If the todo's id matches, it updates the completed field otherwise, it returns the todo unchanged.

> The **deleteTodo** function deletes a todo list item by filtering out the todo item with the given id from the todos array and updates the state to reflect the new list of todos.

> The **editTodo** function toggles the isEditing state of a todo item. It helps switch a todo item into edit mode, allowing the user to modify the task.

> The **editTask** function updates the task name of a todo based on its id. 

### 5.) Connect the Add Task Form
***
File: TodoForm.jsx
Update TodoForm to manage state and call the addTodo function:
```` ruby
const TodoForm = ({addTodo}) => {
  const [value, setValue] = useState("")
  const handleSubmit = e => {
      //prevent default action of a page reload
      e.preventDefault();
      addTodo(value);
      //clears form after submission
      setValue("")
  }


  return (
    //This is where the task are entered to be added to the list
    <form className='TodoForm' onSubmit={handleSubmit}>
        <input
        type="text"
        className='todo-input'
        // Binding the value of the input to the state variable.
        value={value}
        placeholder='enter task'
        // on every keystroke update state value with current input value
        onChange={(e) => setValue(e.target.value)}/>
 <button type='submit' className='todo-btn'>Add Task</button>
    </form>
  )
}
````
Manages the state for the input value. When the form is submitted it calls the addTodos function that is passed from the parent to add a new todo to the list. 
After submission the input field is cleared. 

### 6.) Display the To-Do List
***
Add below ``<h1>List:</h1>`` in the return 
This shows the list but not the values inside the list. 
(TodoWrapper.jsx)
```` ruby
<TodoForm addTodo={addTodo}/>
// maps over todos array and displays a list of Todo components
 {todos?.map((todo, index) => (
               <Todo task={todo} key={index} />
           ))}
````
Rendering a form for adding new to-do tasks through the TodoForm component. 
Maps through the todos array and displays a Todo component for each item in the array, passing the task as a prop (task={todo}). 


(making the code in the the list show up)

### 7.) Replace the const and return in the Todo.jsx
This brings in the values when adding new tasks to the list 
(Todo.jsx)
```` ruby
const Todo = ({task}) => {
   return (
     // displays the to-dos that have been added by pulling
     <div className='Todo'>
       <p>{task.task}</p>
     </div>
   )
 }
````



### 8.) Adding an edit and delete icons and giving them function
In the Todo.jsx below the <p> tag add the code below
```` ruby
{/*Give the icons an onClick event to pull in the prop for delete and function for edit from the TodoWrapper*/}
     <div className="icon-container">
       <NotePencil size={20} weight='fill' onClick={() => editTodo(task.id)}/>
       <Trash size={20} weight='fill' onClick={() => deleteTodo(task.id)}/>
     </div>
````
This adds the icons and adding function

### 9.) In the EditTodoForm replace the const with 
(EditTodoForm.jsx)
```` ruby
const EditTodoForm = ({editTodo, task}) => {
   const [value, setValue] = useState("")
   // on form submit prevent default action and call editTodo state setter and reset value to an empty string.
   const handleSubmit = e => {
       e.preventDefault();
       editTodo(value, task.id);
       setValue("")
   }
````


### 10.) Add in the highlighted code or replace return.
(TodoWrapper.jsx)
```` ruby
 return (
       <div className='TodoWrapper'>
         <h1>List:</h1>
         <TodoForm addTodo={addTodo}/>
           {todos?.map((todo, index) => (
             todo.isEditing ? (
               <EditTodoForm  editTodo={editTask} task={todo}/>
           ) : (
              <Todo task={todo} key={index} 
              deleteTodo={deleteTodo} editTodo={editTodo}/>
          )))}
       </div>
   )
````

### 11.) We need to update the code in the Todo.jsx to    
(Todo.jsx)
```` ruby
// pulling the prop from the the TodoWrapper
const Todo = ({task, deleteTodo, editTodo}) => {
````

Now that edit and delete is working lets make it so we can cross out the items when they have been completed. 

### 12.) Make it so you can cross out the item 
***
Add in highlighted code or replace the const and top part of the return.
(Todo.jsx)
```` ruby
const Todo = ({task, toggleComplete, deleteTodo, editTodo}) => {
 return (
   // displays the to-dos that have been added by pulling
   <div className='Todo'>
   {/*adding an onEvent so that the task can be crossed off after completed. This is done by pulling from the prop toggleComplete*/}
     <p onClick={() => toggleComplete(task.id)}
     className={`${task.completed ? 'completed': ""}`}
     >{task.task}</p>
````

### 13.) Add 
***
toggleComplete={toggleComplete}
To the bottom on the return before the deleteTodo and editTodo.
(TodoWrapper.jsx)
```` ruby
toggleComplete={toggleComplete} deleteTodo={deleteTodo} editTodo={editTodo}

````

