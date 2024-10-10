Every week as part of the [CTU Introduction to Security class](https://cybersecurity.bsy.fel.cvut.cz) we are updating the StratoCyberLab with new tools and challenges.

Note: _If you are just getting started, check the guides on how to get the StratoCyberLab up and running in our [Wiki](https://github.com/stratosphereips/stratocyberlab/wiki/)._

If you already have the StratoCyberLab up and running, follow the next steps to update it:

```bash
:~$ cd stratocyberlab/
:~$ 
:~$ # Let's pull the latest changes from the StratoCyberLab GitHub repository
:~$ git pull
:~$ 
:~$ # Let's use the latest code to build the new docker images
:~$ docker compose build
:~$ 
:~$ # Let's start (or restart) the StratoCyberLab making sure it uses the latest images
:~$ docker compose up -d --build --force-recreate
```

## How do I know if I'm on the last version of the StratoCyberLab?

To know if you are in the last version of the StratoCyberLab check that you have the last local commit ID matches what you see on the web.

To know the latest commit ID locally, execute the following command: `git show --oneline -s`

The output will be something like the image shown below:
<img width="915" alt="image" src="https://github.com/user-attachments/assets/c08585fa-bfd3-4160-83df-9d751a9e0e77">

The ID on the left should match the last ID on the GitHub repository:
<img width="921" alt="image" src="https://github.com/user-attachments/assets/dcd3cb1d-9704-49c0-8bba-982c90eae2e2">
