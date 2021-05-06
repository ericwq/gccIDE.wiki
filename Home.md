Welcome to the gccIDE wiki

The difficult part of C/C++ language server is the compilation database, which records the project source code compile parameters. Different language server uses different project setup method (including compilation database). Different environment uses different project setup. Lucky, ccls and clangd share the concept of [Compilation database](https://sarcasm.github.io/notes/dev/compilation-database.html) in common. Also see [JSON Compilation Database Format Specification](https://clang.llvm.org/docs/JSONCompilationDatabase.html).

In nature, it's not a flaw of C/C++ language server, The root cause is `"include hell"` or `"header hell"`, which is inherited by C/C++ language design. Golang and Java avoid this problem.

Here is an example project, it shows how to setup the compile database for ccls and clangd. Please refer to [ccls project](/wiki/ccls-project)

The bad news is you still need to setup your by yourself. Please refer to the following guideline:

- For ccls, please refer to [Project Setup](https://github.com/MaskRay/ccls/wiki/Project-Setup).
- For clangd, please refer to [Configuration](https://clangd.llvm.org/config.html).

I am still working on the following project setup. Any update will be post here.

- [grpc/grpc](https://github.com/grpc/grpc) c/c++ project.
- [martinezjavier/ldd3](https://github.com/martinezjavier/ldd3) c project.
