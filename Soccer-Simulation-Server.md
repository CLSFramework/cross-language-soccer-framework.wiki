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
