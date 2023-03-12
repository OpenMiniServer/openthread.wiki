Welcome to the openthread wiki!
Cross-platform multi-threaded design!Three designed pattern: Await pattern, Worker pattern and Actor pattern.
OpenThread is the most comfortable cross-platform multi-threaded concurrent library. 

Using elegant methods to create threads, manage threads and communicate between threads to achieve multi-core concurrency. 

OpenThread has no dependencies and is designed for all platforms with only two source files, making it easy for beginners to play with C++ multi-threading development. 

**The OpenLinyou project designs a cross-platform server framework. Write code in VS or XCode and run it on Linux without any changes, even on Android and iOS.**
OpenLinyou：https://github.com/openlinyou

## Cross-platform support 
Designed for cross-platforms such as Windows and Linux.

## Compilation and execution
Please install the cmake tool and use it to build the project. It can be compiled and run on VS or Xcode. 

Source code: https://github.com/openlinyou/openthread
```
# Clone the project
git clone https://github.com/openlinyou/openthread
cd ./openthread
# Create a build project directory
mkdir build
cd build
# If it is win32, openthread.sln will appear in this directory. Click it to start VS for coding and debugging.
cmake ..
make
./helloworld
```

## All source files
+ src/openthread.h
+ src/openthread.cpp

## Technical Features
The technical features of OpenThread: 

1. Cross-platform design that provides a unified pthread interface for Linux. 

2. Thread pool management uses smart pointers and lock-free maps to achieve efficient access to thread objects.

3. Each thread has its own message queue. Messages are atomically locked when placed in the queue, while reading from the message queue is a lock-free operation. This ensures efficient exchange of information between threads. 

4. Thread interaction data is managed using smart pointers to achieve automated memory management without worrying about memory leaks.

5. Three major design patterns for multithreading: Await pattern, Worker pattern and Actor pattern.

## Three major design patterns for multithreading development

1. Await pattern. Two threads, one thread requests the other thread and blocks waiting; the other thread receives the request and returns data to wake up the first thread; the first thread wakes up and continues execution with the data.

2. Worker pattern. Suitable for clients, create a certain number of worker threads to form a factory and provide a unique interface service to the outside.

3. Actor pattern. Suitable for servers, one thread per Actor, different Actors are responsible for different functions.