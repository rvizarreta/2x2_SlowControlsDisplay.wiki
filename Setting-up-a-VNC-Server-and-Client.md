This instructions will point you on how to setup a Virtual Network Computing (VNC) on one of the 2x2 servers. As an example, we will take `acd-daq05`.

## SETTING UP A SERVER ON FERMILAB MACHINE


1. First you need to ssh, let's do it using the gateway gw06. Remember to kinit before!

```bash
ssh -J {KERBEROS_PRINCIPAL}@acd-gw06.fnal.gov {KERBEROS_PRINCIPAL}@acd-daq05.fnal.gov -L 11443:localhost:443
```

2. Now, let's check if there are running VNC servers already by:

```bash
uname -a; ps -efl | grep -i Xvnc | cut -c-120
```
This will return something like:

<img width="1112" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/c8193b83-1c3d-445c-ba4e-76dea7b634c2">

Here you can see that there is one Xvnc session running: 

`0 S acdexp   2433339 2433230  0  80   0 - 50443 -      Mar14 ?        00:00:03 /usr/bin/Xvnc :1 -geometry 1280x720 -loca`

Here the important element is to catch the following portion of the line, specifically the Xserver ID ': 1' here: `/usr/bin/Xvnc :1`. To setup your own vnc you need to pick an ID number different than that number. For this example, let's pick the number 14.

3. Now let's start our own VNC server using the ID=14:

```bash
vncserver :{ID_YOU_CHOOSED} -name {KERBEROS_PRINCIPAL} -depth 24 -geometry 1920x1080 -localhost -bs
```

<img width="910" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/8b88c9aa-4fb5-4a8c-b693-1c6a51e53208">

4. Now you need to setup a VNC password, to do so just do:

```bash
vncpasswd
```

5. If you want to stop the VNC server first we need to list all the processes containing Xvnc:

```bash
ps aux | grep Xvnc
```
<img width="1401" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/c479d0b3-0b54-46fc-8bbf-303d6dce56ed">

Then just kill it by `kill {PID}`

## SETTING UP A VNC CLIENT (macOS only)

Now let's connect to the VNC server we just created from our local macOS computer.

1. To setup the ssh tunnel you first need to determine which port you are connecting. Remember the Xserver ID you selected before? For mac you just need to do the operation "5900 + {ID}", in our particular example: "5900 + 14 = 5914". This means we forward to port 5914.

```bash
ssh -v -f -KXY -N -L {ANY_LOCAL_PORT}:localhost:{5900 + ID} {KERBEROS_PRINCIPAL}@{SERVER}.fnal.gov
```
<img width="824" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/bd65cea1-450b-46f6-b9f4-7eaf823adcd5">

2. Now go to a VNC viewer application. For this case I am using [RealVNC](https://www.realvnc.com/en/connect/download/viewer/macos/) for mac. On the top panel put `localhost:{LOCAL_PORT_YOU_SELECTED}` and then you will be asked for the password we setup before.

![image](https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/dfbba0d7-3931-4647-bca7-7efadf2d248a)

3. That's it! Now you can start using the vnc session remotely. 

4. If you want to stop the vnc client you can first look for all the processes running on the port:

```bash
lsof -i :{PORT_NUMBER}
```
<img width="726" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/79d6dd3d-7142-4cc9-8409-fd46c6d83f6b">

Then just kill it by `kill {PID}`

