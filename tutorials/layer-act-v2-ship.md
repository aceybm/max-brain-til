---
title: 写 YAML frontmatter 发布闸时,awk 匹配范围的一个坑
date: 2026-04-23
source_log: actions/2026-04-23-layer-act-v2-ship.log
published: true
---

# 写 YAML frontmatter 发布闸时,awk 匹配范围的一个坑

> 从 action log 提炼。原始 log: `actions/2026-04-23-layer-act-v2-ship.log`
> 日期: 2026-04-23
> **这篇只记卡过的点,不是完整教程**

## 这篇回答什么问题

在 GitHub Actions 里做"按 frontmatter 字段 `published: true` 过滤哪些文件同步到 public mirror"这种发布闸时,为什么**用 `awk 'NR<=N && /^published:...'` 按行号范围匹配是错的**,正文里随便引用一次假的 `published: true` 就能让文件漏到 public。

## 前置(必要最小)

- GitHub Actions workflow 用 bash shell step
- 用 awk / grep 过滤 markdown 文件 frontmatter
- 场景:一个 private repo 里想按 frontmatter 里的字段决定哪些文件同步到 public repo

## 踩过的坑

### 坑 1:用行号范围当 frontmatter 边界,被正文里的假字段命中

- **现象**:一份 markdown 文件,第一行没有 `---`(没有 frontmatter),但正文里有一段引用别人 frontmatter 的示例(或者是一份 YAML 教程),里面写了 `published: true`。**这个文件被 workflow 误识别为要发布,推到了 public mirror**。
  本应被跳过(无 frontmatter),结果被发布。
- **原因**:第一版 awk 长这样:

  ```bash
  awk 'NR<=30 && /^published:[[:space:]]*true[[:space:]]*$/{found=1; exit} END{exit !found}' "$f"
  ```

  脑内模型是"frontmatter 一般都在前 30 行以内,所以扫前 30 行 ≈ 扫 frontmatter"。这在 99% 场景对,但 `NR<=30` 和"严格 frontmatter 块内"**不等价**。只要:
  - 没 frontmatter,但正文前 30 行里出现 `published: true`(教程引用别人示例时极常见),或
  - 有 frontmatter 标了 `published: true`,但正文里又写了 `published: true` 作举例

  awk 都会误判为要发布。

- **解法**:不用行号,用**状态机显式识别 frontmatter 块边界**:

  ```bash
  awk '
    BEGIN { in_fm=0; found=0 }
    NR==1 { if ($0 ~ /^---[[:space:]]*$/) { in_fm=1; next } else { exit } }
    in_fm && /^---[[:space:]]*$/ { exit }
    in_fm && /^published:[[:space:]]*true[[:space:]]*$/ { found=1; exit }
    END { exit !found }
  ' "$f"
  ```

  逻辑:
  - **第一行必须是 `---` 才进入 frontmatter 模式**,否则立即退出(无 frontmatter = 默认不发布)
  - 遇到第二个 `---` 立即退出(frontmatter 块结束,后面都是正文,不再匹配)
  - 只在 frontmatter 内匹配 `published: true`

- **预期警告**:如果你以为"扫前 N 行就等于扫 frontmatter",错。标准 YAML frontmatter 的**边界是配对的 `---` 行**,不是行号。想靠行号近似会被正文噪音击穿。

### 验证:4 个必跑用例矩阵

写完 awk,**动手前先列这 4 个 case** 再提交:

| 文件 | frontmatter 状态 | 正文 | 期望 |
|---|---|---|---|
| t1.md | `published: true` | 无关 | **PUBLISH** |
| t2.md | `published: true` | 无关 | SKIP |
| t3.md | **无 frontmatter** | 正文含 `published: true` | SKIP ← 第一版 awk 在这里翻车 |
| t4.md | `published: true` | 正文含 `published: true` 举例 | SKIP ← 同样翻车 |

一键跑:

```bash
check() {
  awk '
    BEGIN { in_fm=0; found=0 }
    NR==1 { if ($0 ~ /^---[[:space:]]*$/) { in_fm=1; next } else { exit } }
    in_fm && /^---[[:space:]]*$/ { exit }
    in_fm && /^published:[[:space:]]*true[[:space:]]*$/ { found=1; exit }
    END { exit !found }
  ' "$1"
}
for f in t1.md t2.md t3.md t4.md; do
  if check "$f"; then echo "PUBLISH: $f"; else echo "SKIP: $f"; fi
done
```

## 为什么这条坑值得单独成篇

表面是一条 5 行 awk。但这条 awk 是"**私仓 → 公开仓**"的唯一闸门 —— 写错的代价是私密内容泄到 public。这类"发布闸 / 权限闸" 代码和普通过滤器不是一档严重度:
- 普通过滤器:漏过几条 → 下游多过滤一遍,无伤
- 发布闸 / 权限闸:漏过一条 → 不可撤回的外部事实(截图 / cache / 订阅推送都已发生)

**规则**:所有"跨信任边界"的 gate 代码,**上线前必须跑"正文碰撞 / 格式缺失 / 噪音注入"这类对抗性用例,不靠"一般情况不会"的侥幸**。99% 场景对的代码,在 gate 位置上 1% 的翻车就足以毁掉整个私仓/公开仓的隔离。

## 参考

- 原始 log: `actions/2026-04-23-layer-act-v2-ship.log`
- workflow 最终版: `.github/workflows/publish-tutorials.yml`
- 相关设计文档: `docs/act-v2.md`
- 调研来源: `research/2026-04-23-实践层业界最佳实践调研.md`(Simon Willison TIL 模式 + Julia Evans 规则)
