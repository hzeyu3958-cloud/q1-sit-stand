# 毛眉奇 Q1 · 坐板凳与自主起身

目标是让小熊坐到板凳上、保持坐稳，再从凳子上站起来。

| 动作 | 官方编号 | 源码位置 |
| --- | --- | --- |
| 入座 | `1016 BIPED_TAKE_SEAT` | [动作定义](official/aimdk_msgs/mc/action/McAction.msg#L210-L211) · [切换规则](official/examples/cpp/common/mc_action_switcher.hpp#L224) |
| 离座 | `1017 BIPED_LEAVE_SEAT` | [动作定义](official/aimdk_msgs/mc/action/McAction.msg#L213-L214) · [切换规则](official/examples/cpp/common/mc_action_switcher.hpp#L208) |

**当前进度**　已收录官方动作定义、状态切换和通用调用示例。公开 SDK 中未找到专用坐凳轨迹或模型。真机尚未验证，不能仅凭编号直接试坐。

## 源码

- [C++ 状态切换](official/examples/cpp/common/mc_action_switcher.hpp#L204-L249) · [C++ 调用示例](official/examples/cpp/src/set_mc_action.cpp) · [ROS 2 消息和服务](official/aimdk_msgs/mc/action)
- [Python 状态切换](https://github.com/QyroTech/qyro-q1-sdk/blob/bd4899a5851ec0614db4daca36850bc8d792313e/examples/python/common/mc_action_switcher.py#L86-L138) · [Python 调用示例](https://github.com/QyroTech/qyro-q1-sdk/blob/bd4899a5851ec0614db4daca36850bc8d792313e/examples/python/set_mc_action.py#L95-L121)

`official/` 保留原始文件，单独编译还需要完整 SDK。用下面的命令一起下载 `sdk/` 子模块，包含 Python 示例与构建依赖说明。

```bash
git clone --recurse-submodules https://github.com/hzeyu3958-cloud/q1-sit-stand.git
```

## 版本与来源

[旧版 Q1 动作表](https://github.com/QyroTech/qyro-q1-sdk/blob/v1.0.0/接口说明.md#L538-L560) 列出了入座和离座。[v1.1.8.0 支持表](https://github.com/QyroTech/qyro-q1-sdk/blob/v1.1.8.0/docs/zh/接口说明.md#L584-L599) 未再列出这两项。需要先确认本体固件支持情况、适用凳高和起始站位。

`official/` 源码取自 [QyroTech/qyro-q1-sdk @ bd4899a](https://github.com/QyroTech/qyro-q1-sdk/tree/bd4899a5851ec0614db4daca36850bc8d792313e)，原样保留。[消息包](https://github.com/QyroTech/qyro-q1-sdk/blob/bd4899a5851ec0614db4daca36850bc8d792313e/aimdk_msgs/package.xml#L11) 和 [C++ 示例包](https://github.com/QyroTech/qyro-q1-sdk/blob/bd4899a5851ec0614db4daca36850bc8d792313e/examples/cpp/package.xml#L8) 均标注 [Apache 2.0](official/LICENSE)。
