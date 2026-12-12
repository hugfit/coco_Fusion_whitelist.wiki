
| 指令 | 说明 |
| --- | --- |
| `/offlinewhitelist add <玩家名>` | 加入白名单并**自动生成随机密码**（只在回显中出现一次，请线下转交玩家） |
| `/offlinewhitelist add <玩家名> <密码>` | 用自定义密码加入白名单（密码会留在命令历史，更推荐上面的方式） |
| `/offlinewhitelist password <玩家名> [新密码]` | 重置密码（省略则随机生成；会使该玩家的会话立即失效） |
| `/offlinewhitelist clearpass <玩家名>` | 取消密码保护（**有冒用风险**，不建议） |
| `/offlinewhitelist remove <玩家名>` | 从白名单移除 |
| `/offlinewhitelist list` | 查看白名单（含密码保护状态） |
| `/offlinewhitelist check <玩家名>` | 查询某玩家是否在白名单中 |
| `/offlinewhitelist reload` | 重新从磁盘加载白名单文件 |
| `/login <密码>` | 白名单玩家进服后的密码验证（所有玩家可用，无需 OP） |
| `/passwd <旧密码> <新密码>` | 白名单玩家本人修改密码（所有玩家可用，需先通过 `/login`；未验证时凭旧密码验证成功即直接改密并完成登录） |

