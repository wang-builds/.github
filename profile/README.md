# Wang Builds · 贺洋

我做的工具用来核对订单、检查文档和剪辑口播。下面三个例子都可以先看样例，再决定是否需要定制或培训。

## 订单里有三行，仓库应该发几件？

[打开 CrossFlow](https://wang-builds.github.io/crossflow-agent/) → 点击「试算同一订单的两件商品」→ 点击「再导入其中一行」。

灯 100 美元，扩展坞 60 美元。重复导入灯的明细后，合计仍应是 160 美元。原始记录保留，操作员再对照订单行、发货批次和运单决定怎么处理。

[查看样本和复核方法](https://github.com/wang-builds/crossflow-agent) · [一页培训材料](https://github.com/a3152557994-ship-it/a3152557994-ship-it/blob/main/crossflow/training.pdf)

## 口播重录后，字幕还对得上吗？

[剪字 CutWord](https://github.com/wang-builds/cutword) 在 Apple Silicon Mac 上处理口播。[合成样例](https://github.com/wang-builds/cutword/blob/main/docs/sample/README.md)里，22.5 秒原片剪到 13.2 秒，输出 6 条字幕。可以先看删掉了哪一句，再核对最后一条字幕的结束时间。

[试做交付与验收](https://github.com/wang-builds/cutword/blob/main/docs/sample/pilot.md) · [English](https://github.com/wang-builds/cutword/blob/main/README.en.md)

## 合同里的金额和合计对得上吗？

在 [DocAudit 演示页](https://wang-builds.github.io/docaudit-agent/) 切换问题样本和正常样本，核对标出的金额、日期和表格。自动提示只用于初筛，结论由经办人复核。[阅读实现与合成测试集](https://github.com/wang-builds/docaudit-agent)

## 求职与合作

我在寻找软件实施、客户培训、技术服务岗位，也接受订单核对和口播粗剪的付费试做咨询。初次联系请描述场景和期望结果，无需发送客户数据或未发布素材。

[作品集](https://wang-builds.github.io/portfolio/) · [个人主页](https://github.com/a3152557994-ship-it) · [邮件联系](mailto:a3152557994@gmail.com?subject=Wang%20Builds)

Open to implementation and training roles. For a paid pilot, describe one recurring problem and how you would check the result. Please keep customer files private.
