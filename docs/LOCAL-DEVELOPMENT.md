# 本地开发

## 目录

    cd /Users/yahoo/Documents/Code/guanmei-xinshuo

## Python 环境

仓库当前计算和核心测试只使用 Python 标准库。本地隔离环境已经建立在 .venv，且该目录已被 Git 忽略。Skill 官方校验器使用 PyYAML；它只安装在该隔离环境中。

激活环境：

    source .venv/bin/activate

退出环境：

    deactivate

## 验证

运行核心测试：

    python -m unittest discover -s tests -p "test_*.py"

运行农历转换检查：

    python tests/test_lunar_conversion.py

运行原书总数法：

    python scripts/meihua_calc.py num 14 7 19

运行观梅历史兼容法：

    python scripts/meihua_calc.py num-legacy 14 7 19

运行公历转农历：

    python scripts/meihua_calc.py convert 2026 8 4

## Git 远程

    git remote -v

预期：

- origin 指向 YongHao2033/guanmei-xinshuo，用于保存观梅新说改动。
- upstream 指向 muyen/meihua-yishu，只用于读取原作者更新。

开发时从独立分支开始。同步上游时先读取改动、运行测试并检查数字卦规则是否变化。

## 当前阶段

第一阶段本地基线已经建立。双算法已在开发分支实现：

- traditional_total 保持当前上游行为。
- guanmei_legacy 复现观梅新说既有三数字案例。
- 两种方法都会写入结构化计算过程，不允许静默切换。
- Skill 元数据位于 agents/openai.yaml。
