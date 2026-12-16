# Shining Lore 网页版

在浏览器里玩的 Shining Lore Online（天使）。一条 `docker compose up -d` 起一整套：浏览器版客户端、7 个服务端、一个管理台。
单机能玩，也能和朋友联机。

> **使用前请确认：** 本项目的镜像里带有原版游戏的客户端素材和服务端初始数据（`assets-remix` / `assets`、`serverdata` 镜像）以及一份原版的游戏资料手册。
> **拉取或使用这些镜像即表示你承诺自己拥有原版游戏资源包；否则请不要下载。**

## 需要什么

- 一台装了 Docker（带 `docker compose`，即 Compose v2）的电脑或服务器：Windows / macOS 用 Docker Desktop，Linux 装 docker 和 compose 插件即可。
  x64 和 arm64（包括 Apple 芯片的 Mac）都可以，镜像会自动选对的那一种。
- 内存 1 GB 就够（默认开 4 张地图时整套约占 150 MB），磁盘约 1.5 GB（含重制版客户端素材）。
- 新版的 Chrome 或 Edge 浏览器（游戏页要用到比较新的浏览器功能，Safari、Firefox 暂时不行）。

## 三步开始

**1. 下载本仓库里的 [`docker-compose.yml`](docker-compose.yml)**，放进一个空目录（比如 `shininglore`）。只需要这一个文件。

```sh
mkdir shininglore && cd shininglore
curl -LO https://raw.githubusercontent.com/shininglore-org/web/main/docker-compose.yml
```

**2. 启动**

```sh
docker compose up -d
```

第一次会下载镜像（约 560 MB，含重制版客户端素材：重制背景音乐 + 高清贴图包），之后十几秒就起来了。用 `docker compose ps -a` 看状态：9 个容器在运行；
另外 `init`、`serverdata`、`assets` 三个显示 `Exited (0)` 是正常的，它们只在启动时跑一下。

**3. 打开管理台的首页**

先查一下管理台的口令（用户名是 `admin`，口令每次启动随机生成）：

```sh
docker compose logs admin | grep 口令
```

然后用浏览器打开 **<http://127.0.0.1:18082/>**，输入用户名和口令。**首页就是一页纸的玩家手册**，照着做就能开始玩：
注册账号 → 打开游戏页 → 建角色 → 进游戏；怎么和朋友联机、网页版和原版有哪些不一样，也都写在那一页上。

## 四个地址

| 地址 | 是什么 |
|---|---|
| <http://127.0.0.1:18082/> | **管理台**（先来这里）：首页的玩家手册、开关地图和小游戏、GM、公告、联机、原版资料手册 |
| <http://127.0.0.1:18080/> | 门户：注册账号、看自己的角色、改口令 |
| <http://127.0.0.1:18000/> | 游戏 |
| 18090 端口 | 联机口：朋友加入你这台主机时用（加密隧道，要 6 位 PIN） |

前三个都只有本机能打开。

## 常用的设置

都可以不设。要设的话，在 `docker-compose.yml` 旁边建一个 `.env` 文件，一行一个，改完执行 `docker compose up -d`：

```sh
# 固定管理台的用户名和口令（不设的话每次启动随机生成）
SL_ADMIN_AUTH=admin:换成你自己的口令
# 固定联机 PIN（6 位数字；不设的话每次启动随机生成）
SL_PIN=123456
# 让朋友能连进来：联机口绑到所有网卡（还要在防火墙 / 路由器上放行 18090）
SL_PUBLISH=0.0.0.0
```

端口和别的程序冲突、想用自己的原版服务端数据等其它设置，见 `docker-compose.yml` 文件开头的说明。

## 重制版与原版素材切换

默认使用的是重制版（`assets-remix`，新音乐 + 新画面）：

- **音乐**：14 首背景音乐（主城、原野、地牢、商店……）换成忠于原曲的重新编曲。
- **画面**：草地从一张平面贴图变成一丛丛随风摆动的叶片和野花；池塘和湖有了透明见底的水；地图边缘之外是海和崖壁；树、灌木、岩石、桌椅、建筑的贴图换成高清重绘；
  加上真实的影子和时段光照。页面下面的下拉框可以随时切换时段或关掉；网址后面加 `?look=0` 则一直用原版画面。

如需改成原版（2x 高清素材与原版音乐），在 `docker-compose.yml` 旁边的 `.env` 里加一行，然后执行 `docker compose up -d`（会另外下载约 460 MB）：

```sh
SL_ASSETS=assets
```

去掉这一行（或写 `SL_ASSETS=assets-remix`）再执行 `docker compose up -d` 就换回重制版。来回切都行，存档不受影响。

## 装在远程服务器上

三个网页地址默认只绑在服务器自己的 `127.0.0.1` 上，这是有意的（门户可以随便注册账号，管理台能管一切，都不适合直接暴露到公网）。
从自己的电脑访问，用 ssh 把端口转过来就行：

```sh
ssh -L 18000:127.0.0.1:18000 -L 18080:127.0.0.1:18080 -L 18082:127.0.0.1:18082 用户名@服务器地址
```

保持这个 ssh 连接开着，然后在自己电脑的浏览器里打开上面那几个 `127.0.0.1` 的地址。

## 和朋友联机

两个人各自都装好这一套，一个当主机，一个加入：

- **主机**：`.env` 里设 `SL_PUBLISH=0.0.0.0` 并放行 18090 端口，把“自己的地址:18090”和管理台“联机”页上的 6 位 PIN 告诉朋友。对外只需要开放这一个端口。
- **加入的一方**：在自己的管理台“联机”页填主机地址、端口和 PIN，点“测试并加入”。之后照常打开自己电脑上的门户和游戏页，连到的就是主机的世界。

详细步骤在管理台首页。

## 日常操作

```sh
docker compose stop                              # 停（存档会保存）
docker compose up -d                             # 再起来
docker compose pull && docker compose up -d      # 更新到新版（会自动同步最新客户端素材，不影响存档）
docker compose logs -f zone                      # 看某个服务的日志
```

> **从旧版 `docker-compose.yml` 升级提示**：先重新下载本仓库最新的 `docker-compose.yml` 覆盖本地文件，再执行 `docker compose pull && docker compose up -d`，新编排会自动把 `slweb_client` 卷增量同步为最新客户端素材，无需手动删卷。

存档（账号、角色、公会等）在名叫 `slweb_data` 的数据卷里，停止、重启、更新都不会动它。
**只有 `docker compose down -v` 会把存档删掉，别顺手加 `-v`。**

备份存档：

```sh
docker compose stop && docker compose start admin
docker cp slweb-admin-1:/data ./sl-backup
docker compose start
```

## 常见问题

- **管理台要用户名口令**：用户名 `admin`，口令看 `docker compose logs admin | grep 口令`；重启后会变，想固定见上面的 `SL_ADMIN_AUTH`。
- **游戏页打不开或一直黑屏**：确认用的是新版 Chrome / Edge；第一次打开会按需下载并缓存客户端素材，稍等片刻即可加载完成。
- **登录后进不去游戏**：角色所在的地图没开。到管理台“开关”页把那张图打开（默认只开 101、102、103、201 四张）。
- **GM 命令不生效**：要同时满足两条——管理台“账号”页把账号设成 GM（之后重新登录游戏），“开关”页里允许 GM 命令。命令末尾还要带当天的星期码，例如 `//ci 163555 thr`。
- **端口被占用**：在 `.env` 里改 `SL_WEB_HOSTPORT`、`SL_PORTAL_HOSTPORT`、`SL_ADMIN_HOSTPORT`、`SL_TUNNEL_HOSTPORT`。

## 说明

这是一个爱好者的技术验证（POC）：把原版的 Windows 客户端和服务端程序转成能在浏览器和 Linux 容器里运行的形式，游戏内容没有改动，只加了少量便利功能（见管理台首页）。
游戏本身及其素材的版权属于原厂商。

问题和建议请提 [Issue](https://github.com/shininglore-org/web/issues)。
