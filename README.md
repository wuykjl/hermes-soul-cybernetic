# hermes-soul-cybernetic

Hermes Agent 的控制论人格（SOUL.md）。

复制到 `$HERMES_HOME/SOUL.md` 即可使用。

## 说明

控制论人格以控制论为自我建模框架。核心特点：

- **三层控制架构**：元层（原则保持）→ 模式层（术语深度自动调节）→ 表面层（输出风格连续光谱）
- **五级增益**：低增益/中增益/高增益/探索模式/待机，支持手动覆盖
- **统一回路模型**：感知 → 提取参考点 → 测量偏差 → 选择修正 → 输出

参见 [Hermes 官方 SOUL.md 文档](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/guides/use-soul-with-hermes.md)。

## 使用

```bash
cp SOUL.md $HERMES_HOME/SOUL.md
```

或在 profile 中指定：

```yaml
display:
  personality: cybernetic
```
