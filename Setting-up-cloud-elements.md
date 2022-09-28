In this section, we will configure a set of elements needed to upload and run the final product code over the cloud.
For this it will be mandatory have a github account and a google cloud account for cloud build and cloud run services.

![Todo Architecture-process drawio (2)](https://user-images.githubusercontent.com/31322102/191614485-154962c6-ba8e-4bec-8973-98ceaab55e6d.png)

# Requirements
1. Github account

GitHub is a code hosting platform for version control and collaboration. It lets you and others work together on projects from anywhere. (more info [here](https://docs.github.com/en/get-started/quickstart/hello-world))

To create the github account follow the intruction in the github website [here](https://github.com/join)

2. Google Cloud account
Google Cloud consists of a set of physical assets, such as computers and hard disk drives, and virtual resources, such as virtual machines (VMs), that are contained in [Google's data centers](https://www.google.com/about/datacenters/) around the globe. (more info [here](https://cloud.google.com/docs/overview))

To create a Google cloud accound it just need to have an email address, the sign in [here](https://cloud.google.com), there is an option to start a stated for free where you get 300 dollars per one year to test the products. (this will be enough for this project).

Follow the steps as its shown in the image bellow

![image](https://user-images.githubusercontent.com/31322102/192645401-14d32143-1d9a-463e-82ef-c7dda19fee8a.png)


# A. Create github repositories

Based on the number of SPL domain applications the customer wants to derive and deploy on the Cloud, that will be the repostories needed to be created.
For the example that we are runing on this repository we have two domain applications, **Frontend** and **Backend**, so it will be needed to create two new repositories one for the frontend called todoapp-frontend and another one for the backend app called todoapp-backend; for this follow the next steps:

1. Log in into you github account, (if you do not have any github account check the steps in the requirements section).
2. Create the new repositories in your github account following the instructions in the official website (info [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)).

# B. Create a github personal access token

To update the code from the derivated project obteneid in VariaMos to the new created repository in github is needed to create a personal access token to use in place of a password with the github api; for this follow the next steps:

1. Log in into you github account, (if you do not have any github account check the steps in the requirements section).
2. Create the token following the intructions from github website (info [here](https://docs.github.com/en/enterprise-server@3.4/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)).

# C. Create a GCP project
A Google Cloud project is a set of configuration settings that define how your app interacts with Google services and what resources it uses
the next steps are needed to create the project:
1. Log in into you google cloud account, (if you do not have any google cloud account check the steps in the requirements section).
2. Follow the steps in the google clouf official documentation [here](https://developers.google.com/workspace/guides/create-project).

# D. Create triggers in cloud build

Base on the google cloud documentation a Cloud Build trigger automatically starts a build whenever you make any changes to your source code. You can configure the trigger to build your code on any changes to the source repository or only changes that match certain criteria.(more info [here](https://cloud.google.com/build/docs/automating-builds/create-manage-triggers#console))
For this example we are going to trigger the build anytime we have a new commit from the github repository created, that is why it is going to be needed create the number of triggers as many github repository has been created, which means in this case one fro the **Frontend** and another one for the **Backend**
Follow the next steps to create the triggers and connect them with the related github repository:

1. Open the [Triggers page](https://console.cloud.google.com/cloud-build/triggers) in the Google Cloud console.
2. Select your project and click Open.
3. Click on the top option _CREATE TRIGGER_.
4. Enter the following trigger settings:
  * Name: Enter a name for your trigger.
  * Description (optional): Enter a description for your trigger.
  * Region: Select the [region](https://cloud.google.com/build/docs/locations) for your trigger.
  * Event: Select the repository event to invoke your trigger option _Push to a branch_
  * Source: Select _CONNECT NEW REPOSITORY_ then select github as source and click on _continue_ button.
    - Authenticate your github account
    - Select one of the new repositories.
![authenticateGithub](https://user-images.githubusercontent.com/31322102/192653511-c8f750c9-5416-4d44-b9de-d960d329d7da.gif)
   
  - Branch or Tag: Specify a regular expression with the branch or tag value to match. for this case will be the main branch, the regular expression for this is `^main$`.
  * Configuration: Select the build config file located in your remote repository or create an inline build config file to use for your build. In this case we are going to configure the _cloudbuild.json_ file; a build config file defines the fields that are needed for Cloud Build to perform your tasks. more info [here](https://cloud.google.com/build/docs/configuring-builds/create-basic-configuration)
5. Click on the _CREATE_ blue button located at the botton to create the trigger.

As a resume the next gif show the resume of the configuration
![trigger-config](https://user-images.githubusercontent.com/31322102/192655173-0e20cdd6-1165-48ac-a1af-e9766343cfac.gif)

For more info about the triggers and other possible configurations review the google cloud documentation [here](https://cloud.google.com/build/docs/automating-builds/create-manage-triggers#console)


