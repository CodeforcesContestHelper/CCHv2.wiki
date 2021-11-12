你可以直接下载 Releases 中的压缩文件，在解压后直接运行 CodeForces Contest Helper v2 的可运行文件。由于这个软件正处于开发阶段，难免会遇到一些 bug，此时我在每次修改完后都会传上 dev 分支。所以接下来将会说一下如何用源代码进行下载安装。

1. 前往 [NW.js 镜像](https://npm.taobao.org/mirrors/nwjs/)，拉到最下面找到最新的版本，点开后会看到若干个文件。我们选择以下五个中符合自己系统的版本进行下载，随后解压。

```
nwjs-[版本号]-linux-ia32.tar.gz
nwjs-[版本号]-linux-x64.tar.gz
nwjs-[版本号]-osx-x64.zip
nwjs-[版本号]-win-ia32.zip
nwjs-[版本号]-win-x64.zip
```

2. 前往 dev 分支或者[洛谷私题仓库](https://www.luogu.com.cn/problem/U173674)下载 CCHv2 的源代码，在电脑上解压。

3. 如果你是 Windows 或者 Linux 用户，可以直接将源代码文件夹拖到第一步下载好的 nw.exe(nw) 中运行。或者，你可以在命令行中输入 `nw.exe Codeforces_Contest_Helper_v2所在文件夹` 运行。

4. 如果你是 MacOS 用户，可以将 nwjs 文件放在源代码所在目录中，右键 index.html，选择用其他方式打开，在其中选择 nwjs 并且忽略警告。

在成功运行后，你可以将 CCHv2 固定在任务栏，方便下次打开。如果你使用的是本地编译源代码的方式，在每次小 bug 更新的时候，你也可以很方便的进行更新，只需要把 CCHv2 文件夹的内容替换即可。

**如果你启动失败了，记得去任务管理器结束 nwjs 进程！**