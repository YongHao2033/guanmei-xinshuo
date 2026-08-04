# 上游基线

## 仓库关系

- 上游仓库：https://github.com/muyen/meihua-yishu
- 个人 Fork：https://github.com/YongHao2033/guanmei-xinshuo
- 本地目录：/Users/yahoo/Documents/Code/guanmei-xinshuo
- 默认分支：main
- 上游远程名：upstream
- 个人远程名：origin

## 固定基线

- 基线日期：2026-08-04
- 上游提交：aecdf87ebef26328c32caa65d40b2f9d273088ec
- 提交说明：Give number casts a 占時 so 卦氣旺衰 applies
- 许可证：CC BY-NC-SA 4.0

本基线用于判断后续结果变化究竟来自上游更新，还是来自观梅新说自己的改动。同步上游前必须先比较差异并运行完整测试，不直接把 upstream/main 的变化无审查地合入稳定分支。

## 基线验证

在 macOS 本地 Python 3.14 环境验证：

- 核心 unittest：49 项通过。
- 已知农历日期转换：16 项通过。
- 数字卦命令行示例可以运行。
- 公历转农历命令行示例可以运行。

发现一个上游诊断问题：tests/test_lunar_conversion.py 尝试转换 2100-12-31，但核心代码声明支持范围为 1900—2099。该检查只打印失败信息，没有让测试进程失败。本基线仅记录，不在首次部署时修改。

## 当前算法事实

当前上游脚本的三数字起卦使用所有数字之和除以六确定动爻。观梅新说历史案例使用第三个数字除以六确定动爻。两者必须作为不同方法实现和测试，不能混为同一算法。
