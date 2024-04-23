tozih kholase
>definition
run = server , monitor, proxy, python

simple way to run
if you want to participate in a competition ./start-team.sh
(in competition each player should connect to one server)

run server > server wiki
run proxy > proxy wiki

algorithm sample team

other sample project:
link to gym
high level

## Playmaker Server (PYTHON)

You can run the Python Playmaker Server in many different ways. In this page we will show you how to run the Playmaker Server by using Python. You can find more ways to run the Playmaker Server in the [repository](https://github.com/CLSFramework/playmaker-server-python).

### Run the Playmaker Server by using Python

```bash
sudo apt update
sudo apt install git 
sudo apt install python3 python3-pip # or use conda, virtualenv, etc.
git clone git@github.com:CLSFramework/playmaker-server-python.git
cd playmaker-server-python
pip3 install -r requirements.txt
./generate.sh
cd sample-high-level-team # or cd sample-low-level-team
python3 server.py
```

After running the Playmaker Server, you can run the Soccer Simulation Proxy to connect to the Playmaker Server.

### Run the Playmaker Server and the Soccer Simulation Proxy together

You can run the Playmaker Server and the Soccer Simulation Proxy together by using the following command: (To run the Playmaker Server, you need to install the Python Playmaker Server dependencies)

```bash
./start-team.sh
```

This bash file will run the Soccer Simulation Proxy (AppImage file in SoccerSimulationProxyBin directory) and the Playmaker Server together. You can use this approach to participate in RoboCup competitions.
