---
title: "写一个 AI Agent 爱用的 CLI：设计与开发实战教程"
date: 2026-11-16 23:55:00
updated: 2026-11-16 23:55:00
tags: [AI Agent, CLI, Python, 工程实践]
categories: [工程实践]
---

> **你将学到**：当 AI Agent（ZCode、Claude Code、Cursor 等）通过 shell 调用你的工具时，它"看"到的是什么；如何据此设计 CLI 的输出、退出码、错误信息和文档；以及一个真实项目 `apitest`（把 pytest 驱动的 YAML 接口测试封装给 Agent 用的命令行工具）从架构到落地的完整过程。
>
> **适用读者**：想把内部工具、测试框架、运维脚本交付给 AI Agent 使用的开发者。
>
> **技术栈**：Python 3.8+ 标准库（argparse / json / subprocess），零第三方依赖。

---

## 目录

1. [为什么 CLI 是 Agent 的"原生接口"](#一为什么-cli-是-agent-的原生接口)
2. [先搞清楚：Agent 是怎么"用"CLI 的](#二先搞清楚agent-是怎么用-cli-的)
3. [九条设计原则](#三九条设计原则)
4. [实战架构：apitest 是怎么搭起来的](#四实战架构apitest-是怎么搭起来的)
5. [验收：像 Agent 一样调用它](#五验收像-agent-一样调用它)
6. [守住契约：给 CLI 写契约测试](#六守住契约给-cli-写契约测试)
7. [交付：给 Agent 写"接入文档"](#七交付给-agent-写接入文档)
8. [CLI 之后：和 MCP 是什么关系](#八cli-之后和-mcp-是什么关系)
9. [上线前检查清单](#九上线前检查清单)

---

<a id="一为什么-cli-是-agent-的原生接口"></a>
## 一、为什么 CLI 是 Agent 的"原生接口"

现在的编码 Agent 都自带一个 shell 工具。这意味着：**只要你的工具能在命令行里运行，Agent 就能立刻使用它**——不需要 SDK，不需要注册回调，不需要重启会话。

对比一下 Agent 接入一种能力的几条路径：

| 接入方式 | Agent 侧要做什么 | 你要维护什么 |
|---|---|---|
| REST API | 拼认证、拼 URL、处理各种 HTTP 状态 | 服务进程、鉴权、文档 |
| MCP Server | 配置 server、等连接 | 一个常驻进程 + 协议层代码 |
| **CLI** | **直接调用已有的 shell 工具** | **一个可执行入口 + 一份好文档** |

CLI 的优势在于**零胶水**：文本是人写给人看的，恰好也是模型与模型之间、模型与工具之间最通用的中间层。而且 CLI 有一样 API 没有的东西——**退出码**，它是天然为自动化流程设计的分支信号。

但"能被 Agent 调用"和"被 Agent 用得好"是两回事。一个为人设计的 CLI 常有交互式向导、彩色表格输出、含糊的错误提示——这些对 Agent 全是障碍。本文要讲的就是：**把 CLI 当成 API 来设计**。

> 一个反常识的结论：很多 MCP Server 的内部实现就是 spawn 一个 CLI 再转成 JSON。先把 CLI 做对，MCP 只是薄薄一层包装（见[第八节](#八cli-之后和-mcp-是什么关系)）。

<a id="二先搞清楚agent-是怎么用-cli-的"></a>
## 二、先搞清楚：Agent 是怎么"用"CLI 的

设计之前，先理解你的"用户"。Agent 使用 CLI 的一个完整循环是这样的：

```text
读文档（README / --help / 报错信息）
   │
   ▼
构造命令行（拼参数、猜文件名）
   │
   ▼
通过 shell 执行 ──▶ 拿到三样东西：stdout、stderr、exit code
   │
   ▼
决策：成功了就解析 stdout 继续；失败了读错误信息，
      要么修正命令重试，要么带着问题来问用户
   │
   └──── 报错信息不够明确时，回头翻文档（如果没有 → 卡死或瞎试） ────┐
```

从这个循环里能直接推出设计约束：

1. **stdout 是 Agent 的"返回值"**——它必须可预测、可解析；
2. **exit code 是分支依据**——它是 Agent 判断"成功 / 用法错误 / 环境坏了"的第一信号；
3. **错误信息是 Agent 的"调试线索"**——它决定 Agent 能否自救，还是只能把烂摊子甩给用户；
4. **文档是 Agent 的"SDK"**——`--help` 和 README 就是接口文档，因为 Agent 拿到的第一份材料就是它们；
5. **任何等待输入的交互都是死锁**——Agent 不会打字，`input()` 等于把会话挂起直到超时。

下面九条原则，全部由这个循环推出。

<a id="三九条设计原则"></a>
## 三、九条设计原则

案例项目 `apitest` 位于 `apitest-cli/`，是一个把 YAML 接口测试场景封装给 Agent 使用的 CLI。每条原则都配它的真实实现。

### 原则 1：stdout 永远是零或一份完整 JSON

**问题**：人类读表格、读彩色文字没问题；Agent 要先"猜格式"再解析，任何装饰性输出（横线、颜色码、进度条）都是噪音。

**原则**：默认输出结构化 JSON，人看的格式作为可选项。更进一步的约定是——**无论成功还是失败，stdout 都恰好是一份完整 JSON**，Agent 永远 `json.loads(stdout)` 就对了。

**apitest 的实现**（`src/cli.py`）——所有输出收敛到一个出口：

```python
def _emit(payload, code=0, compact=False):
    print(json.dumps(payload, ensure_ascii=False,
                     indent=None if compact else 2))
    sys.exit(code)

def _err(command, message, code=2, **extra):
    payload = {"ok": False, "command": command, "error": message}
    payload.update(extra)
    _emit(payload, code)
```

注意三个细节：

- 成功和失败**共用同一个出口**，成功带 `"ok": true`，失败带 `"ok": false` + `"error"`；
- `ensure_ascii=False`，中文原样输出，人和 Agent 都好读；
- `--compact` 提供无缩进模式，输出很长时（嵌套日志、大列表）能显著省 token。

### 原则 2：退出码是契约，不是装饰

**问题**：Agent 的 shell 工具会把 exit code 原样返回。它是成本最低的信号——不用解析 stdout 就能分支。但如果退出码语义混乱（比如"用例失败"和"程序崩溃"都是 1），Agent 就无法区分"该重试"还是"该报障"。

**原则**：定义一套语义化的退出码，写进 README 和 `--help`，然后**像对待 API 一样不轻易改动**。

**apitest 的契约**：

| 码 | 含义 | Agent 的典型反应 |
|---|---|---|
| 0 | 成功（run：全部用例通过） | 解析 stdout，继续任务 |
| 1 | 存在失败用例（JSON 里有断言详情） | 读 `tests[].failure` 排查，不视为工具故障 |
| 2 | 收集/参数错误（文件名写错、编号不存在） | 读 `error`，修正命令重试 |
| 3 | 环境错误（目录/解释器不存在、超时） | 停下，报告用户，不重试 |

关键区分是 **1 和 2/3**：退出码 1 表示"工具正常工作，但被测对象有问题"——这在测试类工具里是**正常业务结果**；2/3 才是"调用方式或环境有问题"。混淆这两类，Agent 会对着正确的命令反复重试。

映射逻辑只有一行（`cmd_run` 末尾）：

```python
_emit(payload, 0 if ok else (1 if rc in (0, 1) else 2), compact=args.compact)
```

### 原则 3：绝不让 Agent 等待输入

**问题**：`input("确认吗? [y/N]")` 对人类是安全阀，对 Agent 是死锁——它会挂起直到超时。

**原则**：所有输入来自参数、文件或环境变量。缺参数时直接报错退出（exit code 2），不要进入向导。

**apitest 的体现**：

- 配置修改用 `apitest config set project <路径>`，没有交互式配置向导；
- `run` 缺少执行范围时，不问"你想执行哪些？"，而是立刻失败并告诉 Agent 怎么改：

```text
$ apitest run
{"ok": false, "command": "run",
 "error": "必须显式指定 --yaml-files <文件列表> 或 --all（--all 会执行 yaml 目录下全部场景，将发送真实 HTTP 请求）"}
$ echo $?
2
```

注意这里**故意不为 Agent 猜默认值**——这是原则 4 的内容。

### 原则 4：命令按副作用分级：只读 → dry-run → 显式放行

**问题**：Agent 会执行命令，但它对"这个命令有多危险"没有直觉。一个会向真实业务系统发请求的工具，必须给 Agent 留出"先看后做"的台阶。

**原则**：把命令按副作用分成三级，并在文档里明确标注。

| 级别 | apitest 中的命令 | 说明 |
|---|---|---|
| **只读** | `doctor` / `list` / `show` | 绝不发请求、不改状态，Agent 可随便调用摸索 |
| **dry-run** | `run --collect-only` | 只收集用例不执行，不发任何 HTTP 请求 |
| **真实执行** | `run --yaml-files x.yaml` / `run --all` | 发真实请求；全量执行必须显式 `--all` |

设计要点：

- **只读命令是 Agent 的"探索空间"**。Agent 拿到一个陌生工具，安全的做法就是先用只读命令摸清楚环境——你要给它提供这样的命令；
- `--all`（全量执行 174 条用例、向真实环境发请求）**没有默认值**，必须显式传入。这行代码在 `cmd_run` 里：

  ```python
  if not args.yaml_files and not args.all:
      _err("run", "必须显式指定 --yaml-files <文件列表> 或 --all（...）")
  ```

- README 里直接告诉 Agent 推荐的渐进流程：**先 doctor，再 list，再 show，最后 `run --collect-only` 确认无误再真实执行**。

### 原则 5：错误信息必须"可行动"

**问题**：`FileNotFoundError` 对 Agent 毫无用处。错误信息是 Agent 自救的唯一线索，要按"**发生了什么 + 下一步怎么办**"来写。

**原则**：错误信息里给出修正路径：可用值列表、正确的命令示例、该查哪个字段。对比：

```text
✗ 错误：YAML 文件不存在: notexist.yaml
✓ 更好：YAML 文件不存在: notexist.yaml（先用 list 查看可用文件，路径相对 yaml 目录）
✓ 最好：把可用文件列表直接附在错误里
```

**apitest 的实现**（`_validate_yaml_files`）——文件名写错时，直接把全部可用文件列出来：

```python
if not (base / rel).is_file():
    available = "\n".join(
        "  " + p.relative_to(base).as_posix()
        for p in sorted(base.rglob("*.y*ml")))
    _err(command, f"YAML 文件不存在: {rel}\n可用文件（相对 {cfg['yaml_dir']}）：\n{available}")
```

这样 Agent 一次调用就能完成"发现错误 → 拿到正确值 → 重试"的闭环，不用回头翻文档。再如 pytest 退出码 5（没收集到用例）时，`cmd_run` 主动翻译并给出排查方向：

```python
if rc == 5 and not collected:
    payload["error"] = ("未收集到任何用例：请检查 --cases 编号是否存在于所选 YAML 场景中"
                        "（可先用 show 查看 case_codes）")
```

**注意**：错误信息里写的是"用 `show` 查看"而不是"看文档第 X 节"——引导 Agent 用命令自助排查，永远比引导它读文档可靠。

### 原则 6：`--help` 就是 API 文档

**问题**：Agent 学习你的工具，第一站往往就是 `--help`（或者被你的 README 指引到这里）。默认的 argparse help 帮助有限，尤其没有示例。

**原则**：help 里必须有**可直接复制的示例命令**、参数语义、以及退出码约定。用 `RawDescriptionHelpFormatter` 保住 epilog 的换行：

```python
parser = argparse.ArgumentParser(
    prog="apitest",
    description="pytest-demo YAML 接口场景的 agent 友好 CLI（默认输出 JSON）",
    formatter_class=argparse.RawDescriptionHelpFormatter,
    epilog="""示例:
  apitest doctor
  apitest list
  apitest show crm/user_tasks.yaml --cases TC014
  apitest run --yaml-files orderCreate.yaml --collect-only
  apitest run --yaml-files orderCreate.yaml --cases TC001 --count 2
  apitest run --all --interval 0.5""")
```

另一个实战细节：**公共参数挂在子命令上，而不是只挂在主命令上**。Agent 习惯把选项追加在命令末尾（`apitest list --compact`），如果 `--compact` 只在 `apitest --compact list` 位置生效，Agent 会踩坑：

```python
common = argparse.ArgumentParser(add_help=False)
common.add_argument("--compact", action="store_true", help="JSON 紧凑输出（无缩进）")
sub.add_parser("list", help="列出全部 YAML 场景（不发请求）", parents=[common])
```

### 原则 7：给 Agent 一个 `doctor`：环境自检

**问题**：Agent 换了机器、换了 conda 环境、项目挪了位置——环境类失败（路径不存在、依赖缺失）是 Agent 最难自查的一类错误，因为**工具本身没坏，是世界坏了**。

**原则**：提供一个零副作用的 `doctor` 命令，把所有环境依赖检查一遍，逐项给出 `ok` 与细节，并在文档里写明"换环境先跑这个"。

`apitest doctor` 检查 7 项（项目目录、pytest.ini、yaml 目录、测试文件、解释器存在、依赖可导入、pytest 可运行），输出形如：

```json
{
  "ok": true,
  "command": "doctor",
  "checks": [
    {"name": "project_dir",  "ok": true, "detail": "C:\\workspace\\...\\pytest-demo"},
    {"name": "python_deps",  "ok": true, "detail": "3.12.9 8.4.1（含 pytest/yaml/dpath/requests/faker）"},
    {"name": "pytest_runnable", "ok": true, "detail": "pytest 8.4.1"}
  ]
}
```

任何一项失败则整体退出码为 3（环境错误），Agent 看到即知"不是我的命令写错了，该报告用户"。更妙的是——每个 check 带 `detail`，Agent 可以把失败项原样转述给用户，用户一眼就知道该修哪个路径。

### 原则 8：控制输出规模

**问题**：Agent 的上下文窗口是有限且昂贵的。`list` 出 174 条用例、每条带完整请求体，一次输出可能吞掉几万 token，还可能被截断成非法 JSON。

**原则**：给输出上"物理上限"，并提供缩小的手段。apitest 的做法：

- **字段级截断**：插件里每个提取字段（cURL / 请求体 / 响应）最多 4000 字符，整段日志最多 8000 字符，截断时显式标注总长度：

  ```python
  def _cut(text, limit=MAX_FIELD_CHARS):
      text = (text or "").strip()
      if len(text) <= limit:
          return text
      return text[:limit] + f"...(截断，共{len(text)}字符)"
  ```

- **兜底字段放尾部**：`pytest_output_tail` 只保留原始输出的最后 4000 字符，作为结构化提取失败时的排查线索；
- **`--compact`** 无缩进输出，长 JSON 省 30% 以上的 token；
- **查询类命令支持过滤**（`show --cases TC001,TC018`），让 Agent 按需取小块而不是全量拉取。

### 原则 9：配置走文件和环境变量，不走向导

**问题**：Agent 不适合回答"请选择配置项"。同时，配置又必须可迁移（换机器）、可临时覆盖（测试时）。

**原则**：配置分层加载，每层都可无交互地读写。apitest 是四层优先级：

```text
命令行参数（--project / --python）
    ▲ 覆盖
环境变量（APITEST_PROJECT / APITEST_PYTHON / ...）
    ▲ 覆盖
config.json（apitest config set 写入这里）
    ▲ 覆盖
代码内 DEFAULTS（开箱即用的默认值）
```

```python
def load():
    cfg = dict(DEFAULTS)
    if CONFIG_PATH.exists():
        try:
            cfg.update(json.loads(CONFIG_PATH.read_text(encoding="utf-8")))
        except (ValueError, OSError):
            pass  # 配置损坏时退回默认值，而不是崩溃
    for key, env in _ENV_KEYS.items():
        if os.environ.get(env):
            cfg[key] = os.environ[env]
    return cfg
```

环境变量这一层对测试尤其重要：契约测试可以用它把工具指向一个假的/隔离的环境，不碰真实配置。

### 横切关注点

- **UTF-8 一致性**（Windows 重灾区）：入口处 `sys.stdout.reconfigure(encoding="utf-8")`，子进程注入 `PYTHONUTF8=1`、`PYTHONIOENCODING=utf-8`，`subprocess` 调用显式 `encoding="utf-8"`。否则中文输出在不同终端/管道下会变成乱码，Agent 解析直接失败；
- **稳定性即兼容性**：JSON 字段名、退出码一旦发布就是 API，增字段可以，改语义不行（加 `--version` 便于 Agent 报告所用版本）；
- **幂等**：同样的命令重复执行应产生同样结果。Agent 重试是常态，别让重试产生双份副作用。

<a id="四实战架构apitest-是怎么搭起来的"></a>
## 四、实战架构：apitest 是怎么搭起来的

原则讲完了，看工程全貌。apitest 的需求：**把 `pytest-demo` 项目里的 YAML 接口测试场景，交给 AI Agent 使用**——Agent 能自己查有哪些场景、看用例数据、执行测试并拿到结构化结果。

### 4.1 三个关键架构决策

**决策一：CLI 零依赖 + 双解释器委托。**
CLI 本体只用标准库（argparse/json/subprocess），任何 Python 3.8+ 都能跑；而 YAML 解析、pytest 执行这些重活，通过 subprocess 委托给**项目自己的解释器**（conda `pytest_env`）。好处：

- CLI 永远打得开——环境再坏，`doctor` 也能运行并告诉你坏在哪；
- 与人工跑 pytest 的行为**完全一致**（同一个解释器、同一个工作目录、同一套 conftest），不会出现"CLI 跑的和手动跑的结果不一样"这种最伤信任的问题。

```text
┌─────────────┐  shell 调用   ┌───────────────────────┐  subprocess   ┌──────────────────────┐
│  AI Agent   │ ───────────▶ │ apitest CLI（纯标准库）│ ────────────▶ │ 项目解释器 pytest_env │
│             │ ◀─────────── │  src/cli.py           │ ◀──────────── │ inspector.py / pytest│
└─────────────┘  stdout:JSON  └───────────────────────┘   JSON 报告    └──────────────────────┘
```

**决策二：结构化结果靠 pytest 插件提取，不靠解析文本。**
`run` 的结果里要有每条用例的 cURL、请求体、响应、断言失败详情。做法不是去解析 pytest 的文本输出（脆弱），而是写一个 20 行的 pytest 插件（`src/pytest_plugin.py`），通过 `-p pytest_plugin` 注入，把钩子里拿到的结构化数据写进 JSON 报告文件，CLI 读取后汇总输出：

```python
def pytest_runtest_logreport(report):
    ...
    entry = {
        "nodeid": report.nodeid,
        "case_id": _derive_case_id(report.nodeid),
        "outcome": outcome,
        "duration_s": round(report.duration, 3),
    }
    entry.update(_extract_details(log_text))   # cURL / 请求体 / 响应
    if report.outcome != "passed" and report.longrepr is not None:
        entry["failure"] = _cut(str(report.longrepr), MAX_FIELD_CHARS)
    _state["tests"].append(entry)
```

项目代码打印的 cURL、请求体等日志，则从捕获的 stdout 里按标记行提取（`_extract_details`）。**能拿结构化数据就不要解析文本，必须解析文本时用显式标记行定位。**

**决策三：stdout 纯净度是硬约束。**
委托执行的项目代码里到处是 `print`。inspector 在加载和执行时用 `redirect_stdout` 把这些噪音吞进 StringIO，保证 stdout 上**只有那一份 JSON**：

```python
noise = io.StringIO()
with redirect_stdout(noise):
    title_info, cases = _load_one(LoadYamlCases, yaml_path)
```

这个细节体现了"stdout 是给 Agent 的返回值"这条原则要贯彻到多深——**不仅你自己不往 stdout 打日志，你调用的代码也不能**。

### 4.2 目录结构与职责

```text
apitest-cli/
├── apitest              # bash 启动器（Git Bash 入口）
├── apitest.cmd          # Windows 启动器
├── config.json          # 用户配置（config set 写入）
├── README.md            # 人与 Agent 共用的文档
└── src/
    ├── cli.py           # 主入口：argparse + subprocess 编排 + 退出码映射
    ├── config.py        # 四层配置加载
    ├── inspector.py     # list/show 实现（跑在项目解释器里）
    └── pytest_plugin.py # pytest 报告插件（-p 注入，提取结构化结果）
```

启动器只做一件事——找到 Python 去执行 `src/cli.py`。要分发给同事时，将来可以升级为 `pipx` 安装的 entry point，但**先把接口做好，再考虑分发形态**。

<a id="五验收像-agent-一样调用它"></a>
## 五、验收：像 Agent 一样调用它

以下全部是真实终端记录（`--compact` 后手动排版）。建议你交付自己的 CLI 前，也这样把自己当 Agent 走一遍。

**第一步：doctor，确认环境**

```text
$ apitest doctor --compact
{"ok": true, "command": "doctor", "checks": [
  {"name": "project_dir", "ok": true, "detail": "...\\pytest-demo"},
  {"name": "python_deps", "ok": true, "detail": "3.12.9 8.4.1（含 pytest/yaml/dpath/requests/faker）"},
  ...]}
$ echo $?
0
```

**第二步：list，只读浏览场景**

```text
$ apitest list --compact
{"ok": true, "command": "list", "total_files": 14, "total_cases": 174, "files": [
  {"yaml": "orderCreate.yaml", "module": "订单创建接口",
   "interface": {"name": "订单创建", "method": "POST", "url": "https://..."},
   "case_count": 3, "case_codes": ["TC001", "TC002", "TC003"]},
  ...]}
```

单个 YAML 文件损坏时，只会在该条目里给 `error` 字段，不影响整体——**局部失败不放大为全局失败**。

**第三步：show，看具体用例**

```text
$ apitest show orderCreate.yaml --compact
{"ok": true, "command": "show", "case_count": 3, "cases": [
  {"case_id": "orderCreate_TC001", "code": "TC001",
   "name": "订单创建-新增",
   "field_variable": {"custId": 1000000000000000001, "queryAmount": "50000.00", ...},
   "expected": [{"field": "code", "value": "200", "operator": "equal"}]},
  ...]}
```

**第四步：collect-only 预演（不发请求）**

```text
$ apitest run --yaml-files orderCreate.yaml --collect-only --compact
{"ok": true, "command": "run", "mode": "collect-only",
 "summary": {"total": 0, "duration_s": 0.277},
 "collected": [
   {"case_id": "orderCreate_TC001", "yaml": "orderCreate.yaml"},
   {"case_id": "orderCreate_TC002", ...}, {"case_id": "..._TC003", ...}],
 "pytest_command": "C:\\...\\python.exe -m pytest ... --collect-only ..."}
$ echo $?
0
```

3 条用例收集成功，且给出了可复现的 `pytest_command`——Agent 甚至能拿它去手动排查。

**错误路径（Agent 的自救场景）**

```text
$ apitest show notexist.yaml
{"ok": false, "command": "show",
 "error": "YAML 文件不存在: ...\\notexist.yaml（先用 list 查看可用文件，路径相对 yaml 目录）"}
$ echo $?          # → 2，Agent：参数错了，按提示重试

$ apitest run
{"ok": false, "command": "run",
 "error": "必须显式指定 --yaml-files <文件列表> 或 --all（...将发送真实 HTTP 请求）"}
$ echo $?          # → 2

$ apitest doctor --project "D:\no-such-dir"
{"ok": false, "command": "doctor", "checks": [{"name": "project_dir", "ok": false, ...}]}
$ echo $?          # → 3，Agent：环境坏了，报告用户，不重试
```

<a id="六守住契约给-cli-写契约测试"></a>
## 六、守住契约：给 CLI 写契约测试

CLI 的 JSON 结构和退出码一旦被 Agent（或脚本）依赖，就成了 API——**API 需要测试来防止无意的破坏性变更**。契约测试只断言对外行为（exit code + stdout JSON 结构），不测内部实现，因此重构时不会误报。

以下测试针对 apitest 最稳定的契约——错误路径（不依赖真实测试环境，任何机器可跑）：

```python
# test_contract.py —— 守住 apitest 的对外契约（退出码 + stdout JSON）
import json
import os
import subprocess
import sys
import unittest
from pathlib import Path

CLI = Path(__file__).resolve().parents[1] / "src" / "cli.py"


def run_cli(*args):
    return subprocess.run(
        [sys.executable, str(CLI), *args],
        capture_output=True, text=True, encoding="utf-8",
        env=dict(os.environ, PYTHONUTF8="1"), timeout=60)


class Contract(unittest.TestCase):

    def parse_stdout(self, proc):
        return json.loads(proc.stdout)   # 契约 1：stdout 永远是一份合法 JSON

    def test_show_missing_yaml_exits_2_with_next_step(self):
        proc = run_cli("show", "notexist.yaml", "--compact")
        self.assertEqual(proc.returncode, 2)          # 契约 2：用法错误 → 2
        payload = self.parse_stdout(proc)
        self.assertFalse(payload["ok"])
        self.assertIn("list", payload["error"])       # 契约 5：错误指了下一步

    def test_run_requires_explicit_scope(self):
        proc = run_cli("run", "--compact")
        self.assertEqual(proc.returncode, 2)
        self.assertIn("--yaml-files", self.parse_stdout(proc)["error"])

    def test_doctor_bad_project_exits_3(self):
        proc = run_cli("doctor", "--project", "D:\\no-such-dir", "--compact")
        self.assertEqual(proc.returncode, 3)          # 契约 2：环境错误 → 3
        payload = self.parse_stdout(proc)
        self.assertFalse(payload["ok"])
        self.assertTrue(any(c["name"] == "project_dir" and not c["ok"]
                            for c in payload["checks"]))


if __name__ == "__main__":
    unittest.main()
```

运行：`python -m unittest test_contract -v`。如果哪天有人把退出码 2 改成 1，或错误信息里丢了"下一步"，测试立刻红——这就是契约测试的价值。

> 涉及真实环境的 happy-path 测试（`list`、`run --collect-only`）依赖具体机器配置，适合放在项目内部并标注前置条件；错误路径契约则是完全可移植的。

<a id="七交付给-agent-写接入文档"></a>
## 七、交付：给 Agent 写"接入文档"

工具写完只是一半，**另一半是告诉 Agent 怎么用**。Agent 的文档有两个落点：

### 7.1 README 里专设"给 Agent 的建议"一节

apitest README 的这一节原文结构（可直接抄作模板）：

```markdown
## 给 AI agent 的使用建议

1. **先 `doctor`，再 `list`，再 `show`，最后 `run --collect-only`，确认无误再真实执行**。
2. `run` 必须显式 `--yaml-files` 或 `--all`——这是故意的，防止误触发全部真实请求。
3. 目标是真实测试环境，`run` 会产生真实业务数据：
   查询类接口副作用小，新增/登记类接口会落库。
4. 鉴权信息会过期——出现 401/302 时提醒用户更新。
5. dataSet（数据驱动）用例：先用 `show` 看展开后的行级编号。
6. 失败排查顺序：`tests[].failure` → `tests[].response` → `pytest_output_tail`。
```

写法要点：

- **给出推荐的操作序列**（第 1 条），不要只罗列命令；
- **说明哪些行为是"故意的"**（第 2 条），防止 Agent 把护栏当 bug 绕过去；
- **写清副作用和现实约束**（第 3、4 条）：Agent 不知道执行一条用例会在业务系统落库，也不知道 Cookie 会过期——这些"世界知识"必须由文档补给它；
- **给出失败排查路径**（第 6 条）：告诉 Agent 出错时按什么顺序看哪些字段。

### 7.2 AGENTS.md / 项目级指令

多数 Agent 会自动读取仓库根目录的 `AGENTS.md`（或 CLAUDE.md 等）。工具使用者只需在自己仓库里放一小段：

```markdown
## 接口测试：使用 apitest CLI

- 一律加 `--compact`，输出为 JSON；退出码 0/1/2/3 的含义见 apitest README。
- 顺序：doctor → list → show → run --collect-only → run。
- `run` 只用 --yaml-files 指定单个场景；--all 需用户明确同意。
- 失败时先读 tests[].failure 与 tests[].response 再下结论。
```

### 7.3 效果实测

在你的 Agent 会话里丢一句：

> 帮我看看现在有哪些接口测试场景，挑"订单创建"执行一遍，失败了告诉我原因。

Agent 会自己完成 `doctor` → `list`（过滤出 orderCreate）→ `run --collect-only` → `run` 的完整链路，并把 `tests[].failure` 里的断言详情翻译成人话汇报。**你不需要为它写任何胶水代码**——这就是前面所有设计原则的回报。

<a id="八cli-之后和-mcp-是什么关系"></a>
## 八、CLI 之后：和 MCP 是什么关系

MCP（Model Context Protocol）为 Agent 提供类型化的工具声明与标准化的调用协议。该不该把 CLI 包装成 MCP Server？一个务实的决策表：

| 维度 | CLI | MCP Server |
|---|---|---|
| Agent 接入成本 | 零（shell 即接口） | 需配置 server、维护连接 |
| 参数类型约束 | 靠 --help 与报错 | 强类型 schema，IDE/模型直接校验 |
| 可发现性 | 依赖文档写得好 | 工具列表自动呈现给模型 |
| 复用面 | 人、脚本、CI、一切 Agent | 仅支持 MCP 的客户端 |
| 实现成本 | 一个入口文件 | 常驻进程 + 协议层 |

**推荐路线：先 CLI，后 MCP。** 理由有三：

1. CLI 的设计约束（结构化输出、退出码、无交互、dry-run）在 MCP 里**原样适用**——MCP 工具的返回值就是你 CLI 的 stdout JSON，错误码变成工具的 isError；
2. CLI 能被人、被 CI、被一切 Agent 使用，MCP 只覆盖支持该协议的客户端；
3. MCP Server 最常见的实现方式就是包一层 `subprocess.run(cli)`——CLI 做对了，这层包装是十行代码的事。

apitest 目前保持纯 CLI 形态；哪天需要接入只支持 MCP 的客户端，再包一层即可，前面的契约测试继续守护底层行为不变。

<a id="九上线前检查清单"></a>
## 九、上线前检查清单

把下面这份清单过一遍，你的 CLI 就基本"Agent-ready"了：

- [ ] stdout 恒定为一份数据（成功/失败同构，默认 JSON 或提供 `--json`）
- [ ] 退出码语义化并写进 `--help` 与 README（区分"业务失败"与"调用/环境错误"）
- [ ] 全程无交互等待；缺参直接报错退出
- [ ] 命令按副作用分级，只读命令可供 Agent 安全探索
- [ ] 危险操作有 dry-run；全量/破坏性操作必须显式放行（`--all` / `--force`）
- [ ] 错误信息包含"下一步动作"，尽量附可用值列表
- [ ] `--help` 含可复制的示例命令；公共选项在子命令后也可用
- [ ] 有 `doctor` 类环境自检命令
- [ ] 长字段有截断上限；有 `--compact` 类压缩选项
- [ ] 配置走 文件 + 环境变量，可无交互读写
- [ ] 全链路 UTF-8（尤其 Windows）
- [ ] 有 `--version`；JSON 字段与退出码只增不改
- [ ] 错误路径有契约测试（exit code + stdout JSON 结构）
- [ ] README 有"给 Agent 的使用建议"：操作序列、故意的护栏、现实约束、排查路径

## 十、结语

面向 Agent 的 CLI 设计，本质上是一种视角的转换：**stdout 是返回值，退出码是状态码，错误信息是异常对象，--help 是 API 文档，README 是 SDK 教程**。

这套约束并不额外——它们恰好也是优秀运维工具的标准（想想 `docker`、`kubectl`、`gh` 的设计）。为 Agent 设计 CLI，就是在为自动化设计 CLI；反过来，一个 Agent 用得顺手的工具，人类在脚本和 CI 里用得同样顺手。

本文的案例代码位于 `apitest-cli/`，可直接翻阅：

| 文件 | 承载的原则 |
|---|---|
| `src/cli.py` | JSON 输出、退出码映射、显式放行、可行动报错、help 示例 |
| `src/config.py` | 四层配置、无交互 |
| `src/inspector.py` | 只读命令、stdout 噪音隔离、局部失败不放大 |
| `src/pytest_plugin.py` | 结构化提取优于文本解析、字段截断 |
| `README.md` | 退出码契约、给 Agent 的使用建议 |
