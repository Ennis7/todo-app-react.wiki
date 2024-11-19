# To-do List React app
## How to start the project
* Download [Node.js](https://nodejs.org/en) if you haven't. 
* Go to GitHub and download the [Starter Folder](https://github.com/Ennis7/todo-app-react/tree/starter).
* Open the folder in Visual Studios code by going to **File --> Open Folder** and selecting the extracted todo-app-react folder.
* Open the Terminal in VS code by selecting the **Terminal** tab in the menu bar. 
* In the terminal enter:
``npm Install``

This command is used in node.is projects to install dependencies and libraries to ensure the project has all the required files to run. 

* Next enter ``npm start`` or ``npm start dev`` in the terminal to start the development server. 

This starter folder includes some base code and files to create the To-do List app. This lab will focus on building the component pages and the codes required to create the logic behind each app functionality. 

1. ### Setting Up Form Layout
* open up **TodoForm.jsx**
* In the TodoForm.jsx file, update the return statement to render the form layout for adding tasks. 
```return (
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
```
The TodoForm.jsx page should look like this. (Here is An example of the [TodoForm.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/TodoForm.jsx)) 

> In this code, we define a `<form>` element that includes an input field and a submit button. The `<input>` field is a controlled component. This means its value is directly tied to the value state variable. The **value={value}** attribute ensures that the input field reflects the state. For state management, The onChange handler updates the value state with the current input whenever the user types something. This makes the input field responsive to user input. Overall this code sets up the layout for entering a task. The input field is controlled by the value state and every time the user types, the state is updated. The submit button adds the task by invoking the handleSubmit function.

2. ### Edit Task Form 
* Open up EditTodoForm.jsx 
* update the return statement to render the form layout for editing tasks with this code.
```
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

```

The completed [EditTodoForm.jsx](https://github.com/Ennis7/todo-app-react/blob/main/src/components/EditTodoForm.jsx) file should look like this. 

> Similar to the task creation form, we have a `<form>` element that includes an input field and a submit button. However, this form is designed for editing an existing task. The `<input>` field is a controlled component, just like in the "Add Task" form. The `value={value`} binds the input's value to the state variable value, ensuring that the field reflects the current state. When the user clicks this button, it triggers the handleSubmit function, which processes the edited task (e.g., updating it in the task list).


