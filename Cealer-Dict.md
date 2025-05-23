1. **SNI 伪造**: 即[域前置技术](https://zh.wikipedia.org/wiki/%E5%9F%9F%E5%89%8D%E7%BD%AE)，通过修改 SNI 拓展标记的方式可有效抵御中间人攻击，但 Cealer 不应用于规避审查

2. **伪造规则 / Cealing Host**: 即 Cealer 软件根目录下的 Cealing-Host-*.json 配置文件 (星号为通配符)，定义了 Cealer 应对哪些网站进行 SNI 伪造 以及如何伪造，Cealer 按字母顺序依次读取所有伪造规则，有关如何如何编辑伪造规则，请参阅 [Cealer Docs](https://github.com/SpaceTimee/Sheas-Cealer/wiki/Sheas-Cealer-Documentation#编辑伪造规则-如果不清楚如何编辑请不要修改)

3. **本地伪造规则 & 上游伪造规则**: 本地伪造规则即 Cealer 软件根目录下的 Cealing-Host-L.json 配置文件，用于存放用户的自定义规则。上游规则即 Cealer 软件根目录下的 Cealing-Host-U.json 配置文件，用于与远程规则源同步，每次更新规则会从规则源下载伪造规则并覆盖该文件。本地伪造规则的优先级高于上游伪造规则

4. **内置伪造规则**: 即 Cealer 默认的上游伪造规则，由 Cealer 官方持续维护

5. **Cealing Host 存储库**: 即[该存储库](https://github.com/SpaceTimee/Cealing-Host)，用于管理最新的内置伪造规则，Cealer 默认使用该存储库 (或其镜像) 作为规则源