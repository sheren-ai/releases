# 插件包

这个目录放**插件包**和**索引**，由项目管理仓的 `tools/pack_plugin.py` 生成并复制过来。

## 结构

```
plugins/
├── index.json            插件目录：id / 版本 / 最低 App 版本 / sha256 / 大小
└── <id>-<version>.zip    插件包
```

包内：

```
manifest.json    id / name / version / minApp / entry / permissions
config.json      插件默认配置
assets/          模板、图标等静态资源
```

## 版本规则（SemVer）

| 位 | 什么时候动 | 例子 |
|---|---|---|
| MAJOR | 不兼容：需要新版 App 才能跑 | 1.0.0 → 2.0.0，同时把 `minApp` 调高 |
| MINOR | 加功能，向后兼容 | 0.1.0 → 0.2.0 |
| PATCH | 修 bug、改文案 | 0.1.0 → 0.1.1 |

App 记自己装的是哪个版本；启动时拿 `index.json` 里的最新版对比，高就提示更新。

## 发布流程

1. 项目管理仓改 `plugins/<id>/`，**升 manifest 里的 version**
2. `python tools/pack_plugin.py --id <id> --copy-to ../releases/plugins`
3. 提交本仓（产物 + index.json 一起）

## 回滚与校验

- 下载后按 `index.json` 里的 `sha256` 校验，不一致就丢弃、继续用旧包
- `index.json` 里每个插件保留最近 3 个版本，出问题把 `latest` 指回旧版即可
- 包是确定性打包（固定时间戳 + 排序），同内容 hash 稳定
