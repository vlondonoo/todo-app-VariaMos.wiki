In this section, we will learn how to set-up the to-do project, with the use of (i) VariaMos, (ii) the VariaMosComponentManagement plugin, and (iii) some to-do project files.

# Establishing a connection between VariaMos and the VariaMosComponentManagement plugin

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

5. _Save_ the configuration then a pop-up will appear with a message which displays _Config set successfully_.

![recorded2](https://user-images.githubusercontent.com/31322102/124213946-102a2580-dab7-11eb-8d1d-721321808cfb.gif)

# Check installed models.
As a new deployment model was added is important to check the models available installed
1.  In variamos webpage go to VariaMos _config_ menu option.
2.  Look for the _Available Installed Models_ section, and click on discover installed models button.

![image](https://user-images.githubusercontent.com/31322102/191622199-7799dd60-cdc3-4129-a24e-e1ea7fd47958.png)

# Check backend connection.

1. Go to _ComponentModel_ left side option.
2. Go to **Derivation** menu option.
3. Select the option _Test Component Management Backend_.
4. It should appear a pop up saying _backend connection is ok_ that means that backendURL is pointing to the VariaMosComponentManagement application.

![checkBackend](https://user-images.githubusercontent.com/31322102/124389711-fdc60c80-dcad-11eb-997d-f6eb9c07b375.gif)

# To-do project models set-up

1. Download the _Project-to-do-list.json_ file which can be found in [here].(https://drive.google.com/file/d/1038xJDOFC0bvo7R8VcQ9l48LwvEb6Iw1/view?usp=sharing). It can also be found [here](https://github.com/vlondonoo/todo-app-VariaMos/blob/master/Project-todoapp.json).
2. Open the VariaMos application over the browser.
3. Select _Projects_ menu option.
4. Over the _Import a Project_ section, click the _Choose File_ button.
3. Import the _Project-to-do-list.json_ file which was already downloaded.

![recordedupload](https://user-images.githubusercontent.com/31322102/124216156-289c3f00-dabb-11eb-96c1-1a6f5f7a9d79.gif)

# To-do project components set-up

1. In the main branch from this repository download the [_components.zip_](https://github.com/vlondonoo/todo-app/blob/main/components/components.zip) file, which contains all the code and all the components of the to-do project (which will be used later to derive specific to-do applications).
2. Open the VariaMos application over the browser.
3. Select _Projects_ menu option.
4. Select the _to-do_ project.
5. Go to the _ComponentModel_ section.
6. Go to the _Derivation_ grey menu and click it.
7. Select the _Upload Component Pool (.zip)_ option, then, upload the previously downloaded components.zip file.

If you want, you can check if the components were properly uploaded, by checking the next gif (which uses another derivation option).

![uploadComponents](https://user-images.githubusercontent.com/31322102/124391150-d0c92800-dcb4-11eb-8cd8-379beb3ffba4.gif)