# Cloudy 飞牛音乐音源插件（上游兼容独立版）

Cloudy 上游兼容飞牛音乐 (fnOS Music) NAS 音源插件：搜索、播放、歌词、歌单与收藏。

本仓库面向原版上游 [`nya-owo/cloudy`](https://github.com/nya-owo/cloudy)（`1.5.5+` / `cloudy api: 1`），与 **Cloudy Multi** 聚合版插件仓库（`cloudy-plugin-*` / `cloudy-plugins`）完全独立维护。

## 安装

在 Cloudy 的「设置 → 插件 → 添加插件…」中填入：

```
ysq-06/cloudy-upstream-plugin-fnos
```

或从 Releases 下载 `cloudy-plugin-fnos-v1.2.0.zip` 本地导入：

- GitHub Releases：[`v1.2.0`](https://github.com/ysq-06/cloudy-upstream-plugin-fnos/releases/tag/v1.2.0)
- Gitee 镜像：[`v1.2.0`](https://gitee.com/shuoqi628/cloudy-upstream-plugin-fnos/releases/tag/v1.2.0)

## 本次更新（`v1.2.0`）

v1.2.0：面向原版 nya-owo/cloudy (1.5.5+) 的独立适配版。修正 qualities 从低到高（standard → high → lossless），保留 {setting:server} 动态域名，移除重复 clearLogin 设置。

## 相关仓库

- 6 插件汇总仓库：[`ysq-06/cloudy-upstream-plugins`](https://github.com/ysq-06/cloudy-upstream-plugins)（[Gitee](https://gitee.com/shuoqi628/cloudy-upstream-plugins)）