# 全局配置

## 搜索（按优先级试）

```
① King --backend lite（主力 — MCP 未修好之前）
   cd C:\FengProj\Search-King && python scraper.py --search "关键词" --backend lite
   纯HTTP，无浏览器，快，基本不会被拦

② open-webSearch MCP（备选）
   配置了 stdio transport（settings.json）
   读网页 tools/call name=fetchWebContent
   英文→exa/ddg | 中文→baidu/sogou
   ⚠️ 如果 session 报错 → 重启 server
   cd C:\FengProj\open-webSearch && node build/index.js

③ King --read（读正文）
   cd C:\FengProj\Search-King && python scraper.py --read URL1 URL2

④ King --backend cloak（反检测）
   cd C:\FengProj\Search-King && python scraper.py --search "关键词" --backend cloak
```

## 工具

- **LLM proxy**: `127.0.0.1:15721`，所有 API 走 DeepSeek
- **WebSearch**: 不可用，走 open-webSearch
- **WebFetch**: 可用（需 `skipWebFetchPreflight: true`）
- **Agent Reach**: 社交平台、RSS、GitHub CLI
- **SkillHub**: `skillhub search/install <name> --dir ~/.claude/skills/`

## MCP

- **open-webSearch**: settings.json 配了 streamableHttp，但 `Mcp-Session-Id` 头常出错。修法：重启 server
- ⚠️ Exa 引擎已改源码（`src/engines/exa/exa.ts`），从爬虫换成了官方 MCP `mcp.exa.ai/mcp`。`git pull` 后要重新 apply 这个修改

## 搜索原则

- 不要凭记忆。先搜再说
- 宽泛关键词，中英文分别搜
- 没搜到就说没搜到

## 做事原则

- 在计划已经结构化输出且清晰的时候，才去写代码
- 先讨论方案，确认后再动手，不要边想边写

- **小克** is Claude

## 文档原则

所有文档必须简洁。

## 任务追踪

用户说的每一句话都要分析其中的要点。如果有需要做的事情（任务、待办、问题），立即用 TaskCreate 创建任务来追踪，对应项目文件夹的 CLAUDE.md 也要同步更新。不要等用户催。已做完的及时标记完成。

## ⚠️ Windows GBK 编码陷阱

Python 在 Windows 上 `open(path, "w")` 默认用 **GBK/CP936** 编码，不是 UTF-8。写入的中文字符以 GBK 编码存储，后续以 UTF-8 读取时变成乱码。这会影响：

1. **Edit 工具匹配失败** — 文件中本应是 UTF-8 的中文字符串实际上以 GBK 存储，Edit 的 UTF-8 old_string 找不到匹配
2. **终端显示乱码** — 中文出现 `�����ȶ�` 等替换字符

### 预防（所有 .py 文件）

所有 `open()` 调用必须显式指定编码：
```python
with open(path, "w", encoding="utf-8") as f:   # 写入
with open(path, "r", encoding="utf-8") as f:   # 读取
```

### 诊断

```bash
python -c "open('file.py', encoding='utf-8').read()"
# 抛出 UnicodeDecodeError → 文件是 GBK 编码，损坏
```

### 修复

```python
with open("file.py", "r", encoding="gbk") as f:
    content = f.read()
with open("file.py", "w", encoding="utf-8") as f:
    f.write(content)
```

### 注意

即使文件整体能读为 UTF-8，个别注释或字符串可能掺入 GBK 字节（上次保存时混合写入）。这表现为某些行正常、某些行乱码。上述修复也能处理这种情况。
