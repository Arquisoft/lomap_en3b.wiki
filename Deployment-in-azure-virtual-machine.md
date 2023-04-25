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

*         Check your docker file is accurate, and has the command ["npm","run","start"] (we had this line commented)!

*         HAVE YOU OPENED THE PORTS ON THE VIRTUAL MACHINE? :) Because ours werent open at first :)


I managed to host my app, but it seems like it does not log into inrupt? Even if my login data is correct..

    This happens because inrupt works with HTTPS only. In order to  have an https connection in your web , you'll need TLS/SSL certificates.

For that , we will create a key vault following the default steps:

![image](https://user-images.githubusercontent.com/79209608/234395584-b09e6b78-dd28-4a1f-bede-beab2f7afcd8.png)

after fullfilling the form , we obtain the following resource.

![image](https://user-images.githubusercontent.com/79209608/234396239-72c63094-b646-40ed-b790-b0852443b85d.png)

then , we go to certificates and we click on generating one.

![image](https://user-images.githubusercontent.com/79209608/234396876-1be6d669-d27c-4255-b592-b6a5926e61b9.png)

once it was indeed created, it will be disabled. We need to enable it manually.

![image](https://user-images.githubusercontent.com/79209608/234397075-60238dab-052e-4066-9b5b-5e6cef7876e4.png)



read the original tutorial by azure [here](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/tutorial-secure-web-server)







