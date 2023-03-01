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
![image](https://user-images.githubusercontent.com/79209608/222249945-706c7b37-a3ac-46ce-b6d3-9ba7deb88803.png)

_In this example, I create an object called "ourApp" , where I store information related to LoMap._

![image](https://user-images.githubusercontent.com/79209608/222253613-8d9cc888-fba8-4f57-9ad3-ff01c366fc52.png)

_JSX , allows me to later include the info stored in a JS object into the user interface , by using a syntax I'm in some degree familiar with , a syntax very similar to html._

Now , let's see our first webpage with react :) 

![image](https://user-images.githubusercontent.com/79209608/222253297-ac27803a-63d0-4d06-a025-c44ca62a2f60.png)

Omg! What's going on! The image is not showing up , but also , there are no errors on the console...
**IMPORTANT** REMEMEBER that , even though JSX looks a lot like HTML ... it's *not* html , is JAVASCRIPT! That means , that you'll have to keep your JS senses on. In order to use an image, we need to tell node.js 's WebPack that we need that image  + actually import the image into the page.
That means:
First-> 
![image](https://user-images.githubusercontent.com/79209608/222255055-be5938d9-43c2-4e83-ac6f-bf95edbd0201.png)

Second->
![image](https://user-images.githubusercontent.com/79209608/222255024-266512ac-c6e9-4727-986d-ae5f9e5ac0cc.png)

 Another problem...

![image](https://user-images.githubusercontent.com/79209608/222255388-504c0d91-a56c-4863-b71d-2b9b0b458c1b.png)

Lets create a folder for images inside the src then..Bingo!
![image](https://user-images.githubusercontent.com/79209608/222255842-376fc972-2e88-4768-8edc-5c3621c4b499.png)

_Resizing should be done with css to support accesibility and responsiveness :)_


The most importatn part of this section is to remind the person reading that ** JSX IS NOT HTML ** and so, many things are not exactly equal.
More examples are described here [FreeCodeCamp article](https://www.freecodecamp.org/news/html-vs-jsx-whats-the-difference/).


_Note: JSX uses the CamelCase convention._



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