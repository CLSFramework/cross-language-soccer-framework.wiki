
## How To Use The Framework?

To run a normal soccer simulation 2D game without using the proxy, you need to run the Soccer Simulation Server (RCSSServer) and the Soccer Simulator Monitor (RCSSMonitor). The Soccer Simulation Server will host the game, and the Soccer Simulator Monitor will display the game. Also, you need to run two teams to play the game. Each team should have a coach and eleven players.

To run a game by using the framework, you need to run the Soccer Simulation Server to host a game, the Soccer Simulator Monitor, Soccer Simulation Proxy, and a Playmaker Server. We provide some different solution to build, install, and run these components on Linux(Ubuntu) [Build From Source, AppImage, Docker] and Windows[WSL, Docker]. Also, there are some solutions that you can run some of the components together.

# Build, install, and run each component separately

This solution is the best for developers who want to modify the source code of each component. So, you have to build and install RoboCup Soccer Simulation Server, Soccer Simulation Proxy, and Playmaker Server separately.

## Soccer Simulation Server

### Build from source, install, and run (Linux, WSL)

To install the Soccer Simulation Server, you can follow the instructions provided in the [repository](https://github.com/rcsoccersim/rcssserver).

```bash
sudo apt update
sudo apt install build-essential automake autoconf libtool flex bison libboost-all-dev cmake git
git clone git@github.com:rcsoccersim/rcssserver.git
cd rcssserver
mkdir build
cd build
cmake ..
make
sudo make install
```

To run the Soccer Simulation Server, you can use the following command:

```bash
rcssserver
```

Be aware that the log files of the Soccer Simulation Server will be saved in the current directory.

Also, you can change configuration of the Soccer Simulation Server from "~/.rcssserver/server.conf" file.
For example, you can change the following parameters:

- server::synch_mode, to change the mode of the server to synchronous or asynchronous. If the synch_mode is true, the server wait to receive actions from all agents before going to the next cycle.

- server::auto_mode, to change the mode of the server to auto or manual. If the auto_mode is true, the server will start the game automatically.

- server::fullstate_l, to change the fullstate mode of the server. If the fullstate_l is true, the server will send the fullstate information (without noise) to the agents.

### Use AppImage (Linux, WSL)

You can download the AppImage of the Soccer Simulation Server from the #### and run it.

```bash
```

- Changing configuration is same as the build from source.

### Use Docker (Linux, WSL, Windows)

## Soccer Simulator Monitor

### Build from source, install, and run (Linux, WSL)

```bash
sudo apt update
sudo apt install build-essential qt5-default libfontconfig1-dev libaudio-dev libxt-dev libglib2.0-dev libxi-dev libxrender-dev git
git clone git@github.com:rcsoccersim/rcssmonitor.git
cd rcssmonitor
mkdir build
cd build
cmake ..
make
sudo make install
```

To run the Soccer Simulator Monitor, you can use the following command:

```bash
rcssmonitor
```

- if you installed the monitor on WSL, you need to install an X server on Windows.

### Use AppImage (Linux, WSL)

You can download the AppImage of the Soccer Simulator Monitor from the #### and run it.

```bash
```

## Soccer Window 2

The [Soccer Window 2](https://github.com/helios-base/soccerwindow2) is a monitor for Soccer Simulation Server, but it is more power full than the Soccer Simulator Monitor. You can use it to monitor the game and also to control the game, also the agents can connect to the Soccer Window 2 to show logs and debug information.

### Build from source, install, and run (Linux, WSL)

Follow the instructions provided in the [repository](https://github.com/helios-base/soccerwindow2).

### Use AppImage (Linux, WSL)

You can download the AppImage of the Soccer Window 2 from the #### and run it.

```bash
```

## Soccer Simulation Proxy

### Build from source, install, and run (Linux, WSL)

To build the soccer simulation proxy, you need to install the following dependencies:

#### LibRCSC

```bash
git clone git@github.com:helios-base/librcsc.git
cd librcsc
git checkout 19175f339dcb5c3f61b56a8c1bff5345109f22ef
mkdir build
cd build
cmake ..
make
make install
```

#### gRPC - follow the instructions provided in the [repository](https://grpc.io/docs/languages/cpp/quickstart/)

```bash
export MY_INSTALL_DIR=$HOME/.local
mkdir -p $MY_INSTALL_DIR
export PATH="$MY_INSTALL_DIR/bin:$PATH"
sudo apt install -y build-essential autoconf libtool pkg-config
git clone --recurse-submodules -b v1.62.0 --depth 1 --shallow-submodules https://github.com/grpc/grpc
cd grpc/
mkdir -p cmake/build
pushd cmake/build
cmake -DgRPC_INSTALL=ON       -DgRPC_BUILD_TESTS=OFF       -DCMAKE_INSTALL_PREFIX=$MY_INSTALL_DIR       ../..
make -j 4
make install
```

then, add the following lines at the end of $HOME/.bashrc

```bash
export MY_INSTALL_DIR=$HOME/.local
export PATH="$MY_INSTALL_DIR/bin:$PATH"
```

then, run the following command

```bash
source $HOME/.bashrc
```

To test grpc, go to grpc directory (in this example it is in $HOME/grpc) and run the following commands:

```bash
cd examples/cpp/helloworld
mkdir -p cmake/build
cd cmake/build/
cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../..
make
run ./greeter_server in one tab
run ./greeter_client in another tab
```

#### SoccerSimulationProxy

```bash
git clone git@github.com:Cyrus2D/SoccerSimulationProxy.git
cd SoccerSimulationProxy
mkdir build
cd build
cmake ..
make
```

Troubleshooting

If you saw an error about the different version of GRpc
You should delete src/grpc/service.pb.cc and src/grpc/service.pb.h
Then, generate them again by going to the base root directory and

```bash
cd grpc/proto
protoc --proto_path=. --cpp_out=../../src/grpc/ --grpc_out=../../src/grpc/ --plugin=protoc-gen-grpc=$HOME/.local/bin/grpc_cpp_plugin service.proto
```

To run the Soccer Simulation Proxy, you can use the following command: (You should run the Soccer Simulation Server and a PlayMaker Server before running the Soccer Simulation Proxy)

```bash
cd build/bin
./start.sh
```

To run the Soccer Simulation Proxy in debug mode, you can use the following command:

```bash
cd build/bin
./start-debug.sh
```

To run the Soccer Simulation Proxy with different configuration, you can pass the following parameters to start.sh or start-debug.sh:

- -h, --host HOST              >>> specifies server host (default: localhost)"
- -p, --port PORT              >>> specifies server port (default: 6000)"
- -P  --coach-port PORT        >>> specifies server port for online coach (default: 6002)"
- -t, --teamname TEAMNAME      >>> specifies team name"
- -n, --number NUMBER          >>> specifies the number of players"
- -u, --unum UNUM              >>> specifies the uniform number of players"
- -C, --without-coach          >>> specifies not to run the coach"
- -f, --formation DIR          >>> specifies the formation directory"
- --team-graphic FILE          >>> specifies the team graphic xpm file"
- --offline-logging            >>> writes offline client log (default: off)"
- --offline-client-mode        >>> starts as an offline client (default: off)"
- --debug                      >>> writes debug log (default: off)"
- --debug_DEBUG_CATEGORY       >>> writes DEBUG_CATEGORY to debug log"
- --debug-start-time TIME      >>> the start time for recording debug log (default: -1)"
- --debug-end-time TIME        >>> the end time for recording debug log (default: 99999999)"
- --debug-server-connect       >>> connects to the debug server (default: off)"
- --debug-server-host HOST     >>> specifies debug server host (default: localhost)"
- --debug-server-port PORT     >>> specifies debug server port (default: 6032)"
- --debug-server-logging       >>> writes debug server log (default: off)"
- --log-dir DIRECTORY          >>> specifies debug log directory (default: /tmp)"
- --debug-log-ext EXTENSION    >>> specifies debug log file extension (default: .log)"
- --fullstate FULLSTATE_TYPE   >>> specifies fullstate model handling"
- --g-ip GRPC IP               >>> specifies grpc IP (default: localhost)"
- --g-port GRPC PORT           >>> specifies grpc port (default: 50051)"
- --diff-g-port                >>> specifies different grpc port for each player (default: false)"
- --gp20                       >>> add 20 to GRPC Port if team run on right side (default: false)"

### Use AppImage (Linux, WSL)

You can download the AppImage of the Soccer Simulation Proxy from the #### and run it.

```bash
```

### Use Docker (Linux, WSL, Windows)

## Playmaker Server (PYTHON)

You can run the Python Playmaker Server in many different ways. In this page we will show you how to run the Playmaker Server by using Python. You can find more ways to run the Playmaker Server in the [repository](https://github.com/Cross-Language-Soccer-Framework/playmaker-server-python).

### Run the Playmaker Server by using Python

```bash
sudo apt update
sudo apt install git python3 python3-pip
git clone git@github.com:Cyrus2D/PlaymakerServer-Python.git
cd PlaymakerServer-Python
pip3 install -r requirements.txt
python3 grpc_server.py
```

After running the Playmaker Server, you can run the Soccer Simulation Proxy to connect to the Playmaker Server.

### Run the Playmaker Server and the Soccer Simulation Proxy together

You can run the Playmaker Server and the Soccer Simulation Proxy together by using the following command: (To run the Playmaker Server, you need to install the Python Playmaker Server dependencies)

```bash
./start-team.sh
```

This bash file will run the Soccer Simulation Proxy (AppImage file in SoccerSimulationProxyBin directory) and the Playmaker Server together. You can use this approach to participate in RoboCup competitions.

## Related Repositories

- [Soccer Simulation Server](https://github.com/rcsoccersim/rcssserver)
- [SoccerSimulationProxy](https://github.com/Cross-Language-Soccer-Framework/soccer-simulation-proxy)
- [PlaymakerServer-CSharp](https://github.com/Cross-Language-Soccer-Framework/playmaker-server-csharp)
- [PlaymakerServer-Python](https://github.com/Cross-Language-Soccer-Framework/playmaker-server-python)
- [PlaymakerServer-NodeJs](https://github.com/Cross-Language-Soccer-Framework/playmaker-server-nodejs)
