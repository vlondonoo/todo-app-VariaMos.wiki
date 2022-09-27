In this section, we will learn how to set-up the to-do project, with the use of (i) VariaMos, (ii) the VariaMosComponentManagement plugin, and (iii) some to-do project files.

### A. Establishing a connection between VariaMos and the VariaMosComponentManagement plugin

1. Open and run the VariaMos application over the browser.
2. Open and run the VariaMosComponentManagement project.
3. Go to VariaMos _config_ menu option.
4. Look for the _Custom Config_ textarea, and paste the next information:

The backendUrl should match the URL where the VariaMosComponentManagement project is running.

<pre>
{
  "component": {
	"backendURL": "http://localhost:8081/",
	"backendPoolFolder": "component_pool",
	"backendDerivationFolder": "component_derived"
  }
}
</pre>

5. _Save_ the configuration then a pop-up will appear with a message which displays _List of installed models updated_.

![recorded2](https://user-images.githubusercontent.com/31322102/124213946-102a2580-dab7-11eb-8d1d-721321808cfb.gif)

### B. Check installed models.
As a new deployment model was added is important to check the models available installed
1. In variamos webpage go to VariaMos _config_ menu option.
2. In the left side go to VariaMos _config_ menu option.
3. Look for the _Available Installed Models_ section at the right side, and click on discover installed models button.
4. _Save_ the configuration then a pop-up will appear with a message which displays _Config set successfully_.

![available](https://user-images.githubusercontent.com/31322102/192505646-e377ce50-238a-4134-96fb-d4ed7d481503.gif)

### C. Download the project
1. Go to [todo-app-VariaMos](https://github.com/vlondonoo/todo-app-VariaMos) repository to the master branch 
2. Go to the _Code_ green button and click it.
3. Select the _Download ZIP_ option, then, all the repository will be downloaded.

![image](https://user-images.githubusercontent.com/31322102/192498027-ee4c77a5-4ad0-4091-8fe4-96863a941c39.png)

 
### D. To-do project models set-up

1. Unzip the dowloaded project **todo-app-VariaMos**
2. Open the VariaMos application over the browser.
3. Select _Projects_ menu option.
4. Over the _Import a Project_ section, click the _Choose File_ button.
3. Import the _Project-to-do-list.json_ file from the unziped project which was already downloaded.

![recordedupload](https://user-images.githubusercontent.com/31322102/124216156-289c3f00-dabb-11eb-96c1-1a6f5f7a9d79.gif)

### E. To-do project components set-up

1. Open the VariaMos application over the browser.
2. Select _Projects_ menu option.
3. Select the _to-do_ project.
4. Go to the _ComponentModel_ section.
5. Go to the _Derivation_ grey menu and click it.
6. Select the _Upload Component Pool (.zip)_ option, then, upload from the previously unziped project the _components.zip_ file, which contains all the code and all the components of the to-do project.

You can check if the components were properly uploaded, by reviewing the next gif (which uses _show file code_ option from the _Derivation_ menu).

![uploadComponents](https://user-images.githubusercontent.com/31322102/124391150-d0c92800-dcb4-11eb-8cd8-379beb3ffba4.gif)


### F. Check backend connection.

1. Go to _ComponentModel_ left side option.
2. Go to **Derivation** menu option.
3. Select the option _Test Component Management Backend_.
4. It should appear a pop up saying _backend connection is ok_ that means that backendURL is pointing to the VariaMosComponentManagement application.

![checkBackend](https://user-images.githubusercontent.com/31322102/124389711-fdc60c80-dcad-11eb-997d-f6eb9c07b375.gif)