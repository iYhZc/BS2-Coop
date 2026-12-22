# BS2-Coop

## 最新修复 · 2026-12-22 20:47（北京时间）｜feedback42_dec22

**双方请一起更新。** Windows 请重新下载Release 页对应的 Host 或 Guest 包，保留各自的 Saves。安卓请核对游戏为 **0.6（构建 30）**，直接覆盖安装。管理器 1.5（构建 6）和 Linux 中继无需更换。网盘若仍显示 0.5，请等新版上传后再跨端联机，旧版可能验码成功却卡在标题。

- **技能共享**　联机后双方会补学彼此已掌握的「渡渡快跑」和「透明身体」。旧档也适用，补学后请各自保存。
- **存档**　角色还在收步或搭档暂时忙碌时，游戏会短暂等待并再次检查。请等到保存成功再退出。
- **战斗**　修复敌人消失时选择、确认或关闭目标窗口可能闪退的问题。
- **剧情**　修复比尔等剧情恢复背景音乐时的 `Invalid story audio`，以及安卓开启详细日志后部分剧情可能闪退的问题。
- **槌球场**　踩点进度各自计算，一人按顺序完成即可共同开门，搭档跟随不会清掉进度。

《BLACK SOULS II》Windows 双人联机 Mod，基于 RPG Maker VX Ace / RGSS3。支持独立走图、剧情同步、共同战斗与独立联机存档。

**[下载角色包并查看联机教程](https://github.com/iYhZc/BS2-Coop/releases/latest)**

Windows 房主可直接在管理器中选择「电脑开房」，通过局域网、虚拟局域网或 TCP 内网穿透联机。安卓可在游戏内通过局域网、热点、虚拟组网或 TCP 映射开房，也可使用云房间。

## 二次开发与许可

欢迎把这套联机代码移植到其他 RPG。**可以闭源发布，无须公开你的源码或改动。**

- **发布时保留链接。** 如果作品包含本项目全部或实质性部分，在发布页、README、随附文档或软件界面中任选一处标注即可。可直接复制下面这行。

  > 联机技术基于 BS2-Coop 开发（https://github.com/iYhZc/BS2-Coop）。

- **商用前请先联系。** 销售 Mod、提供付费联机服务或集成到商业产品前，请关注[作者的 B 站账号](https://space.bilibili.com/3546919024462726)，私信简述项目和商业用途。已关注可直接私信。发送成功后，需等待作者授权，授权后即可。商业发布也要保留上面的链接。
- **非商业使用无须关注或私信。** 仅供个人或内部使用且未对外分发时，无须展示链接。

完整条款见 [BS2-Coop 许可协议 1.0](./LICENSE)。该协议适用于当前源码包中的项目原创代码与文档，取代包内授权待定的旧说明。游戏及第三方内容遵循各自的许可条款。

## 开发者构建

下载仓库中的 [BS2-Coop-Source.zip](./BS2-Coop-Source.zip) 并完整解压。版本为 feedback42_dec22。构建包包含 Mod 源码及 Windows x64 嵌入式 Python 运行库，不含游戏本体、服务器配置或邀请码。

在普通可写目录解压。需要 Windows x64、.NET Framework 4.x 的 C# 编译器以及能产生 i386 目标文件的 MinGW 工具 gcc、ld、dlltool（加入 PATH）。可直接运行 `common\Python\python.exe -B build.py`，也可以用已安装的 Python 3.11+ 运行 `python -B build.py`。前一种方式使用嵌入式运行库，构建脚本会先加入自身目录。编译工具只在开发机上需要。

输出 dist 下的 Host、Guest、房主邀请码管理器和 Linux 中继四个 ZIP。files.json 是打包白名单。重新构建会计算自己的窗口 DLL 指纹，两个玩家需使用同批构建。切勿将游戏目录、带档的运行目录、owner.bs2、私钥、room.json、listener.json 或开发者个人配置提交到仓库。

- Entry.cs 负责两个角色共用的图形入口，角色由 Role.txt 指定。管理器源码在 manager。管理凭据只由房主工具处理。
- common/06-Phase2-Evidence/public-native 下的 start.py 和 coop_runtime.py 负责临时启动项、原版保护和退出核对。title_files.py 只向游戏提供选档列表及私有导入副本。title.rb 控制联机标题和双方准备。local-native 下的 Ruby 脚本负责原生玩法与联机存档。
- relay/README.md 包含 Linux 服务器准备与升级说明。portable.py 与 Windows 管理器的直连模式不使用 SSH、云助手或用户电脑上的部署脚本。旧版兼容入口单独保留。
- common/Python 为随角色包提供的 Windows x64 嵌入式运行时，包含角色搜索路径。不要在此目录混入个人包或凭据。构建用的 C# 与原生窗口适配器从源码编译。

玩家请直接使用构建后的角色 ZIP，阅读各自的 README.md。
