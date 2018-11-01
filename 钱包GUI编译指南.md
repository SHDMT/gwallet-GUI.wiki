## 1. 如果你本地还没有node和git的话，下载[nodejs](https://nodejs.org/en/)和[git](https://git-scm.com/downloads)
### 从这里开始要开启科学上网模式 ###
## 2. 以管理员权限新打开powershell，输入如下命令，安装python2.7.x和visual studio的编译工具集
注：时间较长请耐心等待，如有电脑重新启动，请再次执行这一步！
```
npm --vs2015 install --global windows-build-tools
```
## 3. **新开**一个命令提示符窗口,下载gwallet-gui源码:
注：一定要重新打开一个cmd，否则上步安装的python不能生效
```
git clone https://github.com/SHDMT/gwallet-GUI.git
cd gwallet-GUI
git checkout release-0.1
```

## 4. 运行如下命令安装gwallet-gui的包依赖
```
npm install
```

## 5. 运行如下命令，从新编译一下electron所需要的sqlite3包。
```
npm run rebuild
```
## 6. 运行如下命令，启动gwallet-gui。
```
npm start
```
