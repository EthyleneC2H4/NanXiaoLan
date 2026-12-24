# 南小蓝 · NanXiaoLan

2022 秋季 · 互联网计算课程项目 · 微信小程序、JavaScript、微信云开发

一款面向校园组队和比赛报名的微信小程序。可以从首页浏览比赛、创建或加入队伍，再完成报名。小程序导航栏使用“南小篮”这一名称。

```mermaid
flowchart LR
    Home[首页] --> Game[比赛详情]
    Game --> Team[创建或加入队伍]
    Team --> Signup[报名]
```

## 从页面到云函数

- [首页](miniprogram/pages/home/) · [比赛详情](miniprogram/pages/game/)
- [创建队伍](miniprogram/pages/create_team1/) · [加入队伍](miniprogram/pages/addTeam/) · [报名](miniprogram/pages/signUp/)
- [路由和导航栏](miniprogram/app.json) · [用户身份云函数](cloudfunctions/getopenid/) · [管理云函数](cloudfunctions/admin/)

用微信开发者工具打开项目，在自己的测试环境中配置云开发并部署所需云函数。页面和云函数分别放在 `miniprogram/` 与 `cloudfunctions/`。
