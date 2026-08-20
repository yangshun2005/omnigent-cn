# 发布功能开关

Omnigent 发布功能是部署范围内的临时上线开关。它们并非授权控制或用户偏好设置。

## 配置

设置以逗号分隔的 `OMNIGENT_FEATURES` 环境变量，然后重启或重新部署服务器：

```bash
OMNIGENT_FEATURES=usage_page,harness_install
```

未设置或为空表示所有发布功能均处于关闭状态。未知名称将导致启动失败。原先的 `OMNIGENT_HARNESS_INSTALL_ENABLED` 开关会被拒绝，并附带迁移提示；请改用 `OMNIGENT_FEATURES=harness_install`。服务器在启动时仅解析一次该集合，并在 `GET /v1/info` 的 `features` 字段下发布前端可见的值。由于服务器能力在页面启动时被缓存，功能开关变更后，用户必须重新加载 Web 应用。

`omnigent/server/feature_flags.py` 是已知键及其生命周期元数据的权威来源。

## 清单

| 键 | 默认值 | 负责人 | 审查截止版本 | 用途 |
| --- | --- | --- | --- | --- |
| `usage_page` | 关闭 | Web | 0.11.0 | 暴露 Web 用量路由、侧边栏导航、时间线和成本明细。关闭时，现有的 `GET /v1/usage` CLI API 仍然可用。 |
| `harness_install` | 关闭 | 引导 | 0.11.0 | 允许 Web UI 在已连接的主机上安装或配置受支持的 Harness。 |

在审查截止版本，每个功能开关都必须被移除，方式包括：使该功能变为无条件启用、移除该功能，或将真正永久的运维策略迁移至常规服务器配置中。

## 上线与回滚

1. 部署一个不包含 `OMNIGENT_FEATURES` 中该功能的不变镜像。
2. 在单个部署中启用该功能，并确保所有副本保持一致。
3. 验证 `GET /v1/info`，然后重新加载并测试受控 UI。
4. 按部署群体逐步扩展。
5. 回滚时，移除该键并重新部署同一镜像。