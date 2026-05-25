This page will explain how to get this project and start-up the applications. 

# Get project from github
To get this project from github you can go to the `Code` page. Here you will see a green button. When you click on this you have a few options:
- Copy the URL so you can clone it in either github desktop or other GIT clients.
- You could also click on `Open with Github Desktop` if you are using github desktop.
- If you don't want to use a GIT client you can also download this as a ZIP and unpack it.
<img width="959" height="471" alt="image" src="https://github.com/user-attachments/assets/58f7ec6a-fe9b-4c20-bc2f-865393be3653" />

> If you want to make changes to the project and have full control I would advice forking the project. This will copy this GitHub page to your account. 
<img width="1281" height="68" alt="image" src="https://github.com/user-attachments/assets/807c7f82-b269-495e-af73-4c659211a1ee" />

## 📁 Project Structure

* **`HabitGame/`**: The core Unity project source files.
* **`Json-Explorer/`**: Python scripts used for analyzing game data and JSON outputs.
* **`WebGame/`**: Pre-built WebGL files ready for browser deployment.

<img width="127" height="124" alt="image" src="https://github.com/user-attachments/assets/06159fd0-e140-4ce7-93d7-fee5689a1c82" />

Before continuing make sure you have these folders.

# Game Client (Unity)
Now that we have the project lets get Unity working. First you will need the Unity Hub, you will need a Unity account for this.
[Unity Onboarding](https://cloud.unity.com/home/organizations/9071170048951/onboarding)

Now in the Unity Hub (when logged in) you can go to `Installs`. If you click on the `Install Editor` button you can find some versions to download. But the required version for this project is **6000.0.60f1** which is probably not in this list. Here you can install the right version: [Unity 6000.0.60f1](unityhub://6000.0.60f1/61dfb374e36f)
<img width="1269" height="318" alt="image" src="https://github.com/user-attachments/assets/b8f55be1-6904-4ace-a924-ec18cf1a9ce6" />

When the version is installed you can go to `Projects` and click on the `Add` button and then `Add project from disk`. Now you can locate the project folder and select the **HabitGame** folder to open. This should then open the project!

# Json-Explorer (Python)
For the Python Json-Explorer I use Visual Studio Code to edit and test it. 
[Download Visual Studio Code](https://code.visualstudio.com/download)

If you open the **Json-Explorer** folder in Visual Studio Code, you can see the Python script called `app.py`. To run this you need to open a new Terminal by `Terminal -> New Terminal`. In the terminal now use these commands:
1. `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process`
2. `python -m streamlit run app.py`

> You might need to install some modules

# WebGL Build (WebGame)
The web game is the build from Unity. If you try to open it directly from the folder you will get an error because it isn't HTTPS but HTTP which isn't supported. You can test this by opening the folder in Visual Studio Code ([Download Visual Studio Code](https://code.visualstudio.com/download)). Now you should download an extension called [LiveServer](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer). Now you should see a **Go Live** button in the bottom right.
<img width="81" height="20" alt="image" src="https://github.com/user-attachments/assets/d9418051-d8a5-444a-a3d6-c209cbc3debb" />
When you click this it will open a web page and you can try it out.

## Build a new WebGL
Have Unity open. Then go to `File -> Build Profiles` this will open the **Build Profiles** window. 

<img width="364" height="360" alt="image" src="https://github.com/user-attachments/assets/725ddede-52da-49aa-9e2d-0678918631fb" />

For platforms, it should be the **Web** option. If it hasn't yet switched to this platform. Now if you want to build click on the **Build** button. Now select your **WebGame** folder and let it build.

<img width="719" height="608" alt="image" src="https://github.com/user-attachments/assets/f979d828-f21d-4269-8bc0-bc8ef8358083" />



