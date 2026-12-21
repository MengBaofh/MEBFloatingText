# 更新日志

## [1.2.2]

### 修复

1.修复在 Axolotl-PM / PocketMine-MP 5.53（bedrock-protocol 新版）下，玩家进入游戏显示浮空字时 `AddActorPacket::create()` 因缺少参数抛出 `ArgumentCountError`，导致服务器崩溃的问题。该版本协议为数据包新增了必填参数 `passengerBlockData`，本插件浮空字实体无需该数据，按核心 `FloatingTextParticle` 的做法传 `null`，与核心行为保持一致。

### 其他

1.本版仅修复浮空字实体的生成兼容性，不改变任何命令、语言键、配置项或已有浮空字数据，可直接覆盖升级。
2.适用于 Axolotl-PM 5.53 及使用同版 bedrock-protocol 的 PocketMine-MP 分支；旧版本核心（参数不足 14 个）请勿使用本版。
