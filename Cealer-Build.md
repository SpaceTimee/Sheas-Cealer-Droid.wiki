## 0. 前期准备
1. 安装较新版本的 [Windows](https://www.microsoft.com/zh-cn/software-download) & [Visual Studio](https://visualstudio.microsoft.com/zh-hans/downloads) & [.Net9 开发环境](https://dotnet.microsoft.com/zh-cn/download/dotnet/9.0) 并适当配置
2. 克隆本项目

> <details>
>   <summary>步骤 2 的 cmd 指令</summary>
>   
>   ```cmd
>   git clone https://github.com/SpaceTimee/Sheas-Cealer-Droid.git
>   cd Sheas-Cealer-Droid
>   ```
> </details>

> <details>
>   <summary>步骤 2 的 bash 指令</summary>
>   
>   ```bash
>   git clone https://github.com/SpaceTimee/Sheas-Cealer-Droid.git
>   cd Sheas-Cealer-Droid
>   ```
> </details>

## 1. 填充 Sheas-Core.dll & Ona-Core.dll
1. 安装对应版本的 [Sheas Cealer](https://github.com/SpaceTimee/Sheas-Cealer)
2. 在安装目录下找到 Sheas-Core.dll 和 Ona-Core.dll
3. 在 Cealer 项目的依赖项中引用这些文件

> <details>
>   <summary>步骤 2, 3 的 cmd 替代指令 (修改 &lt;Path&gt; 为 Sheas Cealer 安装目录)</summary>
>   
>   ```cmd
>   mkdir ..\Sheas-Core\bin\Release\net8.0
>   copy <Path>\Sheas-Core.dll ..\Sheas-Core\bin\Release\net8.0
>   mkdir ..\Ona-Core\bin\Release\net8.0
>   copy <Path>\Ona-Core.dll ..\Ona-Core\bin\Release\net8.0
>   ```
> </details>

> <details>
>   <summary>步骤 2, 3 的 bash 替代指令 (修改 &lt;Path&gt; 为 Sheas Cealer 安装目录)</summary>
>   
>   ```bash
>   mkdir -p ../Sheas-Core/bin/Release/net8.0
>   cp <Path>/Sheas-Core.dll ../Sheas-Core/bin/Release/net8.0
>   mkdir -p ../Ona-Core/bin/Release/net8.0
>   cp <Path>/Ona-Core.dll ../Ona-Core/bin/Release/net8.0
>   ```
> </details>

## 2. 构建 Cealer.apk
1. 还原 Cealer 项目所需的 Nuget 包
2. 编译 Cealer 项目并生成即可

> <details>
>   <summary>步骤 1, 2 的 cmd 指令</summary>
>   
>   ```cmd
>   dotnet restore Sheas-Cealer-Droid.csproj
>   dotnet build -c Release Sheas-Cealer-Droid.csproj
>   ```
> </details>

> <details>
>   <summary>步骤 1, 2 的 bash 指令</summary>
>   
>   ```bash
>   dotnet restore Sheas-Cealer-Droid.csproj
>   dotnet build -c Release Sheas-Cealer-Droid.csproj
>   ```
> </details>