# BS2-Coop

《BLACK SOULS II》Windows 双人联机 Mod，基于 RPG Maker VX Ace / RGSS3。支持独立走图、剧情同步、共同战斗与独立联机存档。

**[下载角色包并查看联机教程](https://github.com/iYhZc/BS2-Coop/releases/latest)**

## 开发者构建

下载仓库中的 [BS2-Coop-Source.zip](./BS2-Coop-Source.zip) 并完整解压。版本为 date31_dec18。构建包包含 Mod 源码及 Windows x64 嵌入式 Python 运行库，不含游戏本体、服务器配置或邀请码。



在普通可写目录解压。需要 Windows x64、.NET Framework 4.x 的 C# 编译器以及能产生 i386 目标文件的 MinGW 工具 gcc、ld、dlltool（加入 PATH）。可直接运行 `common\Python\python.exe -B build.py`，也可以用已安装的 Python 3.11+ 运行 `python -B build.py`。前一种方式使用嵌入式运行库，构建脚本会先加入自身目录。编译工具只在开发机上需要。

输出 dist 下的 Host、Guest、房主邀请码管理器和 Linux 中继四个 ZIP。files.json 是打包白名单。重新构建会计算自己的窗口 DLL 指纹，两个玩家需使用同批构建。切勿将游戏目录、带档的运行目录、owner.bs2、私钥、room.json、listener.json 或开发者个人配置提交到仓库。

- Entry.cs 负责两个角色共用的图形入口，角色由 Role.txt 指定。管理器源码在 manager。管理凭据只由房主工具处理。
- common/06-Phase2-Evidence/public-native 下的 start.py 和 coop_runtime.py 负责临时启动项、原版保护和退出核对。title_files.py 只向游戏提供选档列表及私有导入副本。title.rb 控制联机标题和双方准备。local-native 下的 Ruby 脚本负责原生玩法与联机存档。
- relay/README.md 包含 Linux 服务器准备与升级说明。portable.py 与 Windows 管理器的直连模式不使用 SSH、云助手或用户电脑上的部署脚本。旧版兼容入口单独保留。
- common/Python 为随角色包提供的 Windows x64 嵌入式运行时，包含角色搜索路径。不要在此目录混入个人包或凭据。构建用的 C# 与原生窗口适配器从源码编译。

玩家请直接使用构建后的角色 ZIP，阅读各自的 README.md。

## SHA-256（分发原件）

    544a4b424a72b363cfe417a53ee2cd3633829d173f8d8509d16096ed1d4e0cf2  BS2-Coop-Guest.zip
    44505665f8b78b6891bdcfc4120312070613f430923cdda45683da2bdca7c89c  BS2-Coop-Host.zip
    a6c4b807621cc10872644cf04042b0836073fec9a8eb03f68189cb6508472d67  BS2-Coop-Source.zip
    e3c871b2a26b434417907e798d543bde98b0ee9b8b968623531e745298721b92  BS2-Invite-Manager-SelfHosted.zip
    72f5fd5bac8d1e8c1131c9bdd27478e04081e0ddbbadc385e226848e7705e42f  BS2-Self-Hosted-Relay.zip
