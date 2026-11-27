# Wechat2RSS 项目启动说明

> 本仓库是 [Wechat2RSS](https://github.com/ttttmr/wechat2rss) 的**文档官网**（VitePress 静态站点），不是 RSS 服务本体。
> 运行本仓库 = 在本地预览 / 构建这套官方文档网站。

## 环境要求

| 工具 | 版本要求 | 本机实测 |
| ---- | -------- | -------- |
| Node.js | >= 18（VitePress 1.x 要求） | v24.21.0 |
| pnpm | 推荐 10.x（见 `package.json` 的 `packageManager` 字段） | 10.32.1 |

检查方式：

```powershell
node -v
pnpm -v
```

> [!NOTE]
> 理论上 npm/yarn 也可以安装运行，但本仓库锁文件为 `pnpm-lock.yaml`，**推荐使用 pnpm**，避免依赖版本不一致。

## 一、安装依赖（首次）

```powershell
pnpm install
```

如果 `node_modules` 已存在且可正常启动，可跳过此步。

## 二、启动本地开发服务器（日常预览用）

```powershell
pnpm docs:dev
# 等价于: pnpm run docs:dev  →  vitepress dev
```

启动成功后终端会显示：

```
vitepress v1.6.4
➜  Local:   http://localhost:5173/
```

用浏览器打开 **http://localhost:5173/** 即可预览。

- 修改任意 `*.md` 文档会**热更新**，浏览器刷新即生效。
- 修改 `.vitepress/config.mts`（导航/侧边栏/标题等）后需要重启 dev server 才会生效。

## 三、构建静态站点（发布用）

```powershell
pnpm docs:build
# 相当于 vitepress build
```

产物输出到 `docs/.vitepress/dist/`（VitePress 默认输出位置）。

## 四、本地预览构建产物

```powershell
pnpm docs:preview
```

会在本地起一个静态服务预览刚才 build 出来的站点（默认 http://localhost:5173/）。

## 五、停止服务

在运行 dev server 的终端按 `Ctrl + C` 即可。如果是在后台运行的，需要结束对应进程。

---

## 常见问题（FAQ）

### Q1：启动报 `spawn EPERM`
多出现在受限/沙箱环境中：VitePress 依赖的 esbuild 需要派生子进程来编译配置。处理方式：以非受限权限运行 `pnpm docs:dev` 一次即可（本地普通终端不会遇到此问题）。

### Q2：`pnpm` 不是内部命令
说明 pnpm 未安装，先安装：

```powershell
# 通过 Node 自带的 corepack 启用
corepack enable
# 或全局安装
npm install -g pnpm
```

### Q3：端口 5173 被占用
VitePress 会自动换端口，看终端输出的 `Local:` 地址即可；也可手动指定：

```powershell
vitepress dev --port 8080
```

## 相关链接

- 仓库首页：<https://github.com/ttttmr/wechat2rss>
- 在线官网：<https://wechat2rss.xlab.app>
- VitePress 文档：<https://vitepress.dev>
