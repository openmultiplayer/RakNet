# RakNet 2.52
This is a modified version of RakNet 2.52 used in open.mp.  
Modifications are done to work with SA:MP version of RakNet with some additional security fixes and improvements.

**NOTE:** This is not taken from SA:MP leaked source code.

## Client build (work in progress)

The client configuration builds without OMP-SDK or the server source tree:

```sh
cmake -S . -B build -DOPENMP_CLIENT_BUILD=ON
cmake --build build --config Debug
```
