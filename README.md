# Roblox Universal Script

Roblox 通用脚本（Delta 执行器）：飞行、穿墙、自动拾取、自动卖矿、自动偷蛋、ESP、自瞄、静默瞄准、子弹追踪，以及内置音乐播放器和加载动画。

## 直接加载（国内可用加速）

```lua
loadstring(game:HttpGet("https://gh-proxy.com/https://raw.githubusercontent.com/12345678162/roblox-universal-script/main/RobloxUniversal_Protected.lua"))()
```

短加载器：

```lua
loadstring(game:HttpGet("https://gh-proxy.com/https://raw.githubusercontent.com/12345678162/roblox-universal-script/main/Loader.lua"))()
```

GitHub 原始直链：

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/12345678162/roblox-universal-script/main/RobloxUniversal_Protected.lua"))()
```

## 文件

- `RobloxUniversal_Protected.lua`：主脚本（受保护版本）
- `Loader.lua`：加速短加载器
- `Load.lua`：旧加载器

## 功能

- 通用：飞行、穿墙、跟随、传送、自动拾取、自动卖矿、自动偷蛋、ESP、自瞄、静默瞄准、子弹追踪
- 按服务器/PlaceId 适配功能区
- 音乐播放器：`BREGA DO LOVE`，中葡双语歌词、时间轴、封面、歌词开关、黑白渐变、播放/暂停、拖动、收起
- 加载动画：黑白渐变、旋转渐变环、进度条、资源准备进度
- 首次运行会把音乐资源写到 `Workspace/ai_music/`，之后通过 `getcustomasset` 加载

## 注意

- 需要 Delta 支持 `getcustomasset`、`writefile` 等函数。
- 不同游戏服务端校验不同，部分功能只在适配的服务器有效。
- 脚本逻辑已混淆并加密；客户端脚本无法做到绝对不可逆，请只分发受保护版本。
