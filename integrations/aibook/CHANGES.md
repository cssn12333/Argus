# 雷神 aibook 15 风扇与温度监控修改记录

适用机型为 ThundeRobot aibook 15-MTL，BIOS R07BB09。修复版基于 Argus 0.9.1，保存在 [`feat/aibook-ec` 分支](https://github.com/cssn12333/Argus/tree/feat/aibook-ec)。[固定版本源码](https://github.com/cssn12333/Argus/tree/3a290804d32e3fb2021bfe92be719449f46095bb)、[采集说明](https://github.com/cssn12333/Argus/blob/3a290804d32e3fb2021bfe92be719449f46095bb/integrations/aibook/README.md)和[界面截图](https://github.com/cssn12333/Argus/tree/b8371a4cf9b4e24e278cc26fa9f14854a46a308b)可单独查看。

## 修改经过

| 日期（北京时间） | 提交 | 主要变化 |
| --- | --- | --- |
| 2026-12-15 | [`a0fd3534`](https://github.com/cssn12333/Argus/commit/a0fd353488c277ff700100ae79c056d147380ffa) | 在 CPU 详情中显示双风扇实测及目标转速、四路 EC 温度和散热状态。组件使用实测转速，保留停转时的 0 RPM。 |
| 2026-12-15 | [`3aaec4e0`](https://github.com/cssn12333/Argus/commit/3aaec4e046f39e70e372ef9b45fb29f6be24c42e) | 采集脚本改为直接从注册表核对厂商、机型和 BIOS。 |
| 2026-12-15 | [`dc2a03e6`](https://github.com/cssn12333/Argus/commit/dc2a03e69ddb185df1f4cc839f5fb517fff33dc1) | 补充适用范围、启动步骤和硬件数据说明。 |
| 2026-12-19 | [`fcabb996`](https://github.com/cssn12333/Argus/commit/fcabb996233b0dd974b4cc1ab591bcb556568aeb) | 同步上游代码。将文件读取移出主采样线程，修复电池策略名中的连字符、异常策略校验和高温曲线截断，补齐 14 种语言的散热模式名称。 |
| 2026-12-19 | [`3a290804`](https://github.com/cssn12333/Argus/commit/3a290804d32e3fb2021bfe92be719449f46095bb) | 修复 Windows 短暂占用文件导致采集退出的问题。替换失败时最多重试 5 次，持续失败则保留上一条完整样本并报错。 |

## 使用与验证

程序和采集脚本应来自同一修复版。按[构建说明](https://github.com/cssn12333/Argus/blob/3a290804d32e3fb2021bfe92be719449f46095bb/docs/development/build.md)编译后，启动独立的 PowerShell 采集器，再打开 **性能 → CPU → 详情**。采集器仅读取 EC 数据，不修改风扇曲线。停止采集后，超过 7 秒的读数会失效。

实机验证覆盖双风扇、目标转速及四路温度。电池策略使用模拟数据验证。Windows 文件替换测试连续通过 100 轮。测试范围及已知的两项上游高 DPI 任务栏测试失败见 [PR #604 的验证记录](https://github.com/Ray-lea/Argus/pull/604)。

## 上游状态

2026-12-21，上游维护者[关闭了 PR #604，未合并](https://github.com/Ray-lea/Argus/pull/604#issuecomment-7897031886)。维护者希望特权硬件数据统一通过现有服务和 PawnIO 固定模块读取，也指出了单一机型和 BIOS 的适用范围，以及额外常驻线程的开销。

官方 0.9.2 不包含这项集成。安装官方版本会覆盖定制程序，单独运行采集脚本无法在官方版中显示 EC 卡片。切换版本前建议备份 `settings.json`，不识别 EC 风扇的版本重新保存设置后，可能需要重新选择组件和排列顺序。
