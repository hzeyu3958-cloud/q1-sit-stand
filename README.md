# 毛眉奇 Q1 · 坐板凳与自主起身

目标是让小熊从站立姿态坐到板凳上，保持坐稳，再自行起身并站稳。

## 当前进度

项目刚建立，尚无可执行动作代码，未进行真机测试。

[旧版 SDK](https://github.com/QyroTech/qyro-q1-sdk/blob/v1.0.0/接口说明.md#L538-L560) 列出了入座 `BIPED_TAKE_SEAT`（1016）和离座 `BIPED_LEAVE_SEAT`（1017）。[v1.1.8.0 的 Q1 支持列表](https://github.com/QyroTech/qyro-q1-sdk/blob/v1.1.8.0/docs/zh/接口说明.md#L584-L599) 已不包含这两个动作。

第一步是核实本体固件是否支持入座和离座，以及适用的凳面高度和起始站位。仅凭动作编号无法确认真机能够执行。
