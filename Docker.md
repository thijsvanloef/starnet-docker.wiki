## Installing Docker Desktop on Windows

The following steps will guide to through the Docker Desktop installation:

- Go to the [Docker Desktop download page.](https://www.docker.com/products/docker-desktop)
- Download and Run the Docker Desktop Installer.exe
- The Setup installer will guide you through the process
- The installer will have you log out of your desktop to finish the installation.
- After you’ve logged in again press  + R to open a run window.
- Type PowerShell and press enter as demonstrated in the image below

![image](https://user-images.githubusercontent.com/58031337/182168670-ef01b3dd-c755-49fc-9ddf-dbd24bd1f595.png)

- To test the docker installation, type docker run hello-world, and press enter.

![image](https://user-images.githubusercontent.com/58031337/182168732-7ab9f927-7dfa-4ec5-b24f-09b4812f0d1d.png)

If the output is shown as the example above, good job! You’ve now got Docker up and running! Let’s move forward with the next steps.

## Installing Docker Desktop on MacOS

- Download the [Docker.dmg](https://desktop.docker.com/mac/main/amd64/Docker.dmg?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-mac-amd64)
- Double-click Docker.dmg to open the installer, then drag the Docker icon to the Applications folder.

![image](https://user-images.githubusercontent.com/58031337/182168948-6c331013-0d05-42ca-8f7c-5ae6696d0e29.png)

- Double-click Docker.app in the Applications folder to start Docker
- If you’ve just installed the app, Docker Desktop launches the Quick Start Guide.
- Close the quick start guide.

## Installing Docker on Linux

The following steps will guide to through the Docker installation on Ubuntu:

- Open up your Terminal
- Type the following commands:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sh get-docker.sh
```

- To test the docker installation type docker run hello-world and press enter.

You’ve now got Docker up and running!
