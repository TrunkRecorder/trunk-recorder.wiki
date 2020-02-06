Make sure you have installed the required prerequisites for your platform: [Ubuntu](https://github.com/robotastic/trunk-recorder/wiki/Ubuntu), [macOS](https://github.com/robotastic/trunk-recorder/wiki/macOS), [Arch Linux](https://github.com/robotastic/trunk-recorder/wiki/Arch-Linux). No separate building or installation is required if you are using the [docker install](https://github.com/robotastic/trunk-recorder/wiki/Docker-Install). 

In order to keep your copy of the Trunk Recorder source code free of build artifacts created by the build process, it is suggested to create a separate "out-of-tree" build directory. We will use `trunk-build` as our build directory.

Assuming you are in the desired directory to place both trunk-recorder and trunk-build folders to, perform the following...

```bash
mkdir trunk-build
git clone https://github.com/robotastic/trunk-recorder.git
cd trunk-build
cmake ../trunk-recorder
make
```

If you have a machine with 10GB or more of available RAM, with many CPU cores available, you can attach `-j` to the `make` argument. The result will be a faster compile time.

If all goes well, you should see `[100%] Built target recorder` with the `recorder` executable in the `trunk-build` directory.

### Proceed to [Running Trunk Recorder](https://github.com/robotastic/trunk-recorder/wiki/Running-Trunk-Recorder)