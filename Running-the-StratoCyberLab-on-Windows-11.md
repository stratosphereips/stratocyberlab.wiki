## Requirements
The StratoCyberLab runs using docker and docker-compose. To install Docker on Ubuntu, follow the latest instructions at the [Docker Official Page](https://docs.docker.com/desktop/install/windows-install/).

```bash
C:\Users\YourUsername> # Check that the docker version is >20.10
C:\Users\YourUsername> docker --version
```

Git is the next requirement. To install Git on Windows, check the [Git Installation Guide](https://git-scm.com/download/win). 
```bash
C:\Users\YourUsername> # Check git is installed
C:\Users\YourUsername> git --version
```

## Configure Git to handle well line terminators

```bash
C:\Users\YourUsername> git config --global core.autocrlf false
C:\Users\YourUsername> git config --global core.eol lf
```

## Clone the repository

To get started, clone the repository to your favourite destination:

```bash
C:\Users\YourUsername> git clone https://github.com/stratosphereips/stratocyberlab.git
C:\Users\YourUsername> cd stratocyberlab
``` 

## Start the StratoCyberLab

Before doing the following steps make sure the Docker engine/daemon is running. You need to open the Docker Desktop application (.exe) and run the engine.
Or execute the following command in the Windows PowerShell:
```bash
& 'C:\Program Files\Docker\Docker\Docker Desktop.exe'
```

We use docker compose to start the containers:

```bash
C:\Users\YourUsername\stratocyberlab> docker compose up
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

## Did we miss something?

If we miss some instructions, please open an issue or do a PR. Thanks for helping the StratoCyberLab grow and be better!