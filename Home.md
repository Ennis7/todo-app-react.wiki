# Welcome to the React to-do list Training Module

In this Wiki page you will find everything you need to create a to-do list using React. 

## Requirements for the Training Module:
* A code editor preferably Visual Studio Code.
* Download Node.js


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


## Introduction to React
React is one of the most popular JavaScript libraries for building user interfaces. Developed and maintained by Facebook since 2013, React has since become one of the most widely used tools for developing high-performance web applications. It enables developers to create single-page applications (SPAs) where the user interface is made up of reusable components. This component-based architecture makes it easier to manage and scale complex applications. React's greatest strength is its ability to efficiently update and render components in response to data changes, without the need for a full page reload. By using a virtual DOM (Document Object Model), React can quickly determine which parts of the page need to be updated, improving performance and delivering a smoother, more responsive user experience.

## React Syntax:

React syntax combines JavaScript and HTML-like code, which is known as JSX (JavaScript XML). This allows the user to write HTML structures in the same file as JavaScript code. 


```javascript
import React from 'react';

const MyComponent = () => {
  return <h1>Hello, World!</h1>;
}

export default MyComponent;```

React Syntax Includes:
1. JSX - JavaScript XML is highly recommended because it makes it easy to write React components although it is not required.
2. Components - There are two main components in React, Function Components and class components. 
* Function Components are JavaScript functions that return JSX. 
* Class Components are older React syntax and can hold state and lifecycle methods. 
3. Props (Properties) - A parent component can pass data to a child component using props but are immutable within the child component.  
4. State - State is used for storing dynamic data and can be changed during the lifecycle of the component. 
5. Event Handling - 
