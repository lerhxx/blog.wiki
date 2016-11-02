# Installation
# 安装

The recommended way to get started using the Node.js 2.0 driver is by using NPM (Node Package Manager) to install the dependency in your project.

推荐方法是使用 Node.js 2.0 驱动的 NPM（包管理工具）安装项目中的依赖。

## MongoDB Driver
## MongoDB 驱动

After you’ve created your project with `npm init`, you can install the MongoDB driver and its dependencies with the command:

通过 `npm init` 初始化项目之后，你可以使用以下命令安装 MongoDB 驱动和它的依赖项。

```
npm install mongodb --save
```
This will download the MongoDB driver and add a dependency entry in your package.json file.

这将下载 MongoDB 驱动并添加依赖项到 package.json 文件中。

## Troubleshooting
## 疑难解答

The MongoDB driver depends on several other packages, including:
* mongodb-core
* bson
* kerberos
* node-gyp

MongoDB 驱动由几个包组成，包括：
* mongodb-core
* bson
* kerberos
* node-gyp

The only native extension is the `kerberos` extension. This is a `peer dependency` for the `mongodb` module. This means that if you need to use `kerberos` you will need to add the kerberos module to your module’s dependencies.

`kerberos` 是唯一的内置扩展。这是 `mongodb` 的一个 `peer dependency` 模块。这意味着如果你需要使用 `kerberos`，你就需要添加 kerberos 模块到模块依赖中。

If you have **NPM 2.0** or earlier NPM will attempt to download and build the `kerberos` module if you do not have it defined as a dependency in your module. However, from **NPM 3.0** onwards NPM will not attempt to build the `kerberos` module but instead print a warning in your install log that looks something like the following.

如果你使用 **NPM 2.0** 或者更早版本的 NPM，并且你没有在模块中将它定义为依赖项，它将提示你下载并构建 `kerberos` 模块。**NOM 3.0** 不会提示构建 `kerberis` 模块，而是在安装日志中输出类似以下的警告。
```
npm WARN EPEERINVALID mongodb-core@1.2.21 requires a peer of kerberos@~0.0 but none was installed.
```
This tells you that the driver could not resolve its `peer dependency`. However, don’t worry. You only need the `kerberos` module if you intend to use `kerberos`, in which case you can add it to your package.json by doing the following:

意思是驱动器不能解决 `peer dependency`。但是不用担心。如果你想使用 `kerberos`， 你只需要 `kerberos`模块，你可以通过以下方式添加它到 package.json。

```
npm install kerberos@0.0.x
```
The `kerberos` package is a C++ extension that requires a build environment to be installed on your system. You must be able to build Node.js itself to be able to compile and install the `kerberos` module. Furthermore the `kerberos` module requires the MIT Kerberos package to correctly compile on UNIX operating systems. Consult your UNIX operating system package manager for what libraries to install.

`kerberos` 包是一个 C++ 的扩展，需要在系统中安装环境。你必修构建 Node.js，它能够编译和安装 `kerberos` 模块。此外 `kerberos` 模块需要 MIT Kerberos 包能够在UNIX操作系统中正确编译。请咨询UNIX操作系统的软件包管理器需要安装什么库。
```
IMPORTANT
Windows already contains the SSPI API used for Kerberos authentication. However, you will need to install a full compiler toolchain using Visual Studio to correctly install the kerberos extension.

Windows 已经包含了 Kerberos 身份认证的 SSPI API。因此，你需要安装一个完整的编译器工具链，使用 Visual Studio 正确安装 Kerberos 扩展。
```

## Diagnosing on UNIX
## 在 UNIX 中诊断

If you don’t have the build essentials it won’t build. In the case of linux you will need gcc and g++, Node.js with all the headers and Python. The easiest way to figure out what’s missing is by trying to build the kerberos project. You can do this by performing the following steps.

如果你没有构建基础要素它不会建立。本例中的 linux 需要 gcc 和 g++，Node.js 所有消息头和 Python。找出缺少什么最简单的方法是构建 kerberos 项目。你可以按照以下步骤构建。
```
git clone https://github.com/christkv/kerberos.git
cd kerberos
npm install
```
If all the steps complete you have the right toolchain installed. If you get node-gyp not found you need to install it globally by doing:

所有步骤完成后你已经安装了正确的工具链。如果提示找不到 node-gyp，你需要全局安装它。

```
npm install -g node-gyp
```
If it compiles correctly, you’re ready to proceed. You can now try to install the MongoDB driver with the following command:

如果编译正确，那就继续。你现在可以尝试以下命令安装 MongoDB 驱动。

```
cd yourproject
npm install mongodb --save
```

If it still fails the next step is to examine the npm log. Re-run the command in verbose mode.

如果还不行，那研究以下 npm 日志。在 verbose 模式中重新启动。
```
npm --loglevel verbose install mongodb
```

This will print out all the steps npm is performing while trying to install the module.

安装模块时将打印 npm 执行的所有步骤。

## Diagnosing on Windows
## 在 Windows 中诊断

A compiler toolchain known to work for compiling `kerberos` on Windows is the following:

在 Windows 中编译 `kerberos` 需要以下的编译器工具链：

* Visual Studio 2010 (do not use higher versions)
* Windows 7 64bit SDK
* Python 2.7 or higher

Open Visual Studio command prompt. Ensure node.exe is in your path and install node-gyp.

打开 Visual Studio 命令提示符。确保 node.exe 在路径中并且安装了 node-gyp。
```
npm install -g node-gyp
```

Next you will have to build the project manually to test it. Use any tool you use with git and grab the repo.

接着你需要手动创建项目来测试它。使用任何 git 的工具来获取报告。

```
git clone https://github.com/christkv/kerberos.git
cd kerberos
npm install
node-gyp rebuild
```

This should rebuild the driver successfully if you have everything set up correctly.

如果所有都设置正确了，驱动程序重建成功。

## Other possible issues
## 其他问题
If Python is installed incorrectly, it can cause problems for gyp. It’s a good idea to test your deployment environment first by trying to build Node.js itself on the server in question, as this should unearth any issues with broken packages (and there are a lot of broken packages out there).

如果 Python 安装失败，可能是 gyp 导致的。最好在服务器中建立 Node.js 以测试你的部署环境，这应该会找出损坏的软件包（会有很多损坏的软件包）。

Another thing is to ensure your user has write permission to wherever the Node.js modules are being installed.

另外，确保你的用户在 Node.js 安装模块中有写权限。