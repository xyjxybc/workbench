# 本地源清单扫描（source inventory）

用途：W1 盘点，不下载、不解析内容、不碰账号/直链。

## 命令

工具接口（行为约定）：输入根目录，输出清单 JSONL；可选计算 hash。具体实现由本地工具提供。

## 输出字段

```json
{"path":"...","name":"...","type":"video|transcript|document|image|archive|other",
 "ext":".mp4","bytes":123,"mtime":"...","sha256":"可选"}
```

## 规则

- 只读 metadata；默认不 hash（大目录更快）；
- 跳过 `.git`、`.trash`、`$RECYCLE.BIN`、`__pycache__`；
- 不联网、不登录、不解析字幕/视频；
- 扫描结果只是清单，不是入库/正式加工；
- 扫描结果不带 P1–P8/权威档；优先级和权威定档见 `source-grading.md`，加工见 `source-processing.md`。
