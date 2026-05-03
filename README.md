# Akashic Drift Skill

这是一个可公开的 Akashic Drift skill 模板仓库，当前包含干净版 `explore-curiosity`。

## 放置位置

Akashic 运行时扫描的位置是：

```text
~/.akashic/workspace/drift/skills/<skill-name>/
```

所以 `explore-curiosity` 的实际安装路径应是：

```text
~/.akashic/workspace/drift/skills/explore-curiosity/
```

不是直接放在 `~/.akashic/workspace/drift/` 根目录下。

## 安装

从仓库根目录执行：

```bash
mkdir -p ~/.akashic/workspace/drift/skills
cp -r skills/explore-curiosity ~/.akashic/workspace/drift/skills/
```

确认结构：

```text
~/.akashic/workspace/drift/
`-- skills/
    `-- explore-curiosity/
        |-- SKILL.md
        |-- queue.md
        `-- state.json
```

## 运行流程

```text
DriftRunner
    |
    v
scan ~/.akashic/workspace/drift/skills/*/SKILL.md
    |
    v
choose explore-curiosity
    |
    v
read skills/explore-curiosity/SKILL.md
    |
    v
read skills/explore-curiosity/queue.md
    |
    +-- queue empty ----> generate light questions
    |                         |
    |                         v
    |                    write queue.md
    |
    v
send first question with message_push
    |
    v
remove sent question from queue.md
    |
    v
finish_drift(message_result="sent")
```

## 注意

- 这是 Drift skill，不是普通 workspace skill。
- `state.json` 主要给 Drift 系统记录运行元数据。
- 当前业务队列放在 `queue.md`，避免把个人信息写进模板。
