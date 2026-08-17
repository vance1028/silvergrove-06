# BENZHI_README

## 项目说明

- 项目：vance1028/silvergrove-06
- 项目用途：A self-contained Go backend that orchestrates ocean-freight booking and dispatch for thermal-sensitive cargo (energy-storage cabinets, power batteries, PV components) on Haijie Shipping's "Burj Dubai" vessel. It models the full booking → pickup → port-collection → customs → loading pipeline with explicit business lead-times, bay-slot contention, standby-capacity release, temperature control, and automatic failure recovery to the next voyage.
- Go 工具链：`golang:1.26`
- 前端工具链：无

## 标准构建、运行和测试命令

进入容器后执行：

```bash
# 编译
cd '/app' && GOTOOLCHAIN=local go build ./...

# 启动
cd '/app' && GOTOOLCHAIN=local go run ./cmd/server

# 测试
cd '/app' && GOTOOLCHAIN=local go test ./...
```

## Docker 构建和进入容器

```bash
chmod +x build_benzhi_docker.sh
./build_benzhi_docker.sh benzhi-task-151-amd64 linux/amd64
./build_benzhi_docker.sh benzhi-task-151-arm64 linux/arm64
docker run -it benzhi-task-151-amd64:latest
docker run -it --platform linux/arm64 benzhi-task-151-arm64:latest
```

## 题目验证命令

1. 预期退出码 0：`go test ./internal/domain -run TestWorkflowDeadlines -count=1 -v`
2. 预期退出码 0：`go test -buildvcs=false -count=1 ./...`
3. 预期退出码 0：`GOTOOLCHAIN=local go build -buildvcs=false ./... && GOTOOLCHAIN=local go vet ./...`

## Bug 复现

Bug 现象、触发步骤和完整错误信息见 `BUG_REPRO.md`。
