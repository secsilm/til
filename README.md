# Today I Learned

记录日常遇到的不足以形成一篇完整博文的小问题、小技术点，inspired by [simonw/til](https://github.com/simonw/til) 。

格式：标题 - 最后更新日期。如果该文章后期有更新，则第二个为创建日期。

目前有 34 篇 TIL，涵盖 12 个 topic。

## docker
- [在没有 compose 文件的情况下 down 容器](docker/docker-down-containers-without-compose.md) - 2026-04-02，2025-09-09
- [如何让 Docker 容器后台运行并随时进入](docker/docker-run-detach-and-reattach.md) - 2026-04-02
- [获取正在运行的 container 的 compose 文件路径](docker/get-compose-file-path-from-running-container.md) - 2025-09-09，2024-12-16
- [获取 docker 健康检查的日志](docker/get-healthcheck-log.md) - 2025-01-22
## git
- [重命名 git 远程分支](git/rename-git-remote-branch.md) - 2026-01-21
- [git clone 的 depth 与 commit 时间](git/git-clone-depth-and-commit-date.md) - 2024-12-17
## langfuse
- [为 langfuse clickhouse 设置 ttl](langfuse/langfuse-clickhouse-ttl.md) - 2026-11-18
- [排查并清理 Langfuse ClickHouse 和 Minio 磁盘占用过大的问题](langfuse/langfuse-ch-minio-disk.md) - 2026-06-04
## linux
- [cp 复制真实文件而不是 symbol link](linux/cp-symbol-link.md) - 2025-12-18，2025-03-05
- [格式化硬盘为 exfat](linux/format-drive-exfat.md) - 2025-02-03
- [源码编译安装 htop](linux/install-htop-from-source.md) - 2025-01-12，2025-01-06
## llm
- [langfuse 会在获取 prompt 失败时使用已缓存的结果](llm/langfuse-get-prompt-ttl.md) - 2025-06-18
## mac
- [Mac 检查 DNS 设置并重置](mac/dns-check-and-reset.md) - 2026-12-20
- [Mac 定时切换主题](mac/mac-auto-theme-switch.md) - 2026-04-15
## milvus
- [Milvus invalid dim 错误的具体含义](milvus/milvus-invalid-dim.md) - 2024-12-08
## ml
- [将 hf 模型复制到指定目录](ml/copy-hf-model-to-new-dir.md) - 2026-06-11
- [HuggingFace Transformers 加载模型时 CPU 内存的真实占用](ml/hf-load-model-memory.md) - 2026-04-30
## mysql
- [MySQL 自动回收旧连接和 pre ping](mysql/recycle-and-pre-ping.md) - 2025-05-14
## nicegui
- [NiceGUI 报错 Invalid websocket upgrade](nicegui/invalid-websocket-upgrade.md) - 2025-12-10
## python
- [fastapi run 与 uvicorn 的区别](python/fastapi-run-vs-uvicorn.md) - 2026-12-23
- [为不同项目的 Notebook 自动设置工作目录](python/jupyter-notebook-custom-kernel-working-directory.md) - 2026-10-22，2026-10-15
- [pandas 3 的新变化](python/pandas-3.md) - 2026-02-12
- [使用 `itertools.pairwise` 进行相邻元素对儿遍历](python/itertools-pairwise.md) - 2025-12-23
- [使用 f-string 格式化日期时间](python/format-datetime-with-f-string.md) - 2025-12-18
- [`nan` 比较与最大值陷阱](python/nan-comparison.md) - 2025-11-21，2025-09-16
- [防止 pandas 误识别 NA 值](python/prevent-na-values-in-pandas.md) - 2025-09-16，2025-07-02
- [uv 安装私有 devpi 上的 package](python/uv-devpi.md) - 2025-05-28
- [pandas 中的时区转换](python/pandas-timezone-conversion.md) - 2025-04-28
- [pandas `resample()` 会自动添加缺失的 freq](python/pandas-resample-auto-add-missing-freq.md) - 2025-03-31
- [concurrent 中的 `map` 与 `submit`](python/concurrent-map-vs-submit.md) - 2025-02-22
- [finally 在 continue 后仍会执行](python/try-continu-finally.md) - 2025-02-20
- [在 dataclass 中设置 mutable 类型的默认值](python/dataclass-mutable-default-value.md) - 2025-01-06
- [try/finally 的执行逻辑](python/try-finally.md) - 2024-12-23
## sqlite
- [增加新字段到现有数据库中，并设置默认值](sqlite/add-field-to-existing-sqlite-table.md) - 2025-01-03
