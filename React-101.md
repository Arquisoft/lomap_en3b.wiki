# What is react?

React is a Javascript library for frontend developement, that can be used both for mobile and web applications.
![image](https://user-images.githubusercontent.com/79209608/222157087-4e4090f9-44a6-4866-bf3b-83cd2f0f65f7.png)


## Isn't joining JS , CSS & HTML a coupled solution?
Well , that depends on the point of view.
 Indeed, that code will be mixed. React is focused on separating elements by FUNCTIONALITY, to promove REUSABILITY OF CODE. 
When using React logic and structure are inseparable.

## Elements
They are the smallest unit react works with. They represent the most basic items. They describe, literally what we see on the screen. They 

They are diferent elements of the User Interface that are intended to be reused and combined. All of these components are Javascript objects.

### How do components work?
Usually , components are described  making use of JSX, which is an extension of the Javascript language. It's really similar to HTML.

### Virtual DOM aka React DOM

This framework offers an important Feature: The _virtual DOM (React DOM)_ , that stores a copy in memory of the DOM. It allows the application to display changes in it's user interface _without_ forcing the user to _refresh_. It's because of that, that React apps are usually SPA (Single Page Applications).

#### JSX
It's basically, a way of integrating HTML into JavaScript code, making it easier to understand. BUT , it is JAVASCRIPT after all!
_See this [jsx wiki page](https://github.com/Arquisoft/lomap_en3b/wiki/JSX)  for  more info._

### Communications

![image](https://user-images.githubusercontent.com/79209608/222156793-cb4fdefc-d4f0-4e32-bd0d-0911d6a11631.png)



## State

Each component has one, that can only be shared with it's own children.
There exists a GLOBAL state all components have access to. It can be accessed using the **context** api.
 
### Context api 
"Context **lets the parent component make some information available to any component** in the tree below it—no matter how deep—without passing it explicitly through props." _The complete documentation can be accessed via [React's context api docs ](https://beta.reactjs.org/learn/passing-data-deeply-with-context)_

_Important: Context should be used only **when many components at different nesting levels** require the use of certain data. If we make use of this api when it's not really necessary, and composition of components is not taken into account, these compontents will become less and less reusable_. Some tips are also provided in this article of the React Docs. [Before You Use Context](https://reactjs.org/docs/context.html)


Context is kind of a new api , no react-based api existed for this. So it's usual to see programs making use of Redux, an open-source Javascript library.


## Sources

In order to write this wiki , we have consulted the following sources:

>https://beta.reactjs.org/

>Notes taken in professor's Pablo González class.

>https://www.youtube.com/watch?v=lWQ69WX7-hA&ab_channel=EDteam

> https://brainhub.eu/library/react-security-scalability

>https://www.freecodecamp.org 