# Welcome to the React to-do list Training Module

In this Wiki page you will find everything you need to create a to-do list using React. 

## Requirements for the Training Module:
* A code editor preferably Visual Studio Code.
* Download Node.js
* Basic understanding of HTML & Javascript.


## ****Table of Contents****
* Training Module Overview
* Introduction to React
* React Syntax 
* Getting Started with React


## ****Training Module Overview****

This training Module aims to cover the fundamentals of the React Javascript library. You will learn how to build a responsive To-Do list app using Visual Studio Code as your development environment. 
We will walk through the process of setting up Node.js and npm inside Visual Studio code using the terminal. By the end of this module, you’ll have a solid understanding of React components, state management, and how to create applications using the React Library. 

## ****Learning Objectives:****
* Users will learn to create a new React project using Visual Studio Code.
* Users will learn the basics of React and functional Java Script programming.
* Users will learn to add CRUD functions to the React To-Do List app.
* Users will learn to utilize React's useState hook to manage component state.
* Users will learn to add icons from an outside source.


## Introduction to React
React is one of the most popular JavaScript libraries for building user interfaces. Developed and maintained by Facebook since 2013, React has since become one of the most widely used tools for developing high-performance web applications. It enables developers to create single-page applications (SPAs) where the user interface is made up of reusable components. This component-based architecture makes it easier to manage and scale complex applications. React's greatest strength is its ability to efficiently update and render components in response to data changes, without the need for a full page reload. By using a virtual DOM (Document Object Model), React can quickly determine which parts of the page need to be updated, improving performance and delivering a smoother, more responsive user experience.

## React Syntax:

React syntax combines JavaScript and HTML-like code, which is known as JSX (JavaScript XML). This allows the user to write HTML structures in the same file as JavaScript code. 

````ruby
const element = <h1>Hello, World!</h1>;

````

## React Components
Components are the basic building blocks of a React app. Each component is a JavaScript function or class that returns a piece of UI. Components allow for an organized and reusable codebase. There are two types of components, Functional and class components. 

### Functional Components 
Functional components are JavaScript functions that take in a property as an argument and return JSX. They are simple, stateless, and ideal for components that don’t need to manage their own state or lifecycle events.
For example - This function is a valid React component because it accepts a single props (properties) object argument with data and returns a React element.
````ruby
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
````
### Class Components 
Class components are ES6 classes that extend React.Component. They include a render() method that returns JSX and can manage state and lifecycle methods. Class components were more commonly used before the introduction of hooks, which brought state and lifecycle handling to functional components as well.
For example, this class component will be the same as the example but with additional features for state and life cycle management. 
````ruby
import React, { Component } from 'react';
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
````
### Properties
Props are inputs to components that allow you to pass data from a parent component to a child component. They make components dynamic and reusable by enabling them to render different outputs based on the data passed in. Probs are relatively straightforward to use because data is passed down as they are. Their one disadvantage is that they are read-only, meaning that a component receiving props cannot modify them. If you need to update a value, it’s best to store it in the component’s state.

````ruby
function UserCard(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>Age: {props.age}</p>
    </div>
  );
}

// Usage
<UserCard name="Alice" age={30} />
<UserCard name="Bob" age={25} />
````
### State 
State is a special object in React used to manage dynamic data within a component. Unlike props, which are read-only and passed in from the parent, state is mutable and can be changed within the component itself. Updating the state triggers a re-render of the component, making the UI responsive to changes.

**Example of Class state components**
State is declared in the constructor and can be updated with this.setState.

````ruby
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  increment = () => {
    this.setState({ count: this.state.count + 1 });
  }

  render() {
    return (
      <div>
        <h1>Count: {this.state.count}</h1>
        <button onClick={this.increment}>Increment</button>
      </div>
    );
  }
}
````
With the introduction of the **useState** hook, state can now be managed within **functional components**.
````ruby
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
````
[Learn More About React!](https://react.dev/learn)
## Examples from TodoList React App
The EditTodoForm is a React Functional component. Functional components are the most common type of component used in modern React, especially with the introduction of hooks. This example uses the **useState** hook to manage the component's internal state, specifically to track the value of the input field. 
``
const [value, setValue] = useState("");
``
The component also uses the **useEffect** hook to sync the input field's value with the task prop. This ensures that when the task changes, the input is updated accordingly. The component also includes a form element with an input field and a submit button. It manages the form submission by preventing the default form action and instead calling the editTodo function which is passed as a property with the updated task value.

* value: This is the value that the input field reflects. It is linked to the component’s state.
* setValue: This function is used to update the state as the user types into the input field.

````ruby
<input
    type="text"
    className='todo-input'
    value={value} // This binds the input field's value to the state 'value'
    placeholder='Update task'
    onChange={(e) => setValue(e.target.value)} // Updates state with the new value as user types
/>
````

````ruby
import React, { useState } from 'react';

const EditTodoForm = ({ editTodo, task }) => {
    const [value, setValue] = useState("");

    const handleSubmit = e => {
        e.preventDefault();
        editTodo(value, task.id); // Calls editTodo function passed as prop
        setValue(""); // Clears the input field after submit
    };

    return (
        <form className='TodoForm' onSubmit={handleSubmit}>
            <input
                type="text"
                className='todo-input'
                value={value} // The input's value is bound to state 'value'
                placeholder='Update task'
                onChange={(e) => setValue(e.target.value)} // Updates state with input value
            />
            <button type='submit' className='todo-btn'>Update Task</button>
        </form>
    );
};

export default EditTodoForm;

````

### It accepts two props:
**editTodo**: A function that handles the logic for editing a task.

**task**: The current task object to be edited (used to initialize the input field with the existing task's text).

````ruby
<EditTodoForm key={index} editTodo={editTask} task={todo} />
````

* editTodo is a prop function being passed from the parent component (TodoWrapper) when the form is submitted to edit the task.

* task is a prop object that holds the information about the current todo item being edited. 


## Getting started with React 

### 1. Install Node.js and npm
First, you need to have Node.js and npm (Node Package Manager) installed on your computer.
* Download and install Node.js from [nodejs.org](https://nodejs.org/). It comes with npm, so you don't need to install npm separately.
* After installation, you can verify it by running the following commands in your terminal/command prompt:
````ruby
node -v  # Check the Node.js version
npm -v   # Check the npm version
````

***

### 2. Create a New React App

For this project we used Vite. In the terminal type:
````ruby
npm create vite@latest your-project-name -- --template react
````
You can replace your-project-name with whatever you’d like to name the project.

After that there will be a prompt to select a framework. Choose React and JavaScript and select no for TypeScript.

***


### 3. Navigate to Your Project Folder
Once the project setup is complete. Use this command to change to the project directory: `cd` then the name of your project and in this case Todolist.

````ruby
cd your-project-name
````

After cd make sure to use the name of the directory used when you created the project.

***


### 4. Install Dependencies
As you build your app, you might need additional packages, like a routing library, state management tools, or UI components.
In the terminal type: 
````ruby
npm install @phosphor-icons/react uuid
````

````ruby
npm install 
````

***


### 5. Start the Development Server
In the terminal type: 
````ruby
npm run dev
````
The project should now be live. Open a browser window and go to the localhost displayed in the terminal.

***

## [Lab Assignment](https://github.com/Ennis7/todo-app-react/wiki/Lab-Assignment)
 






