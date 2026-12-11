# memory-hygiene（DSH skill）

记忆维护的操作指南：什么时候写、写到哪里、写满了怎么办。给 DSH 里的助手读，不是给人看的教程。

## 覆盖的插件

| 插件 | 层 | 主要工具 |
|---|---|---|
| [persona-card](https://github.com/throuth/dsh-memory-suite/tree/main/dsh-persona-card) | 稳定自我 | `persona_grow` |
| [user-impression](https://github.com/throuth/dsh-memory-suite/tree/main/dsh-user-impression) | 对聊天对象的认知 | `user_impression` |
| [memory-reflection](https://github.com/throuth/dsh-memory-suite/tree/main/dsh-memory-reflection) | 信号采集（只读） | `memory_pending` |
| memory-diary | 过往 | `memory_diary` |
| open-items | 账本 | `open_items` |

## 安装

把整个目录放到 DSH 的 skills 目录下：

```powershell
git clone https://github.com/throuth/memory-hygiene.git "$env:USERPROFILE\.dsh\skills\memory-hygiene"
```

重启 DSH 后生效。目录名必须是 `memory-hygiene`，`SKILL.md` 必须在目录根部。

## 内容

- `SKILL.md` — 全部内容。分七节：印象、成长层、账本、日记周记、学习笔记、自查清单、时间感知。
- 核心两句：**印象 `observe` 是加固，`renew` 是续期**；**成长层满了报错，不自动删条目**。
