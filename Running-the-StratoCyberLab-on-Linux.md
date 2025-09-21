## Requirements
The StratoCyberLab runs using docker and docker-compose. To install Docker on Linux, follow the latest instructions at the [Docker Official Page](https://docs.docker.com/engine/install/).

```bash
:~$ # Check that the docker version is >20.10
:~$ docker --version
```

Git is the next requirement. To install Git on Ubuntu, check the [Git Installation Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). 
```bash
:~$ # Check git is installed
:~$ git --version
```


## Clone the repository

To get started, clone the repository to your favourite destination:

```bash
:~$ git clone https://github.com/stratosphereips/stratocyberlab.git
:~$ cd stratocyberlab
``` 

## Build and Pull the Docker images

There are three components of the StratoCyberLab:
1. HackLab: docker image with the tools to run tools and solve the challenges
2. LLM Assistant: uses ollama docker image to assist in resolving the challenges and exercises
3. Dashboard: web app to manage the challenges, access the hacklab through WebSSH, and load the LLM Assistant

Overall, make sure you have around 4GB of free space (and optionally at-least 2GB for the local LLM model depending on your choice).

```bash
:~/stratocyberlab$ # Build the docker images
:~/stratocyberlab$ docker compose build
:~/stratocyberlab$ 
:~/stratocyberlab$ # Download the external docker images
:~/stratocyberlab$ docker compose pull
:~/stratocyberlab$ 
:~/stratocyberlab$ # Check images were build. Output is only an example and can differ.
:~/stratocyberlab$ docker image ls
REPOSITORY                 TAG       IMAGE ID       CREATED         SIZE
stratocyberlab-dashboard            latest    86b3c28ae4d2   9 minutes ago    654MB
stratocyberlab-hackerlab            latest    6dfe4273dacf   10 minutes ago   266MB
ollama/ollama                       latest    0f2f3f67bca4   19 hours ago     1.98GB
```

## Start the StratoCyberLab

We use docker compose to start the containers:

```bash
:~/stratocyberlab$ docker compose up
```

When the dockers are up, a banner should be shown on the terminal:
```bash
dashboard  |
dashboard  |  ____  _             _         ____      _               _          _
dashboard  | / ___|| |_ _ __ __ _| |_ ___  / ___|   _| |__   ___ _ __| |    __ _| |__
dashboard  | \___ \| __| '__/ _` | __/ _ \| |  | | | | '_ \ / _ \ '__| |   / _` | '_ \
dashboard  |  ___) | |_| | | (_| | || (_) | |__| |_| | |_) |  __/ |  | |__| (_| | |_) |
dashboard  | |____/ \__|_|  \__,_|\__\___/ \____\__, |_.__/ \___|_|  |_____\__,_|_.__/
dashboard  |                                    |___/
dashboard  |         |  RUNNING, NAVIGATE TO http://127.0.0.1/ IN YOUR BROWSER |
dashboard  |         +----------------------------------------------------------+
```

## Accessing the StratoCyberLab Dashboard

The dashboard should be accessible at the address specified in the banner, as shown above. Upon opening the web page, you should see the dashboard. The challenges are on the left. The LLM assistant is on the right. Access the HackLab docker by clicking on the arrow at the bottom of the page. The following screenshot is illustrative and may change in future versions.

<img width="1676" alt="image" src="https://github.com/user-attachments/assets/ff120390-da63-4bb1-a41b-599b0154283e">

## Hello World Challenge

To ensure things are working, head to the `Hello World` challenge and click on Start, and complete the submission test:
<img width="1674" alt="image" src="https://github.com/user-attachments/assets/df62dbec-b92d-43a7-9d73-ca059a259835">

## Did we miss something?

If we miss some instructions, please open an issue or do a PR. Thanks for helping the StratoCyberLab grow and be better!