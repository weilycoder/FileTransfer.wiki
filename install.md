# 下载程序

提供三种下载途径，其中前两种途径需要你首先下载 [Python](https://www.python.org/)。

其中，注意服务端启动需要 Python3.7 及以上版本，客户端启动只需 Python3.6 以上版本；启动失败可能可以通过修改源文件解决，但我不会主动提供向下兼容。

## pip 下载

目前，这是推荐下载方式。

为了测试程序，我将文件打包上传到了 [Test PyPI](https://test.pypi.org/)，你可以简单地启动命令提示符，运行

```cmd
pip install -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ weily-FileTransfer
```

来获取程序。

你可以将 `https://pypi.org/simple/` 换成你常用的 PyPI 镜像站。

> 有点臃肿，是不是？这是因为在项目中引入了 `tomlkit` 库解析 toml；如果项目能多得到一些 Star，我会考虑将它加入 PyPI，这将让下载命令变得十分简洁：`pip install weily-FileTransfer`

若你使用这种方法下载，其他页面中的 `<filename>` 可以看成 `python -m weily-FileTransfer`。

注意只需 Python 3.6 以上即可下载，但服务端需要 Python 3.7 以上才能启动。

## Release 界面下载 .pyz 文件

访问 [Release 界面](https://github.com/weilycoder/FileTransfer/releases) 下载最新版。

若你使用这种方法下载，其他页面中的 `<filename>` 就是你下载的文件路径，请注意加上 `.pyz` 后缀名。

## Release 界面下载 .exe 文件

文件的运行环境是 Python 3.8（CPython，已经打包进 `.exe`），必须在 Windows 7 以上版本、64 位系统才能运行；系统动态链接库（`.dll`）不全也可能导致无法启动。如果你有其他需求，请自行编译。

访问 [Release 界面](https://github.com/weilycoder/FileTransfer/releases) 下载最新版。

若你使用这种方法下载，其他页面中的 `<filename>` 就是你下载的文件路径。

## 主界面下载

当然，你可以在主界面下载最新开发版，这里不再细致描述。
