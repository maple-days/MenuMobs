<p align="center">
  <a href="https://github.com/maple-days"><img src="https://github.com/maple-days.png?size=96" width="56" alt="Maple Days"></a>
</p>

<p align="center">
  <sub><b>Maple Days</b> · 《打脸日常》整合包 mod · Minecraft 1.12.2</sub>
</p>

# Menu Mobs — MapleDays

在主菜单上渲染**当前玩家**和**一只随机怪物**。

这是 [MenuMobs](https://github.com/bschoenmaeckers/MenuMobs) 的分支，为《打脸日常》整合包做了两处改动：
把主菜单左上角的两个调试按钮做成可在配置里关掉，并把构建迁到能用的工具链上。

主菜单的静态构图看久了很空。让玩家和一只怪物站在那儿，比任何标题动画都更像"这个世界还在运转"。

## 与原版的区别

**① 新增配置项 `showMenuButtons`（默认 `false`）**

原版会在主菜单左上角画两个小按钮——「Add mob to the blacklist」和「Next mob」。
它们是作者调试用的：一个把当前怪物加进黑名单，一个立刻换一只。

对普通玩家没有意义，而且**位置太容易误点**（就在左上角，鼠标一划就中）。
本分支把它们收进配置，默认不显示；需要原版行为时设为 `true`。

**② 构建迁移**

原项目用 ForgeGradle 2.x，在现代 JDK 上已经跑不起来。这里迁到 RetroFuturaGradle，
Access Transformer 也移到模板约定的位置。

## 特性

- 主菜单两侧分别渲染**玩家**与**一只随机怪物**，会随鼠标方位轻轻转动
- 怪物从当前整合包的实体注册表里随机抽取，附属 mod 的生物也会出现
- 内置黑名单跳过不适合展示的实体：末影龙、恶魂、守卫者、蝙蝠，
  以及暮色森林、神秘时代、等价交换等附属里的"不该站在主菜单上"的东西
- 玩家可以指定固定形象（`fixedMob`），也可以只显示玩家、不显示怪物
- 怪物可以**播放叫声**，音量可调（`mobSoundVolume`，默认 0.5）

## 配置

`config/menumobs.cfg`，也可以在「模组」列表里点 MenuMobs 的 Config 按钮改：

| 键 | 默认 | 说明 |
|---|---|---|
| `showMainMenuMobs` | `true` | 主菜单是否渲染玩家与怪物 |
| `showOnlyPlayerModels` | `false` | 只显示玩家，不显示怪物 |
| **`showMenuButtons`** | **`false`** | **是否显示左上角的调试按钮（本分支新增）** |
| **`allowPlayerModel`** | **`false`** | **随机轮换里是否允许出现玩家模型（本分支新增）** |
| `mobSoundVolume` | `0.5` | 怪物叫声音量，0 为静音 |
| `fixedMob` | 空 | 固定显示某个实体，留空则随机 |
| `blacklist` | 空 | 额外要跳过的实体 id |
| `allowDebugOutput` | `false` | 是否输出调试日志 |

## 兼容性

| 项 | 值 |
|---|---|
| Minecraft | 1.12.2 |
| 加载器 | Forge 14.23.5.2847+ / Cleanroom |
| 环境 | **仅客户端**（服务器不需要装） |
| 前置 | 无 |

## 构建

```bash
./gradlew build
# 产物：build/libs/MenuMobs-1.12.2-<version>.jar
```

产物名带游戏版本，沿用上游的命名习惯，方便和别的 jar 放在一起时区分。

## 许可

**CC BY-NC-SA 3.0** —— 与原版一致。完整条款见 [LICENCE.MD](LICENCE.MD)。

选择这个许可不是我的决定，而是 ShareAlike 的要求：派生作品必须沿用同一许可。
所以这个分支**不能**改成 MIT，也**不允许商业使用**；二次分发须保留本许可与署名。

## 致谢

- **bschoenmaeckers** —— MenuMobs 的原作者
- **bspkrs** —— 原始代码来自他为 Minecraft 1.7.10 写的 bspkrsCore
- **MFn233** —— 本分支：配置开关、构建迁移
