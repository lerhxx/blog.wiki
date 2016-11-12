安装 MongoDB 的推荐方法是使用 Node.js 2.0 驱动的 NPM（包管理工具）安装项目中的依赖。

## MongoDB 驱动

通过 `npm init` 初始化项目之后，你可以使用以下命令安装 MongoDB 驱动和它的依赖项。

```
npm install mongodb --save
```
这行命令会下载 MongoDB 驱动并将依赖项添加到 package.json 文件中。

## 疑难解答

MongoDB 驱动由以下几个包组成：
* mongodb-core
* bson
* kerberos
* node-gyp

`kerberos` 是唯一的内置扩展。这是 `mongodb` 模块的一个 `peer dependency`。这意味着如果你使用 `kerberos`时，需要添加 kerberos 模块到模块依赖中。

如果你使用 **NPM 2.0** 或者更早版本的 NPM，并且你没有在模块的作为依赖项定义它时，将提示你下载并搭建 `kerberos` 模块。**NOM 3.0**及往后的 NPM 版本不会提示搭建 `kerberis` 模块，而是在安装日志中输出类似以下的警告。
```
npm WARN EPEERINVALID mongodb-core@1.2.21 requires a peer of kerberos@~0.0 but none was installed.
```
意思是驱动器不能解决 `peer dependency`。但是不用担心。如果你想使用 `kerberos`， 只需要添加 `kerberos`模块，可以通过以下方式添加到 package.json。

```
npm install kerberos@0.0.x
```
`kerberos` 包是一个 C++ 的扩展，需要在系统中安装搭建环境。你必修搭建 Node.js，它能够编译和安装 `kerberos` 模块。此外， `kerberos` 模块需要 MIT Kerberos 包能够在UNIX操作系统中正确编译。请咨询UNIX操作系统的软件包管理器需要安装什么库。
```
重要
Windows 已经包含了 Kerberos 身份认证的 SSPI API。因此，你需要安装一个完整的编译器工具链，使用 Visual Studio 正确安装 Kerberos 扩展。
```

## 在 UNIX 中诊断

如果你没有构建基础要素它不会建立。本例中的 linux 需要 gcc 和 g++，Node.js 所有消息头和 Python。找出缺少什么最简单的方法是构建 kerberos 项目。你可以按照以下步骤构建。
```
git clone https://github.com/christkv/kerberos.git
cd kerberos
npm install
```
所有步骤完成后你已经安装了正确的工具链。如果提示找不到 node-gyp，你需要全局安装它。

```
npm install -g node-gyp
```
如果编译正确，那就继续。你现在可以尝试以下命令安装 MongoDB 驱动。

```
cd yourproject
npm install mongodb --save
```

如果还不行，那研究以下 npm 日志。在 verbose 模式中重新启动。
```
npm --loglevel verbose install mongodb
```

安装模块时将打印 npm 执行的所有步骤。

## 在 Windows 中诊断

在 Windows 中编译 `kerberos` 需要以下的编译器工具链：

* Visual Studio 2010 (do not use higher versions)
* Windows 7 64bit SDK
* Python 2.7 or higher

打开 Visual Studio 命令提示符。确保 node.exe 在路径中并且安装了 node-gyp。

```
npm install -g node-gyp
```

接着你需要手动创建项目来测试它。使用任何 git 的工具来获取报告。

```
git clone https://github.com/christkv/kerberos.git
cd kerberos
npm install
node-gyp rebuild
```

如果所有都设置正确了，驱动程序重建成功。

## 其他问题
如果 Python 安装失败，可能是 gyp 导致的。最好在服务器中建立 Node.js 以测试你的部署环境，这应该会找出损坏的软件包（会有很多损坏的软件包）。

另外，确保你的用户在 Node.js 安装模块中有写权限。