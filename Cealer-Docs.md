## 前期准备
为了便于理解，阅读本教程前推荐先阅读 [Cealer Dict](https://github.com/SpaceTimee/Sheas-Cealer-Droid/wiki/Cealer-Dict)

## 基础引导
### 选择浏览器
1. 点击输入框
2. 选择一个已安装的 Chromium 内核浏览器 (如果没有请安装其中一个)
3. 点击右下角按钮进入下一步

> 软件不会检测浏览器是否已安装，只要有浏览器被选择即可进入下一步，请自行确认浏览器已安装

> 该选项其实并无什么实际作用，任选其一即可在所有 Chromium 内核浏览器中生效

### 启用选项
1. 点击复制链接按钮
2. 在所选浏览器中打开复制的链接
3. 将 Enable command line on non-rooted devices 选项设置为 Enabled
4. 点击右下角按钮进入下一步

> 如果无法自动复制链接请复制这个: chrome://flags/#enable-command-line-on-non-rooted-devices

> 软件不会检测选项是否启用，只要复制链接按钮被点击即可进入下一步，请自行确认选项已启用

### 创建文件
1. 点击复制命令按钮
2. 启用设备的 开发者选项 和 USB 调试
3. 用数据线将设备连接至桌面端设备 (电脑) 并允许使用该设备调试
4. 在桌面端设备上下载对应平台的 ADB 并解压 (下载链接: https://developer.android.com/tools/releases/platform-tools#downloads)
5. 在 ADB (adb.exe) 所在目录打开终端
6. 执行复制的命令
7. 点击右下角按钮进入下一步

> 如果无法自动复制命令请复制这个: adb shell "touch /data/local/tmp/chrome-command-line && chmod 666 /data/local/tmp/chrome-command-line"

> 软件会检测文件是否存在，只有文件存在才可进入下一步，之后除非双清设备或刻意删除该文件，否则永远无需再次执行该操作

### 庆祝通关
1. 恭喜通过所有基础引导，喝杯奶茶放松一下吧
2. 按下任意按键进入主页面

> 之后启动软件会直接进入主页面

## 主页功能
### 更新规则
1. 软件每次启动时会自动检查软件更新和上游规则更新，也可以在右上角功能菜单中手动检查更新
2. 如有更新，右下角主按钮会变为更新规则按钮，点击即可更新上游规则

### 启停伪造
当右下角主按钮为 启动伪造 / 停止伪造 按钮时，点击即可 启动 / 停止 伪造

### 复制规则
点击规则右侧的复制按钮即可复制规则

### 增删规则
1. 点击右下角主按钮上方的添加按钮即可添加本地规则，规则优先级与显示顺序一致，详细规则格式参考 [Cealing Host Documentation](https://github.com/SpaceTimee/Cealing-Host/wiki/Cealing-Host-Documentation)
2. 点击本地规则右侧的删除按钮即可删除该条规则

### 搜索规则
1. 点击 上方顶端栏 或 右上角功能菜单 中的搜索规则按钮即可搜索规则
2. 点击对应搜索结果即可跳转到对应规则位置

## 其他部分
其他功能请自行探索，如有疑问多用 AI 和搜索引擎解决，如依然无法解决也欢迎加群或通过 Issue / Discussion 提问

## 不适用于
所有 网站可接受的 SNI 均被 SNI 阻断 的网站