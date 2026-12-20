# Docker 私有部署升级 Runbook

> 适用场景：本地 git fork（`dan629xy/openclaw`）+ Docker 自建镜像（`openclaw:local`）+ 飞书通道。
> 每次从旧 tag 升级到新 tag 时照此流程操作。

---

## 快速参考：常用命令

```bash
# 完整 docker build（必须带这几个 ARG，否则会失败）
docker build \
  --build-arg OPENCLAW_INSTALL_CLAUDE_CODE=1 \
  --build-arg OPENCLAW_EXTENSIONS=feishu \
  --build-arg OPENCLAW_NODE_BOOKWORM_IMAGE=node:22-bookworm \
  --build-arg OPENCLAW_NODE_BOOKWORM_SLIM_IMAGE=node:22-bookworm-slim \
  -t openclaw:local .

# 重启
docker compose up -d --force-recreate

# 查版本
docker compose exec openclaw-gateway node /app/dist/index.js --version
```

---

## Phase 0：升级前调研（别跳过！）

### 0.1 阅读完整 CHANGELOG

```bash
git fetch upstream --tags
git log v旧版本..v新版本 --oneline          # 快速浏览所有变更
git diff v旧版本 v新版本 -- Dockerfile      # 重点看 Dockerfile 变化
git diff v旧版本 v新版本 -- docker-compose.yml
```

查看 upstream releases 页面，搜索 **Breaking** 关键词。

### 0.2 检查 `openclaw.json` 的关键配置

```bash
python3 -c "import json; d=json.load(open('$HOME/openclaw-vol/data/openclaw.json')); print(json.dumps(d.get('gateway',{}), indent=2, ensure_ascii=False))"
```

已知必须存在的字段（截至 v2026.3.7）：

| 字段 | 要求 | 说明 |
|---|---|---|
| `gateway.auth.mode` | `"token"` 或 `"password"` | v2026.3.7 Breaking：token+password 同时存在时必须显式设置 |
| `gateway.controlUi.dangerouslyAllowHostHeaderOriginFallback` | `true` | v2026.3.7 Breaking：非 loopback 绑定时必须设置 allowedOrigins 或此标志 |

如缺少则提前补入：

```bash
python3 - <<'EOF'
import json
path = f"{__import__('os').environ['HOME']}/openclaw-vol/data/openclaw.json"
d = json.load(open(path))
d['gateway']['auth']['mode'] = 'token'
d['gateway']['controlUi']['dangerouslyAllowHostHeaderOriginFallback'] = True
json.dump(d, open(path, 'w'), indent=2, ensure_ascii=False)
print("OK")
EOF
```

---

## Phase 1：Rebase 本地 fork 到新 tag

### 1.1 确认本地提交数量

```bash
git log --oneline v旧版本..HEAD
# 期望：恰好 2 条本地提交（proxy config + docker-cli doc）
```

### 1.2 Fetch + Rebase

```bash
git fetch upstream --tags
git rebase v新版本
```

### 1.3 处理常见冲突文件

| 文件 | 冲突策略 |
|---|---|
| `.gitignore` | 保留 HEAD（v新版本）的行，同时保留本地新增的 `docker-compose.override.yml`、`proxy-setup.cjs`、`.claude/` |
| `Dockerfile` | 保留 HEAD 的多阶段结构；把本地的 `OPENCLAW_INSTALL_CLAUDE_CODE` ARG 块插入到 `OPENCLAW_INSTALL_BROWSER` 和 `OPENCLAW_INSTALL_DOCKER_CLI` 之后，**删除**旧单阶段的 `USER node / COPY . . / pnpm build` 残留代码 |
| `docker-compose.yml` | 合并：保留 upstream 的 `OPENCLAW_ALLOW_INSECURE_PRIVATE_WS`、healthcheck 格式、`depends_on`；保留本地新增的 `GEMINI_API_KEY`、`TAVILY_API_KEY`、obsidian-kb volumes、feishu workspace volumes |

解完冲突后：

```bash
git add .gitignore Dockerfile docker-compose.yml docs/docs.json
git rebase --continue
```

### 1.4 打私有 tag + 推送

```bash
git tag private/v新版本
git push origin main --force-with-lease
git push origin private/v新版本
```

> **GitHub workflow scope 问题**：push 若报 `refusing to allow OAuth App to create or update workflow`，先执行：
> ```bash
> gh auth refresh --scopes workflow --hostname github.com
> ```
> 然后重试 push。（全局 git 配置已将 SSH 重写为 HTTPS，无法绕过，必须加 scope。）

---

## Phase 2：重建镜像

```bash
docker build \
  --build-arg OPENCLAW_INSTALL_CLAUDE_CODE=1 \
  --build-arg OPENCLAW_EXTENSIONS=feishu \
  --build-arg OPENCLAW_NODE_BOOKWORM_IMAGE=node:22-bookworm \
  --build-arg OPENCLAW_NODE_BOOKWORM_SLIM_IMAGE=node:22-bookworm-slim \
  -t openclaw:local .
```

**ARG 说明（不能省）：**

| ARG | 原因 |
|---|---|
| `OPENCLAW_EXTENSIONS=feishu` | 多阶段构建默认不装任何 extension 依赖；飞书插件和 feishu-calendar 自定义插件都依赖 `@larksuiteoapi/node-sdk`，必须通过此 ARG 触发安装 |
| `OPENCLAW_NODE_BOOKWORM_IMAGE=node:22-bookworm` | Dockerfile 默认用 SHA256 digest 锁定镜像，DaoCloud 镜像站不支持 digest pull（401），用 tag-only 绕过 |
| `OPENCLAW_NODE_BOOKWORM_SLIM_IMAGE=node:22-bookworm-slim` | 同上 |
| `OPENCLAW_INSTALL_CLAUDE_CODE=1` | 安装 Claude Code CLI |

### 构建后验证

```bash
# 1. 确认 .env 未打入镜像（历史 bug）
docker run --rm --entrypoint ls openclaw:local -la /app/.env 2>&1 | grep -E "No such|cannot"

# 2. 确认飞书 SDK 存在（extension 依赖）
docker run --rm --entrypoint ls openclaw:local /app/extensions/feishu/node_modules/@larksuiteoapi/
```

---

## Phase 3：重启并验证

```bash
docker compose up -d --force-recreate
sleep 15

# 1. 容器状态（应为 healthy）
docker compose ps

# 2. 启动日志
docker compose logs --tail=60 openclaw-gateway 2>&1 | grep -E "error|Error|listening|feishu|calendar"

# 3. 版本号
docker compose exec openclaw-gateway node /app/dist/index.js --version

# 4. 通道探针
docker compose exec openclaw-gateway node /app/dist/index.js channels status --probe

# 5. Cron 任务
docker compose exec openclaw-gateway node /app/dist/index.js cron list

# 6. Skills
docker compose exec openclaw-gateway node /app/dist/index.js skills list
```

---

## 已知陷阱速查

### 陷阱 1：gateway 启动失败 "non-loopback Control UI requires..."

**原因**：`gateway.controlUi.dangerouslyAllowHostHeaderOriginFallback` 未设置。
**修复**：见 Phase 0.2，写入 config 后重启（无需重建镜像）。

### 陷阱 2：feishu 插件 "Cannot find module '@larksuiteoapi/node-sdk'"

**原因**：build 未加 `--build-arg OPENCLAW_EXTENSIONS=feishu`。
**修复**：重建镜像时加上该 ARG。

### 陷阱 3：feishu-calendar 自定义插件加载失败（同上错误）

**原因**：插件的 `createRequire` 路径指向 `/app/package.json`（根 node_modules），但多阶段构建将该模块装在 `/app/extensions/feishu/node_modules/`。
**当前修复**：`feishu-calendar/index.ts` 第 7 行已改为：
```ts
const appRequire = createRequire("/app/extensions/feishu/package.json");
```
**注意**：若以后添加新的自定义插件且依赖飞书 SDK，同样使用此路径。

### 陷阱 4：docker build 拉取失败 "401 Unauthorized"

**原因**：DaoCloud 镜像站不支持 digest-pinned image pull。
**修复**：始终带 `--build-arg OPENCLAW_NODE_BOOKWORM_IMAGE=node:22-bookworm` 覆盖。

### 陷阱 5：port 解析为 127

**原因**：host `.env` 被打入镜像，`dotenv` 加载导致 `OPENCLAW_GATEWAY_PORT=127.0.0.1:18789` 被 `parseInt` 截断为 `127`。
**已修复**：`.dockerignore` 已排除 `.env`；构建验证步骤会检查。

---

## 升级历史

| 版本 | 日期 | 主要问题 |
|---|---|---|
| 2026.2.23 → 2026.3.7 | 2026-03-09 | 新增 controlUi Breaking Change；多阶段构建 extension 依赖变化；feishu-calendar createRequire 路径失效 |

