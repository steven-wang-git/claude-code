---
name: ask-before-rm
enabled: true
event: bash
pattern: \brm\b
action: ask
---

⚠️ **删除操作确认**

检测到 `rm` 删除命令，请确认：
- 删除的文件/目录路径是否正确
- 是否有必要的备份
- 是否可以使用更安全的方式（如移到回收站）
