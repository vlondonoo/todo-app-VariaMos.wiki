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

![deploy](https://user-images.githubusercontent.com/31322102/192781911-60d1d830-64a1-4da4-82c5-c46ef574316c.gif)

# Review Deployment

1. Go to your github repository and review if your code it is already updated to the main branch.
<br />

  ![image](https://user-images.githubusercontent.com/31322102/192784122-b7136669-9312-42df-8419-c4e37b5f5249.png)
<br />

  As you can see in the image above  it was just updated a minute ago an all the code its there.

2. Check the build Go to your google cloud account and check the build [here](https://console.cloud.google.com/cloud-build/builds)
   <br />

   ![image](https://user-images.githubusercontent.com/31322102/192784756-bb417823-7d07-4db7-8e8f-914e2713fd01.png)
   <br />

  Click on the build number to get more detail about the process.
   <br />

  ![image](https://user-images.githubusercontent.com/31322102/192785118-4dfd9e52-8c71-4ce9-a060-777fef7e918e.png)
  <br />



3. Review the google cloud run to see the state of the deployed app [here](https://console.cloud.google.com/run), the click on the service updated to know more details.
<br />

  ![image](https://user-images.githubusercontent.com/31322102/192785719-8f56de09-8eba-49f0-8752-430fd9bb4594.png)


