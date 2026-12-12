# AppVeyor RDP with Ngrok
A method similar to the GitHub RDP but with AppVeyor

## Disclaimer
- I did test this on my self-hosted environment, not the actual AppVeyor cloud.
- If you get banned, don't blame me. This is at your own risk
- If you wanna promote this method, GIVE ME CREDITS!!

## How to use
1. Import the code to GitHub
2. [Sign up for a free AppVeyor account](https://ci.appveyor.com/signup) with **GitHub** (remember to change the dropdown from trial to free)
3. On the projects screen, press **New Project**
4. Select GitHub, then on your repo click **Add**
5. Modify the ``run.cmd`` file adding your Ngrok auth token
6. Let it build the commit, a machine on Ngrok should appear and you should be able to connect

## Default Credentials
- Username: ``appveyor``
- Password: ``P@ssw0rd!``
- You can change the password by editing the ``run.cmd`` file