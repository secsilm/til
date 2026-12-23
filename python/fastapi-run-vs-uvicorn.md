# fastapi run 与 uvicorn 的区别

## 问题

最近用 FastAPI 写了个模型服务接口，模型部署在 Triton 上，接口这边只需要做下分词、图片预处理等。程序的大致结构如下，很简单的一个 api 服务：

```python
from fastapi import FastAPI

from predictor import Predictor

app = FastAPI()
predictor = Predictor()  # 这里会加载分词器

# 以下是一些路由定义
```

启动命令如下：

```bash
fastapi run app.py --port 8000 --workers 2
```

然后我让 codex 帮我估计一下内存占用，然后在 compose 文件里指定下内存限制。结果 codex 告诉我要 实测内存占用 1.32 GB， 峰值 1.4，我感觉好像有点高，让它继续排查是哪里占用较大。结果说是分词器重复加载了 3 次，每个分词器大概小 400 MB。

那就奇怪了，worker 数量是 2，怎么就加载了 3 次？

原来根源在 `fastapi run` 命令。该命令为了找到 `app.py` 里的 FastAPI 实例，FastAPI CLI 会先在主进程里 import 一次 `app`，这样 `predictor = Predictor()` 就执行了一次。后面两个 worker 启动时又各自 import 了一次，加起来刚好 3 次。

## 解决方案

解决方案有两种：

### 使用 `uvicorn` 启动

虽然 fastapi 底层用的也是 uvicorn，但是 fastapi 为了自动发现 app 就会先 import 各个 python 文件，导致不必要的加载。我们可以直接使用 uvicorn 指定 app（就像 flask）:

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --workers 2
```

这种情况下，主进程负责绑定端口、启动和管理 worker 等，不需要 import `app`。测试结果显示，主进程的内存占用从 455 MiB 降到了 20 MiB，整个容器从 1.31 GiB 降到了 904 MiB。

### 使用 `lifespan`

即将 `Predictor()` 的初始化放到 FastAPI 的 `lifespan` 里：
```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.predictor = Predictor()
    yield

app = FastAPI(title="News Click Score API", lifespan=lifespan)

# 后面使用的时候就 request.app.state.predictor
```

这样即使用 `fastapi run`，主进程也只会 import 相关依赖，不会初始化 `Predictor`。但这样的话直接用 `request.app.state.predictor` 就没了自动补全，可以手动加个类型标注。

```python
predictor: Predictor = request.app.state.predictor
```

综合一下我还是倾向使用方案 1（至少目前是）。

_以上测试用的是 `fastapi-cli==0.0.35` 和 `uvicorn==0.58.0`。_

## 感想

回想起来，这似乎才是我期待的 ai 的正确用法，帮我发现我的 [unknown unknowns](https://claude.com/resources/articles/a-field-guide-to-claude-fable-finding-your-unknowns)，帮我自我进步，而不是让我退步。如果不是 ai，我可能很长一段时间内（甚至永远）都不会发觉这个问题，有了 ai，我们可以更方便做以前不能或者没时间做到的事情，从而帮助我们进步和拥有更多知识。但也更要警惕 ai 的一手包办使我们失去思考和理解问题的能力的风险。
