# Housing Price Forecasting: Inference Optimization and Backend Reliability

## 1. Project Background

该项目是一个基于深度学习的房价预测服务。用户通过 Backend API 提交房屋信息，后端完成特征处理，将处理后的数据转换为模型所需的输入格式，执行模型推理并返回预测房价。

整个 inference pipeline 包含以下阶段：

1. API Request Handling
2. Input Validation
3. Feature Preprocessing
4. Model Inference
5. Output Validation
6. API Response

项目的主要目标不是优化模型本身的预测准确率，而是通过优化特征处理和后端数据处理，提高推理服务的可靠性，降低请求失败率和端到端延迟。

最终的优化成果是将 Inference Execution Failure Rate 降低30%。

以下技术实现以 Python、NumPy、PyTorch 和 FastAPI 为例。具体测试数值为说明性数据，需要使用实际项目记录替换。

---

## 2. Problem Identification：使用 Prometheus + Grafana 发现问题

### 2.1 Monitoring Setup

使用 Prometheus 收集推理服务的运行指标，并通过 Grafana 持续监控服务的性能和可靠性。

主要监控以下指标：

- `inference_requests_total`：推理请求总数。
- `inference_failures_total`：推理失败请求数。
- `preprocessing_duration_seconds`：特征处理耗时。
- `inference_duration_seconds`：推理流程耗时。
- `preprocessing_timeout_total`：特征处理超时次数。
- `invalid_output_total`：模型未能返回有效预测结果的次数。

Inference Execution Failure Rate 定义为：

$$
Failure\ Rate = \frac{Failed\ Inference\ Requests}{Total\ Inference\ Requests}
$$

使用 Prometheus Counter 统计请求数量，并通过 label 区分不同失败原因。

```python
from prometheus_client import Counter, Histogram

INFERENCE_REQUESTS = Counter(
    "inference_requests_total",
    "Total inference requests"
)

INFERENCE_FAILURES = Counter(
    "inference_failures_total",
    "Failed inference requests",
    ["reason"]
)

PREPROCESSING_LATENCY = Histogram(
    "preprocessing_duration_seconds",
    "Feature preprocessing latency"
)

INFERENCE_LATENCY = Histogram(
    "inference_duration_seconds",
    "End-to-end inference pipeline latency"
)
```

通过 Grafana 观察失败率、延迟变化及错误原因分布，发现服务存在两类主要问题。

### 2.2 Problem A：低效的特征处理导致请求超时

在较高并发量下，推理请求的 P95 latency 明显增加，同时 preprocessing timeout 的数量上升。

进一步检查各阶段的执行时间后，发现主要瓶颈并不在模型的 forward pass，而在模型执行之前的 feature preprocessing。

原始房屋数据需要经过多个处理步骤：

- Numerical feature normalization
- Categorical feature encoding
- Geographical feature extraction
- Missing value handling
- Tensor conversion

这些操作包含重复计算、重复文件加载以及不必要的 Python 循环。

单次请求的额外开销可能并不严重，但在并发请求增加时，会消耗大量 CPU 资源，导致请求积压，并最终超过服务的 timeout threshold。

因此，部分请求在模型开始执行之前就已经超时。

### 2.3 Problem B：合法格式的输入导致无效预测结果

另一个问题是部分请求没有出现明显的 HTTP 或运行时异常，但最终返回的预测结果为 `N/A`、`null` 或 `NaN`，而不是有效房价。

例如：

```json
{
    "square_feet": 1800,
    "bedrooms": 3,
    "bathrooms": 2,
    "zipcode": "99999",
    "year_built": 2005
}
```

原始 API validation 只检查 ZIP code 是否为五位数字。

因此，`99999` 能够通过格式检查，但它不一定是有效的 USPS ZIP code，也可能不存在于模型所使用的地理特征数据库中。

当后端根据该 ZIP code 查询地理特征时，无法获得对应的地区数据，例如：

- Historical median housing price
- Population density
- Median household income
- School district information

缺失的地理特征可能被转换成 `NaN`，并进一步传播到模型输入和输出中，最终导致无效预测结果。

这说明原有系统只有基本的 syntactic validation（语法和格式校验），缺少 semantic validation（语义校验）和 model input validation。

为了准确衡量服务可靠性，将返回无效预测结果的请求也纳入 inference failure 的统计范围，而不是仅仅统计 HTTP 500。

---

## 3. Dive Deep：使用 cProfile 定位性能瓶颈

### 3.1 为什么选择 cProfile？

Prometheus 和 Grafana 可以帮助发现性能问题，但无法直接告诉开发人员具体哪个 Python 函数消耗了最多的执行时间。

例如，Prometheus 可以发现 feature preprocessing 的 P95 latency 明显增加，但不能判断问题究竟来自：

- Numerical feature transformations
- Loading preprocessing artifacts
- Geographic feature calculation
- Data serialization
- Tensor conversion

因此，需要进一步使用 profiling 工具分析代码执行过程。

选择 `cProfile` 的主要原因如下：

第一，`cProfile` 是 Python 标准库自带的 profiler，不需要安装额外依赖，也不需要修改现有系统架构。

第二，它可以统计每个 Python 函数的调用次数、执行时间以及包含子函数调用在内的累计执行时间。

第三，当前问题主要发生在 CPU 端的 Python 特征处理代码，而不是 GPU kernel 或 PyTorch 模型算子。因此，相比 PyTorch Profiler 或 NVIDIA Nsight Systems，cProfile 更适合进行第一轮性能定位。

第四，cProfile 可以在本地或者测试环境中独立运行 feature preprocessing pipeline，不需要对整个生产环境持续开启 profiling。

### 3.2 如何使用 cProfile？

首先构建一个包含代表性房屋数据的测试数据集。

然后重复执行 preprocessing pipeline，获得足够稳定的 profiling 结果。

```python
import cProfile
import pstats

def benchmark_preprocessing():
    for request in test_requests:
        preprocess(request)

profiler = cProfile.Profile()

profiler.enable()

benchmark_preprocessing()

profiler.disable()

stats = pstats.Stats(profiler)

stats.strip_dirs()
stats.sort_stats("cumulative")
stats.print_stats(20)
```

这段代码会运行特征处理流程，并按照累计执行时间从高到低输出耗时最多的20个函数。

### 3.3 如何阅读 cProfile 的结果？

**ncalls**

表示函数被调用的次数。

如果某个函数本来只需要在服务启动时执行一次，却在每次请求中都被调用，就可能存在重复初始化或重复计算问题。

**tottime**

表示函数自身的执行时间，不包括它调用的其他函数。

如果一个函数的 tottime 很高，通常需要检查该函数内部是否存在低效的 Python 循环、复杂计算或不必要的数据处理。

**cumtime**

表示函数自身及其调用的所有子函数的累计执行时间。

如果一个函数的 cumtime 很高，但 tottime 很低，说明真正的性能瓶颈可能位于它调用的其他函数中。

**percall**

表示每次函数调用的平均执行时间。

该指标可以用于判断一个函数是因为单次执行成本过高，还是因为调用次数过多而消耗了大量时间。

### 3.4 如何定位具体的三个瓶颈？

首先按照 cumulative time 排序，找到消耗最多执行时间的函数调用路径。

```python
stats.sort_stats("cumulative").print_stats(20)
```

然后按照 total time 排序，寻找函数自身的计算瓶颈。

```python
stats.sort_stats("tottime").print_stats(20)
```

必要时还可以检查某个函数由谁调用，以及它调用了哪些其他函数。

```python
stats.print_callers("preprocess")
stats.print_callees("preprocess")
```

针对该项目，需要重点验证以下三个问题。

**Bottleneck 1：低效的 Feature Transformations**

发现 numerical feature transformation 需要处理大量 Python 层面的循环。

如果相关函数的 `tottime` 较高，说明大量时间消耗在函数自身的计算过程中。

因此，可以进一步检查是否能够使用 NumPy vectorization 替代逐个特征的 Python 循环。

**Bottleneck 2：重复加载 Preprocessing Artifacts**

发现 `joblib.load()` 或类似的文件加载函数在每次推理请求中都被调用。

其 `ncalls` 随请求数量线性增加，累计执行时间也较高。

但是 scaler、encoder 等 preprocessing artifacts 在同一个模型版本的生命周期内通常不会发生变化。

因此，没有必要在每次请求中重新加载。

**Bottleneck 3：重复计算 Geographic Features**

发现地理特征查询和计算函数具有较高的 `cumtime`，并且会重复处理相同 ZIP code。

进一步分析后发现，部分地区特征不会随单次预测请求发生变化，因此可以提前计算，并在推理过程中直接查询。

需要注意，cProfile 主要用于定位函数级别的性能瓶颈，其 profiling 过程本身会引入一定开销。因此，不应直接使用 cProfile 的运行时间作为最终的生产延迟指标。

---

## 4. Solution A：优化 Feature Preprocessing

### 4.1 Vectorized Feature Transformations

原始实现使用 Python 循环，对每个 numerical feature 分别执行标准化。

```python
def normalize_features(features, means, stds):
    normalized = []

    for i in range(len(features)):
        value = (
            features[i] - means[i]
        ) / stds[i]

        normalized.append(value)

    return normalized
```

这种实现需要 Python interpreter 逐个执行循环，并进行多次数值访问和对象操作。

当输入包含大量特征或者需要处理多条记录时，这部分开销会不断增加。

优化后的实现使用 NumPy vectorization。

```python
import numpy as np

def normalize_features(features, means, stds):
    features = np.asarray(
        features,
        dtype=np.float32
    )

    return (features - means) / stds
```

其中，`means` 和 `stds` 在服务初始化阶段已经转换为 NumPy arrays。

NumPy 可以通过底层编译后的代码批量执行数值计算，从而减少 Python interpreter 的循环开销。

这一优化尤其适用于高维特征以及批量特征处理。对于只有少量特征的单条请求，需要通过 benchmark 确认收益，因为 NumPy array 创建本身也存在开销。

优化过程中还需要保证新的实现与原始实现产生一致的特征结果。

```python
np.testing.assert_allclose(
    original_features,
    optimized_features,
    rtol=1e-5,
    atol=1e-6
)
```

这样可以确保性能优化没有意外改变模型输入。

### 4.2 Preloaded Preprocessing Artifacts

模型训练完成后，通常会保存一些推理阶段需要重复使用的对象，包括：

- StandardScaler
- Categorical Encoder
- Feature Mapping
- Feature Configuration
- Training Statistics

原始实现可能在每次预测请求中加载这些文件。

```python
import joblib

def preprocess(request):
    scaler = joblib.load("scaler.pkl")
    encoder = joblib.load("encoder.pkl")

    features = transform(
        request,
        scaler,
        encoder
    )

    return features
```

这种设计会在每次请求中产生额外的 disk I/O 和 object deserialization 开销。

实际上，这些 artifacts 与模型版本绑定，不需要随着每次请求重新加载。

因此，将加载操作移动到服务启动阶段。

```python
import joblib

scaler = joblib.load("scaler.pkl")
encoder = joblib.load("encoder.pkl")

def preprocess(request):
    features = transform(
        request,
        scaler,
        encoder
    )

    return features
```

优化之后，服务只需要在初始化时加载一次 preprocessing artifacts，后续请求直接复用内存中的对象。

这样可以减少：

- Repeated disk I/O
- Object deserialization
- Repeated object initialization
- Unnecessary CPU overhead

在实际部署中，应该将 preprocessing artifacts 与模型版本统一管理，避免模型更新后仍然使用旧版本的 scaler 或 encoder。

同时，确保这些对象在并发推理过程中仅用于读取或转换，而不会被不同请求修改。

### 4.3 Precompute Geographic Features

房价预测模型通常需要使用大量与地理位置有关的特征。

例如：

- Historical regional housing prices
- Population density
- Median household income
- School district ratings

这些特征通常由 ZIP code 决定，不需要针对每一条房价预测请求重新计算。

原始实现可能在每次请求中查询地区数据并计算相关统计量。

```python
def get_geo_features(zipcode):
    records = load_regional_records(zipcode)

    median_price = calculate_median_price(records)

    population_density = calculate_density(records)

    return [
        median_price,
        population_density
    ]
```

如果大量请求来自相同地区，就会产生大量重复的查询和计算。

优化方案是将这部分计算从 online inference pipeline 移动到 offline feature preprocessing。

提前为支持的 ZIP codes 计算对应的地理特征，并保存为 feature mapping。

```python
geo_feature_store = {
    "10001": [850000, 21000],
    "10002": [720000, 28000],
    "10003": [910000, 25000]
}
```

服务启动时加载 feature mapping，推理过程中直接根据 ZIP code 查询。

```python
def get_geo_features(zipcode):
    return geo_feature_store[zipcode]
```

原本需要在每次请求中执行的数据查询和聚合计算，被替换为平均时间复杂度为 $O(1)$ 的 dictionary lookup。

这样可以显著减少在线特征处理的计算量。

对于会随时间变化的地理特征，例如地区历史平均房价，可以定期重新计算 feature store，并通过版本管理保证数据更新的一致性。

这一优化的本质是将可提前执行的计算从 online critical path 转移到 offline processing pipeline。

---

## 5. Solution B：Improving Backend Validation

### 5.1 Syntactic Validation 与 Semantic Validation

原始 backend validation 只检查输入数据是否符合 API schema。

例如：

```python
from pydantic import BaseModel, Field

class HousingRequest(BaseModel):
    square_feet: float = Field(gt=0)

    bedrooms: int = Field(ge=0)

    bathrooms: float = Field(ge=0)

    zipcode: str = Field(
        pattern=r"^\d{5}$"
    )
```

该实现能够检查 ZIP code 是否为五位数字，但无法判断：

- ZIP code 是否真实存在。
- ZIP code 是否属于模型支持的区域。
- ZIP code 是否存在于 geographic feature store。
- 对应的地理特征是否完整。
- 地理特征是否包含无效数值。

因此，输入通过 API validation，并不代表能够成功执行模型推理。

解决方案是在 syntactic validation 之外增加 semantic validation。

### 5.2 Validate Geographic Feature Availability

在进入模型推理之前，检查输入 ZIP code 是否存在于当前模型所使用的 geographic feature store 中。

```python
from fastapi import HTTPException

def get_geo_features(zipcode):
    if zipcode not in geo_feature_store:
        raise HTTPException(
            status_code=422,
            detail="Unsupported ZIP code"
        )

    return geo_feature_store[zipcode]
```

这样，类似 `99999` 的输入不会继续进入后续的推理流程，而是获得明确的错误响应。

这一措施可以防止无效地理特征传播到模型内部，同时避免浪费计算资源。

不过，仅仅将原本返回 `N/A` 的请求转换为 HTTP 422，并没有提高这些请求获得有效预测结果的概率。

因此，还需要进一步区分不同情况。

### 5.3 Handling Missing but Recoverable Features

部分 ZIP code 真实存在，但是 feature store 中可能缺少某些地理特征。

如果模型在训练阶段已经支持 missing-value handling，可以使用相同的处理策略恢复有效输入。

例如，使用训练阶段计算的 median values：

```python
import numpy as np

def fill_missing_features(features, medians):
    features = np.asarray(
        features,
        dtype=np.float32
    )

    missing = np.isnan(features)

    features[missing] = medians[missing]

    return features
```

如果模型训练时支持更高层级的地区特征，也可以采用 county-level 或 state-level fallback。

例如，当 ZIP-level historical median housing price 不可用时，使用模型训练阶段已经支持的 county-level 特征。

但是，这种 fallback 必须与模型训练阶段的数据处理策略保持一致。

不能为了提高请求成功率，随意为未知 ZIP code 填充不相关的地区数据，否则虽然减少了 inference failures，却可能严重降低预测质量。

对于确实无法恢复的输入，应返回明确的 validation error。

### 5.4 Model Input Validation

即使原始 API 输入合法，经过特征处理之后仍然可能产生无效数据。

因此，在执行模型推理之前，需要检查最终输入是否符合 model input contract。

```python
import numpy as np

def validate_model_input(features):
    if features.ndim != 2:
        raise ValueError(
            "Invalid input dimensions"
        )

    if features.shape[1] != EXPECTED_FEATURES:
        raise ValueError(
            "Invalid number of features"
        )

    if features.dtype != np.float32:
        raise ValueError(
            "Invalid feature dtype"
        )

    if not np.isfinite(features).all():
        raise ValueError(
            "Non-finite feature values"
        )
```

主要检查以下内容：

- Feature dimensions
- Feature count
- Data type
- NaN values
- Infinite values

将 validation 放在 CPU 端完成，可以避免无效数据进入模型，也能减少不必要的 GPU 计算和数据传输。

### 5.5 Output Validation

原始系统可能只判断模型是否成功执行，却没有判断模型输出是否为有效房价。

因此，即使模型返回 `NaN`，后端仍然可能认为请求执行成功。

增加 output validation：

```python
import math

def validate_prediction(prediction):
    if not math.isfinite(prediction):
        raise ValueError(
            "Non-finite model prediction"
        )

    if prediction <= 0:
        raise ValueError(
            "Invalid predicted housing price"
        )

    return prediction
```

只有模型返回符合业务要求的有效预测值，才将请求标记为 successful inference。

这一步本身不会修复模型产生的无效预测，但能够避免服务将无效输出错误地统计为成功，并帮助监控系统准确识别失败原因。

---

## 6. Performance Testing：优化前后的对照测试

### 6.1 Testing Methodology

为了验证优化效果，需要在相同测试条件下运行原始版本和优化后的版本。

不需要引入复杂的外部负载测试工具，可以直接使用 Python 标准库实现轻量级 benchmark。

需要控制以下变量：

- 相同模型权重。
- 相同测试数据集。
- 相同请求数量。
- 相同并发量。
- 相同 CPU 和 GPU 资源。
- 相同 timeout threshold。
- 相同成功和失败判定标准。
- 相同缓存预热条件。

测试数据集应包含正常请求、地理特征缺失但可恢复的请求，以及格式正确但不受支持的 ZIP code 请求。

对于不同请求类别，分别记录成功率和失败原因，避免由于测试数据分布变化产生不公平的比较。

### 6.2 Single-Function Benchmark

首先验证 feature preprocessing 本身是否变快。

可以使用 Python 内置的 `timeit`。

```python
import timeit

baseline_time = timeit.repeat(
    lambda: baseline_preprocess(valid_request),
    repeat=5,
    number=1000
)

optimized_time = timeit.repeat(
    lambda: optimized_preprocess(valid_request),
    repeat=5,
    number=1000
)

print(
    "Baseline:",
    min(baseline_time) / 1000
)

print(
    "Optimized:",
    min(optimized_time) / 1000
)
```

该测试分别执行原始和优化后的 preprocessing function，每轮执行1000次，共重复5轮。

这样可以初步验证 vectorization、artifact preloading 和 geographic feature precomputation 是否降低了特征处理开销。

但是，single-function benchmark 无法反映并发请求产生的排队时间，也不能直接衡量端到端请求失败率。

因此，需要进一步进行 concurrent request testing。

### 6.3 Concurrent Request Testing

使用 Python 标准库中的 `concurrent.futures.ThreadPoolExecutor`、`urllib.request` 和 `time.perf_counter()` 构建简单的 HTTP load test。

```python
import json
import math
import time

from urllib.request import Request, urlopen
from urllib.error import HTTPError, URLError
from concurrent.futures import ThreadPoolExecutor


def send_request(url, payload, timeout):
    start = time.perf_counter()

    status = "success"

    try:
        request = Request(
            url,
            data=json.dumps(payload).encode(),
            headers={
                "Content-Type": "application/json"
            },
            method="POST"
        )

        with urlopen(
            request,
            timeout=timeout
        ) as response:

            result = json.loads(
                response.read()
            )

            prediction = result.get("price")

            if (
                not isinstance(
                    prediction, (int, float)
                )
                or not math.isfinite(prediction)
                or prediction <= 0
            ):
                status = "invalid_output"

    except TimeoutError:
        status = "timeout"

    except HTTPError as error:
        if error.code == 422:
            status = "validation_rejected"
        else:
            status = f"http_{error.code}"

    except URLError as error:
        if isinstance(
            error.reason, TimeoutError
        ):
            status = "timeout"
        else:
            status = "connection_error"

    except (ValueError, TypeError):
        status = "invalid_output"

    latency = time.perf_counter() - start

    return status, latency
```

使用固定数量的 workers 模拟并发请求。

```python
def run_load_test(
    url,
    requests,
    concurrency=20,
    timeout=1.0
):
    with ThreadPoolExecutor(
        max_workers=concurrency
    ) as executor:

        results = list(
            executor.map(
                lambda payload: send_request(
                    url,
                    payload,
                    timeout
                ),
                requests
            )
        )

    return results
```

分别测试原始版本和优化版本。

```python
baseline_results = run_load_test(
    baseline_url,
    test_requests
)

optimized_results = run_load_test(
    optimized_url,
    test_requests
)
```

这种测试方式不需要 Locust 或其他第三方负载测试工具。

它适合小规模工程项目中的并发对照测试，但属于固定并发数的测试方式，并不保证两个版本具有完全相同的每秒请求到达率。对于需要严格控制 QPS 的实验，可以增加固定时间间隔的请求发送逻辑。

### 6.4 Calculate Failure Rate and P95 Latency

使用 Python 内置的 `collections.Counter` 对请求结果进行分类。

```python
from collections import Counter

def summarize(results):
    counts = Counter(
        status
        for status, _ in results
    )

    total = len(results)

    successful = counts["success"]

    rejected = counts[
        "validation_rejected"
    ]

    server_failures = (
        total - successful - rejected
    )

    latencies = sorted(
        latency
        for _, latency in results
    )

    p95_index = (
        math.ceil(len(latencies) * 0.95) - 1
    )

    return {
        "total_requests": total,

        "success_rate":
            successful / total,

        "server_failure_rate":
            server_failures / total,

        "validation_rejection_rate":
            rejected / total,

        "end_to_end_failure_rate":
            (total - successful) / total,

        "p95_latency":
            latencies[p95_index],

        "error_breakdown":
            dict(counts)
    }
```

比较两个版本的测试结果。

```python
baseline = summarize(baseline_results)

optimized = summarize(optimized_results)

before = baseline["server_failure_rate"]
after = optimized["server_failure_rate"]

if before > 0:
    reduction = (before - after) / before

    print("Error reduction:", reduction)

print("Baseline:", baseline)
print("Optimized:", optimized)
```

通过这种方式，可以直接获得优化前后的错误率、请求成功率、P95 latency 和不同失败原因的数量。

需要注意，客户端 timeout 无法直接说明超时发生在 preprocessing、model inference 还是其他后端环节。因此，还需要结合服务端 Prometheus metrics 确认具体原因。

另外，服务端主动返回的 validation error 通常比正常推理更快，所以应该额外比较成功请求的 latency，以及 preprocessing 自身的 latency，防止大量快速拒绝请求人为降低整体 P95 latency。

---

## 7. Result Evaluation：使用 Prometheus 量化优化成果

### 7.1 Instrumenting Preprocessing Latency

使用 Prometheus Histogram 自动记录 preprocessing function 的运行时间。

```python
@PREPROCESSING_LATENCY.time()
def preprocess(request):
    features = transform_features(request)

    geo_features = get_geo_features(
        request.zipcode
    )

    return combine_features(
        features,
        geo_features
    )
```

通过 PromQL 获取过去5分钟的 preprocessing P95 latency。

```promql
histogram_quantile(
    0.95,
    sum by (le) (
        rate(
            preprocessing_duration_seconds_bucket[5m]
        )
    )
)
```

P95 latency 表示95%的特征处理操作能够在该时间范围内完成。

相比 average latency，P95 latency 更适合发现部分请求因为资源竞争、文件加载或者重复计算产生的高延迟问题。

Histogram 的 bucket boundaries 应根据实际 preprocessing latency 设置，否则 P95 的估算精度可能不足。

### 7.2 Tracking Failure Reasons

通过 Prometheus Counter 的 labels 区分失败原因。

```python
INFERENCE_FAILURES.labels(
    reason="preprocessing_timeout"
).inc()
```

```python
INFERENCE_FAILURES.labels(
    reason="invalid_output"
).inc()
```

```python
INFERENCE_FAILURES.labels(
    reason="model_execution_error"
).inc()
```

每个失败请求只应被计入一次最终失败原因，避免同一个异常同时被多个处理阶段重复统计。

查询 preprocessing timeout rate：

```promql
sum(
    rate(
        inference_failures_total{
            reason="preprocessing_timeout"
        }[5m]
    )
)
/
sum(
    rate(inference_requests_total[5m])
)
```

查询 invalid output rate：

```promql
sum(
    rate(
        inference_failures_total{
            reason="invalid_output"
        }[5m]
    )
)
/
sum(
    rate(inference_requests_total[5m])
)
```

查询整体 inference execution failure rate：

```promql
sum(
    rate(inference_failures_total[5m])
)
/
sum(
    rate(inference_requests_total[5m])
)
```

这里的 `inference_requests_total` 应统计通过 API validation 后进入 inference pipeline 的请求。

与此同时，还需要单独统计所有 API prediction requests 和 validation rejections，以便判断错误率下降是否仅仅来自请求被提前拒绝。

### 7.3 Quantifying the 30% Improvement

假设原始版本在10,000次请求中产生了100次服务端失败，其中60次是 preprocessing timeout，30次是 invalid output，另外10次来自其他异常。

原始 server-side failure rate 为：

$$
\frac{100}{10000}=1\%
$$

优化后，在相同测试数据和测试条件下，preprocessing timeout 降低至40次，invalid output 降低至20次，其他异常仍然为10次。

优化后的 server-side failure rate 为：

$$
\frac{70}{10000}=0.7\%
$$

相对改善幅度为：

$$
\frac{1\%-0.7\%}{1\%}=30\%
$$

其中：

- Feature preprocessing optimization 减少了20次超时。
- Backend validation 和受支持的 missing-feature handling 减少了10次 invalid output。
- 其他类型的异常没有变化。

需要特别强调，如果减少的10次 invalid output 全部被转换成 validation rejection，那么只能证明服务端内部错误率下降，不能证明整体请求失败率下降。

只有原本无法获得预测结果的请求，通过合法的数据修复或受支持的 fallback 成功获得有效预测，才能将这部分改善归因于 end-to-end prediction success rate。

因此，在实际评估过程中，应同时报告 server-side failure rate、validation rejection rate 和 end-to-end success rate。

---

## 8. Technical Trade-offs

**Vectorization**

向量化可以减少 Python interpreter overhead，但对于极少量特征，其收益可能被 NumPy array 初始化成本抵消。因此需要通过 benchmark 验证。

**Artifact Preloading**

预加载能够减少重复文件读取和反序列化开销，但增加了服务启动时间和常驻内存占用。还需要保证模型版本与 preprocessing artifacts 一致。

**Geographic Feature Precomputation**

预计算可以将重复计算移出 online inference pipeline，但需要额外的存储空间和数据更新机制。如果 feature store 更新不及时，可能影响预测质量。

**Backend Validation**

更严格的 validation 可以减少运行时异常，但不能通过简单拒绝请求来人为提高整体成功率。对于可恢复的数据问题，应优先采用训练阶段已经支持的修复策略。

**Monitoring Overhead**

Prometheus instrumentation 会产生少量额外开销。因此，应该使用低成本的 Counter 和 Histogram，并避免将 ZIP code、request ID 等高基数数据直接作为 metric labels。

---

## 9. Interview Answer

**Question: How did you optimize the inference service and reduce its error rate by 30%?**

**Situation**

I worked on a deep learning-based housing price forecasting service. While monitoring the service through Prometheus and Grafana, I identified two major sources of inference failures: request timeouts caused by inefficient feature preprocessing, and invalid prediction outputs caused by insufficient backend validation.

**Task**

My goal was to improve inference reliability and reduce serving latency without changing the underlying model architecture or compromising prediction quality.

**Action**

【Dive Deep】I first used Prometheus metrics to break down failures by reason and isolate preprocessing latency. Since the bottleneck was primarily in CPU-side Python code rather than GPU computation, I used cProfile to analyze function-level execution time and call frequency.

【Dive Deep】I identified three major optimization opportunities: inefficient feature transformations, repeated loading of preprocessing artifacts, and redundant geographic feature calculations.

【Invent and Simplify】I vectorized numerical feature transformations using NumPy, preloaded scalers and encoders during service initialization, and moved geographic feature calculations from the online inference path to an offline preprocessing pipeline.

【Insist on the Highest Standards】I also improved backend validation. For example, a ZIP code such as 99999 could pass the original format validation but was not supported by our geographic feature store, resulting in invalid model inputs and N/A predictions. I introduced semantic validation, model-compatible missing-feature handling, and input and output validation.

【Ownership】To verify the improvements, I implemented a lightweight concurrent load test using Python's built-in libraries. I compared the baseline and optimized versions under the same test dataset, concurrency level, hardware configuration, and timeout threshold.

**Result**

【Deliver Results】I used Prometheus to measure preprocessing latency, timeout rates, and invalid output rates before and after the optimization. These improvements collectively reduced the server-side inference failure rate by 30% while improving serving latency.
