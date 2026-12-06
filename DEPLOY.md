# 上线操作单（EdgeOne Makers + 阿里云 DNS）

仓库就绪：`YCG1995/help-docs`（public，`main`）。以下五步在控制台完成，目标是
`https://help.ycgi.top/` → `/gnss/`、`/mp/`。

## 1 创建项目并导入仓库

1. `https://pages.edgeone.ai/` → Log In，落到 `console.tencentcloud.com/edgeone/makers`。
2. Create project → **Import Git repository** → 首次需要授权 EdgeOne 的 GitHub App，只勾选 `help-docs` 一个仓库即可，不必给全账号权限。
3. 选中 `YCG1995/help-docs`，配置全部保持默认：

| 项 | 值 |
|---|---|
| Production branch | `main` |
| Root directory | `./` |
| Preset framework | Other（纯静态） |
| Build command | 留空 |
| Output directory | 留空 |

4. Start deployment，等待状态 **Success**（静态站 10 秒级），先用默认域名 `<project>.edgeone.dev/gnss/` 验证子路径能不能打开。

> 关键：**不要**把 Root directory 指到 `gnss/`。站点根必须是仓库根，`/gnss`、`/mp` 靠目录本身表达；指到子目录就只能得到一个分区。

## 2 添加自定义域名

Domains → Add custom domain → 填 `help.ycgi.top`，环境选 Production。
状态会是 Pending ownership verification，弹窗给出 TXT 记录。

## 3 阿里云加 TXT 完成所有权验证

云解析 `https://dnsnext.console.aliyun.com/authoritative/domains/ycgi.top`：

| 记录类型 | 主机记录 | 记录值 |
|---|---|---|
| TXT | `edgeonereclaim.help` | 控制台显示的一串 `reclaim-xxxx...` |

回到 EdgeOne 点 **Verify**，出现 Verify successfully 即可。若「添加记录」被活动弹窗遮住，先关弹窗。

## 4 配 CNAME

**以控制台 Domains 页当前显示的 CNAME 列为准，逐字复制**，不要按老项目推断 `dnsoeN` 版本号（不同项目可能是 `pages.dnsoe8.com` 也可能是 `dnsoe9.com`，推错必挂）。

| 记录类型 | 主机记录 | 记录值 |
|---|---|---|
| CNAME | `help` | EdgeOne 显示的目标，例如 `help.ycgi.top.pages.dnsoe9.com` |

配完等状态变 **Effective**。配错用「修改」改值，不必删了重建。

## 5 开 HTTPS

Configuration → Edge HTTPS certificate → **Apply for a free certificate**，验证方式 Automatic（CNAME 已生效即可）。
状态 Applying 期间访问报证书错误属正常，签发通常几分钟。控制台状态可能滞后，以实际访问 `https://help.ycgi.top/gnss/` 能打开、无证书警告为准。

## 验收清单

- `https://help.ycgi.top/` 门户正常，两张分区卡片可点。
- `https://help.ycgi.top/gnss/` 列表正常，进入报告后 5 张图全部显示（含图 4 反向隔离曲线）。
- `https://help.ycgi.top/mp/` 空状态页正常。
- `https://help.ycgi.top/not-exist` 落到 404 页。
- 往 `main` 推一个无关紧要的提交（例如改 README 标题），EdgeOne 自动构建并发布，站点内容随之更新 —— 这条过了才算「后续维护只在 Git 里动」。

## 后续加内容

见 `README.md`。要点：新文档放分区目录 + 分区首页加一行；新子路径在根目录建同名文件夹放 `index.html`，**不需要回控制台改任何配置**。
