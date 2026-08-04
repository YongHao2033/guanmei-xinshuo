# 本地开发

## 目录

    cd /Users/yahoo/Documents/Code/guanmei-xinshuo

## Python 环境

仓库当前计算和核心测试只使用 Python 标准库。本地隔离环境已经建立在 .venv，且该目录已被 Git 忽略。

激活环境：

    source .venv/bin/activate

退出环境：

    deactivate

## 验证

运行核心测试：

    python -m unittest discover -s tests -p "test_*.py"

运行农历转换检查：

    python tests/test_lunar_conversion.py

运行当前上游数字卦：

    python scripts/meihua_calc.py num 14 7 19

运行公历转农历：

    python scripts/meihua_calc.py convert 2026 8 4

## Git 远程

    git remote -v

预期：

- origin 指向 YongHao2033/guanmei-xinshuo，用于保存观梅新说改动。
- upstream 指向 muyen/meihua-yishu，只用于读取原作者更新。

开发时从独立分支开始。同步上游时先读取改动、运行测试并检查数字卦规则是否变化。

## 当前阶段

第一阶段只建立可复现基线，不修改原算法。下一阶段将在保持 traditional_total 行为不变的前提下，增加 guanmei_legacy 模式、结构化结果和对应回归测试。
