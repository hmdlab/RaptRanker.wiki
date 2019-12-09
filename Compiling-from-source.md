## Requirements
RaptRanker needs C++ compiler, CMake, and Boost Libraries. 
We checked under the following versions.


- OS : CentOS 7.5.1804, macOS Mojave 10.14.5
- C++ compiler : g++ 5.5.0, clang 10.0.1
- CMake : 3.13.4, 3.14.2
- Boost : 1.69.0, 1.71.0

## Installation
Download or clone the latest version sources, and build with CMake.

```
git clone 
https://github.com/hmdlab/RaptRanker.git
cd RaptRanker
mkdir build
cd build
cmake ..
make
```

## Trouble shooting
`$ warning: This header is deprecated. Use <boost/integer/integer_log2.hpp> instead.` may occur during make. This warning occurs in third-party source code. For now RaptRanker works, so please ignore it.