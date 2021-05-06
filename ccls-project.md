# ccls github project

Here we will use ccls github project to verify the IDE environment.

## Get the gccIDE container

Follow the instructions in [Quick Guide](README.md) section to setup the gccIDE container.

## Generate the compile_commands.json file

```sh
% git clone https://github.com/MaskRay/ccls.git
% cd ccls
% cmake -H. -BDebug -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=YES
% ln -s Debug/compile_commands.json .
```

## Use the following .ccls file

Copy and pase the following content into .ccls file.

```sh
clang
%cpp -std=c++17
%h -x c++-header
-I
/home/ide/proj/ccls/src 
-isystem
/home/ide/proj/ccls/third_party 
-isystem
/usr/lib/llvm10/include 
-isystem
/home/ide/proj/ccls/third_party/rapidjson/include
-isystem
/usr/include/llvm10/
```

## Using the gccIDE

```sh
% pwd
/home/ide/proj/ccls
% vi 
```

- Use `ctrl-ww` to open the `main.cc` file.
- Now, you can test the code completion and find definition/declaration.
