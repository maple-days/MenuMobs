# Menu Mobs — MapleDays

主菜单上渲染当前玩家与一只随机怪物。**这是 [MenuMobs](https://github.com/bschoenmaeckers/MenuMobs) 的分支**，
为《打脸日常》整合包做了两处改动。

## 与原版的区别

1. **新增配置项 `showMenuButtons`**（默认 `false`）
   原版会在主菜单左上角画两个调试按钮——「Add mob to the blacklist」和「Next mob」。
   这两个按钮对普通玩家没有意义，还容易误点，所以这里加了开关。
   需要原版行为时把它设为 `true` 即可。
2. **构建迁移**：ForgeGradle 2.x → RetroFuturaGradle，可在现代 JDK 上构建。

## 许可

**CC BY-NC-SA 3.0**（与原版一致，ShareAlike 要求派生作品沿用同一许可）。
完整条款见 [LICENCE.MD](LICENCE.MD)。

- 原版作者：**bschoenmaeckers**
- 原始代码来自 **bspkrs** 为 Minecraft 1.7.10 编写的 bspkrsCore
- 本分支的修改：**MFn233**（配置开关、构建迁移）

> 禁止商业使用；二次分发须保留本许可与署名。

## 构建

```bash
./gradlew build
# 产物：build/libs/MenuMobs-<version>.jar
```