# 南小蓝 · NanXiaoLan

**校园篮球组队与比赛管理小程序**　2022 秋季 · 互联网计算 · 微信云开发

[页面路由](miniprogram/app.json) · [小程序代码](miniprogram/) · [云函数](cloudfunctions/)

从一场比赛的创建过程看页面间如何传递球队信息。项目沿用课程名称“南小蓝”，小程序导航栏显示“南小篮”。

## 一场比赛怎样建立？

```mermaid
flowchart LR
    A[注册用户] --> B[创建球队]
    B --> C[进入比赛页]
    C --> D[选择第一支球队]
    D --> E[补充对阵信息]
```

| 页面 | 源码 | 关注点 |
| --- | --- | --- |
| 注册 | [signUp](miniprogram/pages/signUp/index.js) | 提交用户信息 |
| 球队 | [addTeam](miniprogram/pages/addTeam/index.js) | 上传队徽、调用云函数创建球队 |
| 比赛 | [game](miniprogram/pages/game/game.js) | 进入创建比赛流程 |
| 对阵 | [team1](miniprogram/pages/create_team1/team1.js) · [team2](miniprogram/pages/create_team2/team2.js) | 选择参赛球队、写入和更新比赛数据 |

## 在开发者工具中打开

1. 导入仓库根目录，使用自己的测试 AppID 和云开发环境。
2. 核对 [小程序入口](miniprogram/app.js)与页面路由，部署 [getopenid](cloudfunctions/getopenid/) 和 [admin](cloudfunctions/admin/)。
3. 使用测试数据配置 `user`、`team` 和 `game` 集合，检查对应的读写权限。
4. 从[首页](miniprogram/pages/home/)进入球队和比赛页面，检查两支球队的信息是否正确。

仓库提供课程代码。原有云环境、用户记录和比赛数据需要在本地测试环境中另行准备。
