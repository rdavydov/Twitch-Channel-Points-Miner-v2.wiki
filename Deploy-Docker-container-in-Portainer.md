1. create a folder in your home directory (e.g. "twitch")
2. create sub-folders "analytics", "cookies" and "logs"
3. create file "run.py" and use template from: https://github.com/rdavydov/Twitch-Channel-Points-Miner-v2/blob/3bafaf1be3960e37b370ccfd0207a12c5c420d07/example.py
4. log into Portainer
5. click Containers on the left menu
<img width="263" alt="container" src="https://user-images.githubusercontent.com/61943052/224624574-45f650d6-547d-4f67-a1cb-371e8215fc68.png">

6.click add container

<img width="402" alt="add container" src="https://user-images.githubusercontent.com/61943052/224624802-b7a6233b-1eb0-4311-8618-039b94d8cbcf.png">

7. Choose a name (e.g. twitch) and copy "rdavidoff/twitch-channel-points-miner-v2" into image

<img width="982" alt="name" src="https://user-images.githubusercontent.com/61943052/224625311-ad904346-0505-44cd-b34a-ae3268b7d5dc.png">

8. scroll down to "Network ports configuration" click "publish a new network port" and type in 

<img width="920" alt="port" src="https://user-images.githubusercontent.com/61943052/224625736-0ef99689-2733-41c9-96de-8c371ad8a6e1.png">

9. scroll down to Advanced container settings and choose "Console Interactive & TTY (-i -t)"

<img width="418" alt="logging" src="https://user-images.githubusercontent.com/61943052/224626007-b87fa34f-ca68-4226-af28-1fbefe5bd03f.png">

10. go to tab "volumes" and type in the following directories (change if your path differs)

<img width="727" alt="volumes" src="https://user-images.githubusercontent.com/61943052/224626414-dd830547-7e59-45c2-ad1a-61d117cb11df.png">

11. click "Deploy the container"

<img width="318" alt="deploy" src="https://user-images.githubusercontent.com/61943052/224626582-085cebd9-2caa-471a-81b9-542c23423b3f.png">

# Accessing Analytics
it might be worth trying to set the analytics to run on 0.0.0.0 port 5000 that what i have mine set to after seeing other people having issues with using 127.0.0.1

also make sure that when you are connecting to the UI you are connecting with the containers IP since i assume it isn't considered local to the machine

_Originally posted by @ikeman2003 in https://github.com/rdavydov/Twitch-Channel-Points-Miner-v2/issues/221#issuecomment-1483965484_