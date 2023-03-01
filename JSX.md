# JSX(JavaScript eXtension)
JSX is a Javascript extension we can use to make coding with react easier*.  

It's basically, a way of integrating HTML into JavaScript code, making it easier to understand. BUT  , **it is JAVASCRIPT after all!**

![image](https://user-images.githubusercontent.com/79209608/222264021-096d7f13-3b5d-4b7f-8d22-747e9aea9abd.png)


Main differences of Javascript and JSX are described in this  [FreeCodeCamp article](https://www.freecodecamp.org/news/html-vs-jsx-whats-the-difference/).

*_(That does **not** mean it can be used only when develping with react!)_


# Pros & cons of being familiar with HTML

![image](https://user-images.githubusercontent.com/79209608/222249945-706c7b37-a3ac-46ce-b6d3-9ba7deb88803.png)

_In this example, I create an object called "ourApp" , where I store information related to LoMap._

![image](https://user-images.githubusercontent.com/79209608/222253613-8d9cc888-fba8-4f57-9ad3-ff01c366fc52.png)

_JSX , allows me to later include the info stored in a JS object into the user interface , by using a syntax I'm in some degree familiar with , a syntax very similar to html._

Now , let's see our first webpage with react :) 

![image](https://user-images.githubusercontent.com/79209608/222253297-ac27803a-63d0-4d06-a025-c44ca62a2f60.png)

Omg! What's going on! The image is not showing up , but also , there are no errors on the console...

**IMPORTANT** REMEMEBER that , even though JSX looks a lot like HTML ... it's *not* html , is JAVASCRIPT! 

That means , that you'll have to keep your JS senses on. In order to use an image, we need to tell node.js 's WebPack that we need that image  + actually import the image into the page.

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


**The most important part of this section is to remind the person reading that  JSX IS NOT HTML   and so, many things are not exactly equal.**




_Note: JSX uses the CamelCase convention._

