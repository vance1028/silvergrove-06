# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

航次的码头集港截止时间应为开航前 24 小时，但当前计算结果会随截关时间变化；示例航次应得到 8 月 19 日 08:00，系统却给出 8 月 18 日 18:00。请修复截止时间计算，并保持其他工作流阶段的时限不变。

## 含 Bug 版本

- 仓库：vance1028/silvergrove-06
- 仓库地址：https://github.com/vance1028/silvergrove-06.git
- parent SHA：1db114ca1842dd8803798b58e240d31d818dae72

## 复现步骤

```bash
git clone -- https://github.com/vance1028/silvergrove-06.git bug-repro
cd bug-repro
git checkout --detach 1db114ca1842dd8803798b58e240d31d818dae72
go test ./internal/domain -run TestWorkflowDeadlines -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/domain -run TestWorkflowDeadlines -count=1 -v
=== RUN   TestWorkflowDeadlines
    workflow_test.go:21: port deadline = 2026-08-18 18:00:00 +0000 UTC, want 2026-08-19 08:00:00 +0000 UTC
--- FAIL: TestWorkflowDeadlines (0.00s)
FAIL
FAIL	github.com/haijie/shipping-dispatch/internal/domain	0.001s
FAIL

```

stderr：

```text
warning: internal/domain/workflow_test.go has type 100755, expected 100644
warning: internal/domain/workflow_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/domain -run TestWorkflowDeadlines -count=1 -v
=== RUN   TestWorkflowDeadlines
    workflow_test.go:21: port deadline = 2026-08-18 18:00:00 +0000 UTC, want 2026-08-19 08:00:00 +0000 UTC
--- FAIL: TestWorkflowDeadlines (0.01s)
FAIL
FAIL	github.com/haijie/shipping-dispatch/internal/domain	0.128s
FAIL

```

stderr：

```text
warning: internal/domain/workflow_test.go has type 100755, expected 100644
warning: internal/domain/workflow_test.go has type 100755, expected 100644

```

## 通过条件

定向测试证明码头集港截止时间严格按开航时间减 24 小时计算，订舱与报关等其他时限不回归；internal/domain、全量测试、构建和 vet 全部通过。
