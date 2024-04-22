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
git clone git@github.com:CLSFramework/soccer-simulation-proxy.git
cd soccer-simulation-proxy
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
