# 欢迎来到Nodecat🎉

## Nodecat是什么？

**Nodecat**是一个为*Napcat的Websocket服务器*开发的客户端，简化了Napcat的使用

## 我该怎么用Nodecat？
1. 首先，你需要安装Napcat，如果没有安装，可以到[NapcatQQ仓库](https://github.com/NapNeko/NapCatQQ)安装Napcat
2. 启动Napcat，这里不做赘述
3. 通过WebUI或编辑JSON来启动一个WebSocket服务器
4. 编辑Nodecat中的`config.json`，修改token和url为Napcat服务端的值
5. 运行`nodecat.js`文件，启动Nodecat即可监听消息

## 我要怎么基于开发Nodecat？
**Nodecat**的功能都是基于插件的，因此需要编写插件来添加功能
> ⚠️因为目前开发阶段初期，因此插件系统很简陋，同时不提供插件的Wiki直到完成度较高时