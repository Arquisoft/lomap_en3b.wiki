# POD: Personal Online Data Store

* They are decentralized data stores. They could also be defined as "personal web servers" to store data. 

![image](https://user-images.githubusercontent.com/79209608/222923053-31ce2a6d-6035-4828-85cb-003a3040c387.png)
_Image from [Solid Blog entry](https://blog.ippon.tech/beginning-decentralized-identity-applications-with-solid/)_
* The same user can have multiple pods, either from the same provider or from different providers (even , self hosted).
 
  * how? Because data is linked by IDENTITY , NOT through pod's specifics. 

* They can contain ANY data type. 

* Their owner will control all access to data stored inside it, and also , who can it be shared with.

# INRUPT PROVIDER

## Access control policies

They determine access to the resources. These policies are based on statements that:

* Tell us what must be SATISFIED for the policy to take effect. (these are known as _matchers_)
* Specify which access modes (like permissions in an OS) are denied/granted to the agent* that fullfills the previous mentioned _matcher_ statements.

![image](https://user-images.githubusercontent.com/79209608/222925283-da8c518a-00cc-487f-9deb-5fe4390fec14.png)

more about access modes (Read , Write and Append) in [access modes](https://docs.inrupt.com/ess/latest/security/acp/#acp-access-modes)

*agent -> _An entity identified by a [WebID](https://docs.inrupt.com/ess/latest/reference/glossary/#term-WebID). An agent can be a person, organization, etc._


### ok but.. when can someone actually access a resource?

Inrupt docs tell that an agent is granted the access to a resource when:
    The agent satisfies a policy that allows the access mode for that resource and does NOT satisfy any policy that denies it

for example (pseudocode):  if ( agent is facebook) allow(Read) deny(delete) .
 Then , facebook will have the access mode of writting , but won't be able to delete. 

**If the agent satisfies NO allow access policy , then the resource is entirely unaccessible for that specific agent.**

### But where are all those policies ??
Each RESOURCE has an associated ACR(Access Control resource) , that contains all policies that determine accces to  it

![image](https://user-images.githubusercontent.com/79209608/222925538-2aa0672f-6491-4940-a7ec-698536e65bd1.png)

**If the resource is deleted, its associated ACR will be deleted as well.**

## I want to create my own POD
Easy!
1. Create an account on the pod provider ( in this case, we've used inrupt)
2. Login
3. To access the pod , the endpoint will be : https://storage.inrupt.com/{your own pod id}

![image](https://user-images.githubusercontent.com/79209608/222925651-23aa09ab-eb94-4063-9c06-e6e4131fddfb.png)


then you'll find your pod:


![image](https://user-images.githubusercontent.com/79209608/222925665-157847bb-8264-4c21-8d88-6dc87a37845e.png)

 

_**IMPORTANT: PodBrowser is deprecated since February 27th, 2023. Since no other option has been provided yet , we will keep working with it for this subject (academic year 2022-2023)**_
[PodBrowser deprecation announcement](https://forum.solidproject.org/t/podbrowser-deprecation-announcement/6212)


# Sources

[Solid org docs](https://solidproject.org/users/get-a-pod)

[Inrupt Docs](https://docs.inrupt.com/)

[Solid project forum](https://forum.solidproject.org)

[how does solid work](http://solid.georgetown.domains/technical-component/)


[Decentrelized Identity article](https://blog.ippon.tech/beginning-decentralized-identity-applications-with-solid/)
