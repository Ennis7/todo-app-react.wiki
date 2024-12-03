# To-do List React app
## How to start the project
* Walk through video tutorial: https://youtu.be/5o9N7Clmgho
* Download [Node.js](https://nodejs.org/en) if you haven't. 
* Go to GitHub and download the [Starter Folder](https://github.com/Ennis7/todo-app-react/tree/starter).
* Open the folder in Visual Studios code by going to **File --> Open Folder** and selecting the extracted todo-app-react folder.
* Open the Terminal in VS code by selecting the **Terminal** tab in the menu bar. 
* Type this command in the terminal to check if Node.js is installed - ``Node -v`` If there is an error, the user needs to install Node.js
* In the terminal enter:
``npm install``
> This command is used in node.js projects to install dependencies and libraries to ensure the project has all the required files to run. 
* Check if npm is installed properly, run this command in the terminal- ``Npm -v`` 
* If there is an error, you need to open PowerShell as Administrator.
* Go to the terminal shortcut and right click. Then pick Run as administrator.
* In the terminal add the code below one at a time.

``Get-ExecutionPolicy``

``Set-ExecutionPolicy RemoteSigned``




* Next enter ``npm run dev`` in the terminal to start the development server. 
* After the command runs, Click or copy the Local Server url into a browser to display the app. (Example of link but yours can look different) - 

> http://localhost:5173/ 

This starter folder includes some base code and files to create the To-do List app. This lab will focus on building the component pages and the codes required to create the logic behind each app functionality. 
***
### 1. Setting Up Form Layout
***

* In the TodoForm.jsx file, we will focus on creating a form where users can input new tasks. 
* Update the return statement to render the form layout for adding tasks. 
* File: TodoForm.jsx.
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
***
### 2.) Edit Task Form 
***
* Open up EditTodoForm.jsx 
* Next, we’ll create a form to edit existing tasks. 
* Update the return statement to render the form layout.
* File: EditTodoForm.jsx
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
***
### 3.) Add a Heading Above the Todo List
***
* Open TodoWrapper.jsx 
* Add the following `<h1>` inside the div: 
* File: TodoWrapper.jsx
```` ruby
<h1>List:</h1>
````
***
### 4.) State Management Functions 
***
* In the TodoWrapper.jsx file, we will define several functions to manage the state of our list of tasks (todos). These functions will use React's useState hook to manage the state, and each function will perform a specific task, such as adding, editing or completing tasks. 

Below `const TodoWrapper = () => {` add in the code below.

* File: TodoWrapper.jsx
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

> The **editTodo** function toggles the isEditing state of a todo item. It helps switch a todo item into edit mode, allowing the user to modify the task.

> The **editTask** function updates the task name of a todo based on its id. 
***
### 5.) Connecting the Add Task Form to the State
***
* Update TodoForm to manage state and call the addTodo function:
* File: TodoForm.jsx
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
> This form manages the input state (value) and triggers the addTodo function when the form is submitted.

> It provides the user with an interface for entering and summiting tasks. it also handles the input, manages the state, and triggers a callback to update the to-do list.

> `const [value, setValue] = useState("");` Manages the current value of the input field and Tracks what the user is typing in. 

> `onSubmit` event in `<form>` and Triggers the `handleSubmit` function when the form is submitted.

> The `addTodo(value)` Takes the new task value as input and adds the task to the `todos` state array `const [todos, setTodos] = useState([]);` so that the `TodoForm` can update the task list. 
***
### 6.) Display the To-Do List
***
* Below the `<h1>List:</h1>` in the return statement of `TodoWrapper.jsx`, add the following code:

* File: `TodoWrapper.jsx`
```` ruby
<TodoForm addTodo={addTodo}/>
{/*maps over todos array and displays a list of Todo components*/}
 {todos?.map((todo, index) => (
               <Todo task={todo} key={index} />
           ))}
````

> `<TodoForm addTodo={addTodo} />` Render a form to add new to-do tasks through the TodoForm component. 

> `{todos?.map((todo, index) => (...))}` Maps over the todos array and passes each todo as a prop to the Todo component to display them. 

>  The `index` Assigns a unique `key` to each todo task for optimal rendering.
***
### 7.) Displaying Tasks in the Todo Component
***
* To display individual tasks, replace the const and return in the Todo.jsx file with the following code:

* File: Todo.jsx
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
This component is responsible for rendering a single task from the to-do list.
`({ task })` Receives the task object as a prop from the parent `TodoWrapper.jsx`.
`<p>{task.task}</p>` Accesses the task property of the task object to display its value inside a `<p>` tag.
***
### 8.) Adding a edit icon
***
* In the Todo.jsx, below the ``<p>`` tag add the following code:

* File: todo.jsx
```` ruby
{/*Give the icon an onClick event to pull in the function for edit from the TodoWrapper*/}
     <div className="icon-container">
       <NotePencil size={20} weight='fill' onClick={() => editTodo(task.id)}/>
     </div>
````
* The completed code for [Todo.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/Todo.jsx) should look like this. 
> These icon came from the website https://phosphoricons.com/. They have a large library of icons that you can choose from and change the color, size, and fill. 

> Here we chose the NotePencil for editing with size 20 and weight fill for both.

> This icon has an onClick={} event that Triggers the editTodo function for the NotePencil task. It uses the (task.id) to determine which task is selected to edit.

***
### 9.) Updating the EditTodoForm Component
***
* To implement the edit functionality, replace the `const EditTodoForm = ({ editTodo, task }) => {};` declaration in the `EditTodoForm.jsx` file with the following:

* File:`(EditTodoForm.jsx)`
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
> This ensures that the EditTodoForm component effectively handles editing tasks in the to-do list, allowing the user to update the task description. 

***
### 10.) Dynamic Task List with Conditional Rendering
***
* Replace the return in `TodoWrapper.jsx` with the following code:

* File: TodoWrapper.jsx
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
               editTodo={editTodo}/>
          )))}
       </div>
   )
````
> The TodoWrapper component manages the dynamic rendering of the to-do list.

> `todo.isEditing ?` is a conditional rendering that renders the `EditTodoForm `component to update the editTodo function for the current task when it returns true. When the `todo.isEditing?` condition returns false, it Renders the Todo component to display the task as regular text.

> The `todos?.map()` Loops through the todos array and renders either the EditTodoForm or Todo component based on isEditing. 

***
### 11.) Receiving Props   
***
* Replace the top line of the `const Todo =` to add in the `editTodo`

* File: Todo.jsx
```` ruby
// pulling the prop from the the TodoWrapper
const Todo = ({task, editTodo}) => {
````
> With this const in place we can now use the edit icons.
***
### 12.) Completing a Task 
***
* To enable task completion by toggling the completed status update the code in the `const Todo` in `Todo.jsx` with the following code:

* File: Todo.jsx
```` ruby
const Todo = ({task, toggleComplete, editTodo}) => {
 return (
   // displays the to-dos that have been added by pulling
   <div className='Todo'>
   {/*adding an onEvent so that the task can be crossed off after completed. This is done by pulling from the prop toggleComplete*/}
     <p onClick={() => toggleComplete(task.id)}
     className={`${task.completed ? 'completed': ""}`}
     >{task.task}</p>
````
> `onClick={() => toggleComplete(task.id)}` triggers the toggleComplete function When the user clicks on the task, and The task.id is passed to identify which task to toggle.

> `className={${task.completed ? 'completed' : ''}}` is used to determine if the task is complete, If the `task.completed` is true, the class completed is applied to the <p> tag. If `task.completed` is false, no class is added, and the task remains styled as incomplete.
***
### 13.) Adding toggleComplete to Mark Tasks as Completed
***
* To allow a task to be marked as completed and cross it off, update the TodoWrapper.jsx and add the bolded code to pass the toggleComplete function to the Todo component.
* At the bottom of the return replace the section of code to add in the toggle complete.
* File: TodoWrapper.jsx

```` ruby
<Todo task={todo} key={index}
// actions that can be taken on the list items. (edit, and mark completed
toggleComplete={toggleComplete} editTodo={editTodo}/>
)))}
</div>

````
> By adding the `toggleComplete={toggleComplete} editTodo={editTodo}/>` in it passes the toggleComplete function and allows a task to be marked completed. 

> The user should be able to cross out items on the list.

***
## On Your Own
***
Test out what you have learned and add a delete function.
To do this you will need to edit the TodoWrapper.jsx and Todo.jsx. 

In the TodoWrapper.jsx add a const deleteTodo function. The edit and delete functions are very similar but not identical but using the edit as an example should be helpful.  

In the Todo.jsx add in a the icon you can you the code give or you can go to https://phosphoricons.com/ and try creating your own.
```` ruby 
<Trash size={20} weight='fill' onClick={() => deleteTodo(task.id)}/> 
````
If you named your delete function something different make sure to update the code. 

***
## App Complete
***
Congratulations! You have successfully built a functional To-Do List React application that allows users to add, delete, edit, and mark tasks as complete. Through this module, you've learned how to manage state, handle user interactions, and conditionally render components. By including features such as editing tasks, deleting them, and visually marking them as completed, you've created an interactive task management tool. you can continue to enhance and expand your app by adding more features, improving styling, or integrating it with external APIs for persistent storage. Keep experimenting, and enjoy building powerful applications with React!

### **Troubleshooting**
If your app is not working properly, reference these finished project codes.

* [EditTodoForm.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/EditTodoForm.jsx)

* [Todo.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/Todo.jsx)

* [TodoForm.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/TodoForm.jsx)

* [TodoWrapper.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/TodoWrapper.jsx)


***
## Take a quiz and see what you have learned!
[React Kahoot](https://create.kahoot.it/details/09b990a2-45bc-4bdf-83a5-38739c0b663c)
***

    
