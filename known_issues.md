# Known issues

## boost_thread-mt error during cmake

### Reason

Boost C++ library version 1.54 had the -mt versions of the libs removed, so the linker is not able to find them

### Solution

Remove "-mt" from  /src/hive-worker/CMakeLists.txt  at line number 7:
<pre>
(find_package(Boost 1.53 REQUIRED COMPONENTS system filesystem thread-mt))
</pre>

## lOpenCl missing during the build

### Reason

You are missing the libOpenCL.so

### Solution

* You need to install the nvidia cuda toolkit that will provide the OpenCL library.
<pre>
sudo apt-get install nvidia-cuda-toolkit
</pre>

* Make sure you have enabled the proprietary drivers on your system.

## Missing some SSL/Crypto constants during build

### Reason

SSL and Crypto libraries are not linked during the build so you need to include them

### Solution

You need to add the following flags:
<pre>
-lcrypto -lssl
</pre>

To the following files:
<pre>
/src/build/hive-worker/CMakeFiles/DataMerger.dir/link.txt
/src/build/hive-worker/CMakeFiles/DataPartitioner.dir/link.txt
/src/build/hive-worker/CMakeFiles/DataProcessor.dir/link.txt
/src/build/hive-worker/CMakeFiles/DataServerTester.dir/link.txt
</pre>
