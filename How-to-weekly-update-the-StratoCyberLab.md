Every week as part of the [CTU Introduction to Security class](https://cybersecurity.bsy.fel.cvut.cz) we are updating the StratoCyberLab with new tools and challenges.

Note: _If you are just getting started, check the guides on how to get the StratoCyberLab up and running in our [Wiki](https://github.com/stratosphereips/stratocyberlab/wiki/)._

If you already have the StratoCyberLab up and running, follow the next steps to update it:

```bash
:~$ cd stratocyberlab/
:~$ 
:~$ # Let's pull the latest changes from the StratoCyberLab GitHub repository
:~$ git pull
:~$ 
:~$ # Let's start (or restart) the StratoCyberLab making sure it uses the latest images
:~$ docker compose up -d --build --force-recreate
```

## How do I know if I'm on the last version of the StratoCyberLab?

To know if you are in the last version of the StratoCyberLab, check the top right corner of the dashboard in the UI. If the component is red, click on it and follow the instructions to update.
