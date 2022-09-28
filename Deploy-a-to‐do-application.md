In this section, we will learn how to deploy a specific derivated to-do application, by using the to-do project with variaMos and FragOP, GitHub, and Google cloud platform([GCP](https://cloud.google.com)).

# Add personal access token to the configuration
1. Go to VariaMos _config_ menu option.
2. Look for the _Custom Config_ textarea, and add the token generated in the _[setting up cloud elements](https://github.com/vlondonoo/todo-app-VariaMos/wiki/Setting-up-cloud-elements)_ section.

![image](https://user-images.githubusercontent.com/31322102/192685116-96025fb2-bcb6-4e97-9336-fa2fa4b4a76c.png)

# Deploy applications

1. Go to the _DeploymenttModel_ tab.
2. Go to _Derivation_ grey menu.
3. Select the _Upload Apps to Github_ option.
4. Select the application to deploy.
5. Enter you github username and repoisory that you created for the app selected (all of this created on the [_Setting up cloud elements_](https://github.com/vlondonoo/todo-app-VariaMos/wiki/Derive-a-to%E2%80%90do-application) section).
4. Confirm the execution by clicking on the _Confirm_ button.












For this thwy will be needed some extra configurations and set up

 ## 1.  **Create two new GitHub repositories**

Based on the GitHub documentation [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), it will be needed to create two new repositories one for the backend app called todoapp-backend and another one for the frontend called todoapp-frontend.

![image](https://user-images.githubusercontent.com/31322102/191613599-495ce2f6-66d8-4d1f-ae44-910a833b7037.png)

<br />

![Todo Architecture-Página-12 drawio](https://user-images.githubusercontent.com/31322102/191613748-58e99bde-1da6-4b15-86fd-1ea7d3b4cf25.png)

<br />

![Todo Architecture-Página-12 drawio (1)](https://user-images.githubusercontent.com/31322102/191613838-d4d737b7-aa21-43ba-8dbf-1cbd77aa14b2.png)

<br /> 

## 2. **Creating a personal access token**

Based on the GitHub documentation [here](https://docs.github.com/en/enterprise-server@3.4/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)  was created a personal token from the personal account that allow us access to the repositories from other tools as variaMos

## 3. **Create a GCP project**
(https://developers.google.com/workspace/guides/create-project)



![Todo Architecture-Página-12 drawio (2)](https://user-images.githubusercontent.com/31322102/191613982-8d9466f0-a973-42e2-95ec-562e24ac0970.png)
<br />
![Todo Architecture-Página-12 drawio (3)](https://user-images.githubusercontent.com/31322102/191614038-3c71e2d6-8c2b-457e-a492-c5e805f2626f.png)

<br />

## 4. **Create triggers in cloud build**
https://cloud.google.com/build/docs/automating-builds/create-manage-triggers#console

![Todo Architecture-Página-12 drawio (4)](https://user-images.githubusercontent.com/31322102/191614150-79f0dd96-f8cc-4a72-83f5-1f95b6505ca7.png)

<br />
![Todo Architecture-Página-12 drawio (5)](https://user-images.githubusercontent.com/31322102/191614224-2e39e006-143b-4a8f-adf8-b5b024087767.png)


go to connect to repository and follow the steps



![Todo Architecture-Página-12 drawio (6)](https://user-images.githubusercontent.com/31322102/191614309-1ee09138-5dc1-40f9-920b-f34c4101ccc0.png)
<br />

![Todo Architecture-Página-12 drawio (7)](https://user-images.githubusercontent.com/31322102/191614390-b8b28454-d7dd-4c0a-b1f9-1c6228b36069.png)


Select the repository and the branch then create the tirgger

## 5. **Create Services in cloud run**
Create Services in cloud run

https://cloud.google.com/run/docs/developing 


Create and configure cloudbuild.yaml https://cloud.google.com/build/docs/configuring-builds/create-basic-configuration
here it will be created the service which is going to create the separete intance

![Todo Architecture-process drawio (2)](https://user-images.githubusercontent.com/31322102/191614485-154962c6-ba8e-4bec-8973-98ceaab55e6d.png)
<br />

## 5. **Configure github personal acces token in variaMos**


