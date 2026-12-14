# game

游戏问题记录仓库

这个仓库集中存放各款游戏遇到的问题、定位过程和解决办法。每个问题一个目录，按游戏名称命名。

## 目录结构

```
game/
├── README.md                              # 本文件
└── mini-legends-idle-tianyi-cloud/        # Steam：Mini Legends Idle 在无显卡天翼云电脑上打不开
```

## 记录

- [`mini-legends-idle-tianyi-cloud`](./mini-legends-idle-tianyi-cloud)：Steam 版 Mini Legends Idle 更新后，在没有显卡的天翼云电脑上无法启动。记录了现象、云电脑环境、Godot / ANGLE 的定位、Mesa 和系统 OpenGL 驱动两次没修好的尝试，以及最终把 CEF 的 `libEGL.dll`、`libGLESv2.dll` 放到游戏目录后的做法。
