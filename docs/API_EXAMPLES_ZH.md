# 用 HTTP API 完成一次排盘

按 [README 的启动说明](../README.md#启动与停止)运行本地服务。另开一个终端，
执行 `curl -sS http://127.0.0.1:8000/healthz`，应看到 `{"status":"ok"}`。
下面的 curl 命令适用于 Bash（Windows 可用 Git Bash），Python 客户端只需标准库。

## 1. 指定六爻

`POST /api/qigua/specify` 的日期字段和 `yao_values` 写在同一层。
本例固定时间并将第一爻标为动爻，方便核对结果。

```bash
base=http://127.0.0.1:8000
qigua=$(curl -fsS "$base/api/qigua/specify" \
  -H 'Content-Type: application/json' \
  -d '{
    "yao_values": [1, 1, 1, 1, 1, 1],
    "changing_yao": [true, false, false, false, false, false],
    "year": 2026, "month": 8, "day": 9, "hour": 12
  }') && printf '%s\n' "$qigua"
```

- `yao_values` 必须正好有六项，从下到上排列，第一项对应初爻。用整数 `0` 表示阴，`1` 表示阳。
- `changing_yao` 的六个布尔值与爻一一对应。省略该字段时默认为六个 `false`。
- 时间按本地民用时间处理。指定日期要同时给出 `year`（1900–2099）、`month`、`day`，
  省略的时、分、秒默认为 0。完全省略日期和时间时使用服务端当前时间。

## 2. 把起卦响应原样交给排盘接口

上一步的完整响应就是 `POST /api/paipan/` 的请求 JSON。
注意 `yao_values` 已变成 `yao_list`，时间放在 `timestamp` 中。

```json
{
  "yao_list": [1, 1, 1, 1, 1, 1],
  "changing_yao": [true, false, false, false, false, false],
  "timestamp": {"year": 2026, "month": 8, "day": 9, "hour": 12, "minute": 0, "second": 0}
}
```

若直接构造排盘请求，`yao_list`、`changing_yao`、`timestamp` 都要提供。
`timestamp` 中的年、月、日、时必填，分、秒默认是 0。

在第一步的终端继续执行，保留路径末尾的 `/`。

```bash
curl -fsS "$base/api/paipan/" \
  -H 'Content-Type: application/json' \
  --data-binary "$qigua"
```

成功时返回 HTTP 200。以下仅摘录本例的部分字段，完整结构见
[交互式文档](http://127.0.0.1:8000/docs)中的 `GuaDataModel`。

```json
{
  "ben_gua_name": "乾为天",
  "bian_gua_name": "天风姤",
  "shi_yao": 6,
  "ying_yao": 3,
  "gan_zhi": {"year": "丙午", "month": "丙申", "day": "乙卯", "hour": "壬午"},
  "xunkong": ["子", "丑"]
}
```

| 响应字段 | 如何读取 |
|---|---|
| `ben_gua_name`、`bian_gua_name` | 本卦名和变卦名。没有动爻时，变卦名为空字符串。 |
| `yao_list` | 六个爻对象。这里的元素已从整数变成对象，包含爻位 `position`、阴阳 `yin_yang` 和是否为动爻 `is_changing` 等。 |
| `shi_yao`、`ying_yao` | 世爻、应爻的位置，取值为 1 到 6。对应数组下标时要减 1。 |
| `gan_zhi`、`xunkong` | 年、月、日、时的干支，以及两个空亡地支。 |
| `relations`、`analysis` | 关系数据及规则分析。读取可选的 `analysis` 前先判断是否为 `null`。 |

## Python 客户端

这段代码独立完成两次请求。任一步发生 HTTP 错误时，程序会显示状态码和响应体并退出。

```python
import json
from urllib.error import HTTPError, URLError
from urllib.request import Request, urlopen

base = "http://127.0.0.1:8000"


def post(path, payload):
    req = Request(
        base + path,
        data=json.dumps(payload).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    try:
        with urlopen(req, timeout=10) as response:
            return json.load(response)
    except HTTPError as exc:
        body = exc.read().decode("utf-8", errors="replace")
        raise SystemExit(f"{path} 返回 HTTP {exc.code}，响应为 {body}") from exc
    except URLError as exc:
        raise SystemExit(f"无法连接 {base}，请检查服务与端口。{exc.reason}") from exc


qigua = post("/api/qigua/specify", {
    "yao_values": [1, 1, 1, 1, 1, 1],
    "changing_yao": [True, False, False, False, False, False],
    "year": 2026, "month": 8, "day": 9, "hour": 12,
})
chart = post("/api/paipan/", qigua)
print(chart["ben_gua_name"], chart["bian_gua_name"])
print([line["position"] for line in chart["yao_list"] if line["is_changing"]])
```

预期输出的第二行列出动爻位置。

```text
乾为天 天风姤
[1]
```

## 排查错误

只传五个爻值可以复现 HTTP 422。这里用 `-i` 同时查看响应头和正文。

```bash
curl -sS -i http://127.0.0.1:8000/api/qigua/specify \
  -H 'Content-Type: application/json' \
  -d '{"yao_values": [1, 1, 1, 1, 1]}'
```

```json
{
  "detail": [
    {
      "type": "too_short",
      "loc": ["body", "yao_values"],
      "msg": "List should have at least 6 items after validation, not 5",
      "input": [1, 1, 1, 1, 1],
      "ctx": {"field_type": "List", "min_length": 6, "actual_length": 5}
    }
  ]
}
```

`loc` 指向请求体中的 `yao_values`，`ctx` 表明长度应至少为 6，实际只有 5。
把该数组补齐至六项，再提交请求。

| HTTP 状态码 | 处理方式 |
|---|---|
| 404 | 检查接口路径。按名称查卦辞时，若 `detail` 为 `卦不存在`，检查卦名。 |
| 405 | 检查方法和路径。在带前端目录的源码环境中，`POST /api/paipan` 省略末尾的 `/` 会返回 405。请用 `POST /api/paipan/`。 |
| 422 | 若 `detail` 是数组，逐项查看 `loc` 和 `type`。除了数组长度，还应检查日期是否合法、有无多余字段，以及是否误把第一步的请求当成第二步的输入。若为字符串 `排盘数据无效`，请检查传给排盘接口的完整起卦结果。 |
| 500 | 排盘接口返回 `{"detail":"排盘失败"}` 时，保留可复现的脱敏输入，查看服务端日志。 |
