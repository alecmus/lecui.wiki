## Using the prebuilt binaries
Prebuilt binaries can be found [here](https://github.com/alecmus/lecui/releases).

<ol>
   <li>Download the latest release. This will be a zip file under "Assets".
   <li><p>
      Extract the content of the zip folder on your computer. The extract will have three sub-directories:
      <ul>
         <li>bin - contains the binary files (dlls)
         <li>lib - contains the static library files that accompany the dlls
         <li>include - contains the include files
      </ul>
      
Below is a description of the files under the /bin directory:
<table>
  <tr>
    <th>File</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>lecui32.dll</td>
    <td>32 bit release build</td>
  </tr>
  <tr>
    <td>lecui64.dll</td>
    <td>64 bit release build</td>
  </tr>
  <tr>
    <td>lecui32d.dll</td>
    <td>32 bit debug build</td>
  </tr>
  <tr>
    <td>lecui64d.dll</td>
    <td>64 bit debug build</td>
  </tr>
</table>

The files in the /lib directory are named after the respective dlls.

   </p>
   <li><p>
      Open your Microsoft Visual Studio project's properties and for All Configurations and All Platforms set the following:
      <ul>
         <li>C/C++ -> General -> Additional Include Directories -> Edit -> New Line ... add \liblec\include
         <li>Linker -> General -> Additional Library Directories -> Edit -> New Line ... add \liblec\lib
         <li>Debugging -> Environment -> Edit ... add PATH=\liblec\bin;PATH%
      </ul>

Now you can use the library using

```C++
#include <liblec/lecui/...>
```
   </p>
</ol>

## Compiling the source code
Below is what you need to know if you need to compile the source code yourself:

### Compile-time Dependencies
The library has the following compile-time dependencies:
#### boost C++ libraries
   * assumes boost 1.72 prebuilt binaries are in C:\local\libs\boost_1_72_0
   * download prebuilt boost binaries [here](https://sourceforge.net/projects/boost/files/boost-binaries/)
   * For example, the binaries for boost 1.72 are [here](https://sourceforge.net/projects/boost/files/boost-binaries/1.72.0/)
   * For Microsoft Visual Studio 2019 you can download the file boost_1_72_0-msvc-14.2-64.exe (64 bit) and boost_1_72_0-msvc-14.2-32.exe (32 bit).
   * if the boost c++ library is installed elsewhere you will need to change the Microsoft Visual Studio project
properties under Properties - C/C++ - General - Additional Include Directories and also under
Properties - Linker - General - Additional Library Directories.

### Building
Create a folder '\liblec' and clone the repository into it such that it resides in 'liblec\lecui'. Open the Microsoft Visual Studio Solution file liblec\lecui\lecui.sln. Select Build -> Batch Build, then select the desired configurations of the given four:
1. Debug x86
2. Relese x86 (32 bit Release Build)
3. Debug x64
4. Release x64 (64 bit Release Build)

Build.

After the build is complete, three folders will be created in the \liblec directory, namely bin, lib and include. You can use these files the same way described above under "Using the prebuilt binaries".