In this section, we will learn how to derive a specific to-do application, by using the to-do project and how to deploy it to google cloud automatically.

# Add personal access token to the configuration
1. Go to VariaMos _config_ menu option.
2. Look for the _Custom Config_ textarea, and add the token generated in the _[setting up cloud elements](https://github.com/vlondonoo/todo-app-VariaMos/wiki/Setting-up-cloud-elements)_ section.

![image](https://user-images.githubusercontent.com/31322102/192685116-96025fb2-bcb6-4e97-9336-fa2fa4b4a76c.png)


The next items are available in the _derivation_ menu, some of them will allow us to derive specific spl applications (products). We will explain the use of these elements in this section.

![image](https://user-images.githubusercontent.com/31322102/192677291-bc8eff0b-7788-465f-a749-575c66d13978.png)

# Product configuration
1. Open the VariaMos application over the browser.
2. Select _Projects_ menu option.
3. Select the _to-do_ project.
4. Go to the _FeatureModel_ section.
5. Select or unselect the features that are needed for the new product, there are some components that are mandatory because represent the base for the products which are BasicStruture and To-do. In this example, we will select all the features without including, which means, we will derive a to-do application that includes everything, the basicStructure, the todo , the orderByTitle and the images features.
In this new approach with this example we have two interconected applications(Frontend and Backend), so when we select the features we should be aware to select the feaures in both sides of the aplications.
6. Click the _save all models_ button (the first one in the buttons area) to save the selected features.

![features](https://user-images.githubusercontent.com/31322102/192680594-db37678f-79c7-49a6-83eb-6e6c35b783ca.gif)

# Execute derivation
1. Go to the _ComponentModel_ tab.
2. Go to _Derivation_ grey menu.
3. Select the _Execute Derivation_ option.
4. Confirm the execution by clicking on the _Confirm_ button.

![executederivation](https://user-images.githubusercontent.com/31322102/192685652-861fa405-d1b2-4b10-8252-099797c8f147.gif)

# Customize derivation 
1. Go to the _ComponentModel_ tab.
2. Go to _Derivation_ grey menu.
3. Select the _Customize Derivation_ option.
5. Select _next_ button.
6. Customize the constants file from the _Frontend_ app, depending on the BACKEND_URL, in this case we are going to use the public url created from the service google cloud run.
7. Select _Start/Next_ button.
8. Customize the cloudbuild file for the _Frontend_ app. In this case is important to customize the project-name from google cloud created on the [Setting up cloud elements](https://github.com/vlondonoo/todo-app-VariaMos/wiki/Setting-up-cloud-elements), also create an image-name then change the service name for the one that you create en your google cloud run service from the **frontend** app. the rest of the information will be the same as its shown in the next image and the steps are the build, run and the deploy to google cloud.
![image](https://user-images.githubusercontent.com/31322102/192775337-1573163b-5f76-478f-b762-db8129bed1f1.png)
9. Select _Start/Next_ button.
10. Customize the cloudbuild file for the _Backend_ app. In this case is important to customize the project-name from google cloud created on the [Setting up cloud elements](https://github.com/vlondonoo/todo-app-VariaMos/wiki/Setting-up-cloud-elements), also create an image-name then change the service name for the one that you create en your google cloud run service from the **backend** app. the rest of the information will be the same as its shown in the image above and the steps are the build, run and the deploy to google cloud.
11. Select _Start/Next_ button to save the changes.

![customize](https://user-images.githubusercontent.com/31322102/192777624-23ce6226-5166-4708-ba5e-ff9b0f6a9cc2.gif)

# Clean derivation
1. Go to the _ComponentModel_ tab.
2. Go to _Derivation_ grey menu.
3. Select the _Clean comments_ option.
4. In the empty field, you should write the name of a file that is needed be cleaned (to delete some comments that VariaMos and FragOP include in the product derivation process). In this case, you should type one by one each of the files _Backend/package.json_, also _Backend/cloudbuild.json_ and _Frontend/cloudbuild.json_ because this type of file doesn't allow comments. And if you keep those comments, the application won't execute and run.
5. Confirm the action.

![cleanComents](https://user-images.githubusercontent.com/31322102/192768110-34434bfb-f60e-4fa0-a094-2f23ecb48684.gif)
