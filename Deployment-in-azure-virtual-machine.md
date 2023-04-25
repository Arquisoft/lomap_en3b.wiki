For this deployment, we used an Azure virtual machine with the following especifications:

Once the machine was created, we connected to it in order to install docker:
![image](https://user-images.githubusercontent.com/79209608/233721867-7dd8f029-e833-4b47-a99b-bf3051d364c4.png)

Once we acceded to the machine, we updated the apt repositories from where the machine downloads the packages, libraries, programs.. also we installed docker and gave DEPLOY_USER permissions of execution of the file docker-compose.

Then , we came back to github and created the secrets that are referenced in our .yml


![image](https://user-images.githubusercontent.com/79209608/233707034-3ec4b326-e906-4162-b8b9-c45c0b5882dd.png)


![image](https://user-images.githubusercontent.com/79209608/233707640-dc7f2ecf-fbda-417a-8661-858c7478d57c.png)


Then , the workflow was adapted to the architecture of or own app.


# Problems encountered along the way

I access the ip / domain and it does not connect.. 

        * Check your docker file is accurate, and has the command ["npm","run","start"] (we had this line commented)!

        * HAVE YOU OPENED THE PORTS ON THE VIRTUAL MACHINE? :) Because ours werent open at first :)





