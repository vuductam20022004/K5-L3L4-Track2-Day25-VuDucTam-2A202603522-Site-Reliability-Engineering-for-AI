# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Vũ Đức Tâm · MSSV: 2A202603522 · Máy đo (CPU, số lõi, OS, Python): Intel64 Family 6 Model 141 Stepping 1 (12 luồng logic), Windows 11 (10.0.26300), Python 3.14.10

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- **SLI đã chọn** (khớp [submission/slo.json](../submission/slo.json) và `results/baseline.json`):
  1. **Availability SLI:** Tỉ lệ request trả HTTP `200` trên tổng request hợp lệ (`success_rate`), SLO **≥ 99% trong cửa sổ 30 ngày**.
  2. **Latency SLI (TTFT):** Phân vị **p95 TTFT ≤ 800 ms** (`ttft_ms.p95`), đo end-to-end từ lúc gateway nhận request đến token SSE đầu tiên (bao gồm cả thời gian xếp hàng, retry và backoff).
  3. **Goodput SLI tổng hợp (`good_rate`):** Tỉ lệ request đồng thời `status == 200` **và** `ttft_ms ≤ 800 ms`.
  4. **SLI theo dõi bổ trợ (TPOT):** `tpot_ms.p50 / p95` (thời gian sinh mỗi output token tiếp theo) để theo dõi tốc độ đọc streaming.
- **Lý do không gộp TTFT và TPOT thành một "latency":**
  - Với LLM streaming, người dùng cảm nhận độ phản hồi ngay ở token đầu (**TTFT**, bị chi phối bởi hàng đợi slot, prefill prompt, retry/backoff), trong khi tổng thời gian hoàn tất lại phụ thuộc tuyến tính vào độ dài câu trả lời ($\text{total} \approx \text{TTFT} + (N_{\text{out}} - 1)\cdot\text{TPOT}$).
  - Nếu gộp thành một chỉ số "total latency", câu trả lời dài sẽ làm méo số đo ngay cả khi hệ thống rất nhanh; ngược lại, khi hàng đợi nghẽn (TTFT nhảy lên nhiều giây) nhưng TPOT vẫn 8 ms/token, tổng latency che giấu nguyên nhân gốc giữa **nghẽn tiếp nhận/prefill** và **nghẽn tốc độ decode**. Hai chỉ số tối ưu theo hai cơ chế khác nhau nên bắt buộc tách riêng.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:
- Từ `results/baseline.requests.jsonl` (137 dòng, toàn bộ `status == 200`), chạy Python tính lại trên danh sách `ttft = sorted(r["ttft_ms"] for r in ok)`:
  - Dùng công thức nearest-rank giống `vlab/gateway.py` (`ttft[int(q * len(ttft))]`): `n = 137`, **p50 = 130.5 ms**, **p95 = 176.7 ms** (chỉ số `int(0.95 * 137) = 130`), **p99 = 224.0 ms**.
  - **So sánh với `results/baseline.json`:** Khớp tuyệt đối (`p50: 130.5`, `p95: 176.7`, `p99: 224.0`, `tpot_ms.p50: 8.4`, `tpot_ms.p95: 8.7`, `success_rate: 1.0`, `good_rate: 1.0`, `meets_slo: true`).
  - Lưu ý: nếu tính bằng nội suy tuyến tính (`statistics.quantiles(ttft, n=100)[94]`) sẽ cho `177.5 ms` (lệch `+0.8 ms`) do khác phương pháp làm tròn phân vị, không phải do sai dữ liệu.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):
- Tổng thời gian cửa sổ 30 ngày: $30 \times 24 \times 60 = 43{,}200\text{ phút}$.
- Với SLO availability 99%, tỉ lệ lỗi cho phép (error budget) là $1 - 0.99 = 1\%$:
  - **Theo thời gian:** $43{,}200 \times 0.01 = \mathbf{432\text{ phút}}$ (7 giờ 12 phút downtime tương đương trong 30 ngày).
  - **Theo số request ở lưu lượng 300 req/phút:** Tổng lưu lượng 30 ngày là $43{,}200 \times 300 = 12{,}960{,}000\text{ request}$ ⇒ ngân sách lỗi tối đa là $12{,}960{,}000 \times 0.01 = \mathbf{129{,}600\text{ request lỗi}}$.

---

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook (mỗi bước đo bằng `lab.py chaos`, định dạng `success_rate / p95 TTFT (ms) / amplification`):

| Thay đổi | `errors` (20% 503) | `outage` (`main-large` sập) | `ratelimit` (ITPM 15k, 429) |
|---|---|---|---|
| `starter` (`results/before/chaos.json`) | `0.7681 / 161.8 / 1.000` | `0.0000 / None / 1.000` | `0.8519 / 193.0 / 1.000` |
| `+ is_retryable + backoff_delay` (tôn trọng `retry-after` ≤ 2 s) `+ max_attempts=3` | `1.0000 / 226.0 / 1.290` | `0.0000 / None / 3.000` | `0.9259 / 2169.4 / 1.333` |
| `+ backoff_delay` giới hạn trần `retry-after` ≤ 0,45 s + jitter | `1.0000 / 234.5 / 1.290` | `0.0000 / None / 3.000` | `0.8765 / 1059.7 / 1.444` |
| `+ CircuitBreaker` (threshold=5, reset=3 s, chưa fallback) | `1.0000 / 230.5 / 1.290` | `0.0000 / None / 0.217` | `0.8765 / 1014.1 / 1.321` |
| `+ fallback_model="fallback-small"` + policy hoàn chỉnh (`results/chaos.json`) | **`1.0000 / 220.9 / 1.290`** | **`1.0000 / 178.9 / 1.261`** | **`0.8889 / 1124.6 / 1.543`** |

Nhận xét từ `results/chaos.json`:
- Ở `errors`, retry + full jitter đưa `success_rate` từ `0.7681` lên `1.0` (đạt ≥ 0,97), `good_rate = 1.0`, `amplification = 1.29` (đạt ≤ 1,6), `fallback_share = 0.0`.
- Ở `outage`, nếu chỉ có retry thì `amplification` vọt lên `3.0` (tự tạo bão retry vào model chết). Thêm `CircuitBreaker` cắt `amplification` xuống `0.217`; bật thêm `fallback-small` đưa `success_rate` từ `0.0` lên `1.0` (đạt ≥ 0,95), `p95 TTFT = 178.9 ms`, `fallback_share = 1.0`, `amplification = 1.261` (đạt ≤ 1,6).

**B2.** Status được retry và lý do:
- **Retry:** `408` (Request Timeout), `429` (Too Many Requests), `500`, `502`, `503`, `504` — đây là các lỗi tạm thời (transient) do quá tải nhất thời, nghẽn mạng hoặc hết quota tức thời, có xác suất thành công cao khi thử lại sau khoảng chờ có jitter.
- **Không retry:** `400` (Bad Request), `401` (Unauthorized), `403` (Forbidden), `404` (Not Found), `422` (Unprocessable Entity) — đây là lỗi cố định từ phía client/payload/xác thực.
- **Tác hại nếu retry `400` hoặc `401`:** (1) Xác suất thành công bằng 0 nhưng lại nhân tải lên gateway và provider (`amplification` tăng vô ích), (2) kéo dài thời gian chờ và giữ `inflight` slot không cần thiết cho request hỏng, (3) với `401`, retry liên tục còn có thể kích hoạt cơ chế khóa tài khoản/IP hoặc làm nhiễu log bảo mật.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- Khi provider trả `429`, header `retry-after` trong `vlab/provider.py` luôn `≥ 1 s`. Đo thực tế cho thấy rõ hai cực đánh đổi:
  - **Chờ đúng `retry-after` (trần 2 s):** cứu được `success_rate` tăng từ `0.8519` (`results/before/chaos.json`) lên `0.9259`, nhưng `p95 TTFT` vọt từ `193.0 ms` lên **`2169.4 ms`** (gấp 2,7 lần SLO 800 ms) khiến `good_rate` thực tế lại giảm từ `0.8519` xuống `0.8025`.
  - **Giới hạn trần `retry-after` (≤ 0,45 s + jitter 0–0,05 s) kết hợp breaker & fallback (`results/chaos.json`):** `p95 TTFT` giảm gần một nửa còn `1124.6 ms` (vẫn vượt 800 ms nếu phải retry 2 lần liên tiếp), `success_rate = 0.8889`, `good_rate = 0.8025`, `amplification = 1.543`, `fallback_share = 0.0556`.
- **Lựa chọn:** Với dịch vụ CSKH tương tác trực tuyến có SLO `TTFT p95 ≤ 800 ms`, mình chọn **tôn trọng `retry-after` nhưng giới hạn trần 0,45 s (+ full jitter)** để một lần retry đơn lẻ không tự phá vỡ SLO TTFT; đồng thời chấp nhận trả `429`/`503` sớm nếu vẫn thiếu quota thay vì treo người dùng hơn 2 giây. Về dài hạn ở production, để giải quyết triệt để `ratelimit` theo key cần thêm rate limiter theo ITPM ngay tại gateway hoặc pool nhiều API key/provider.

---

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- Năng lực thực tế của `main-large` với 6 decode slots và thời gian phục vụ đo được $W \approx 0.395\text{ s}$ (từ `results/baseline.requests.jsonl`) là $\approx 15.2\text{ req/s}$ (tối đa lý tưởng ~16,3 req/s).
- Mình chọn `CONFIG["tenant_rate_per_s"] = 9.5`, `CONFIG["tenant_burst"] = 12`, `CONFIG["max_inflight"] = 10` vì:
  1. **Không tự bóp tenant bình thường:** ở `baseline` và `chaos`, một tenant (`shop`) gửi 8 req/s theo Poisson; mức `rate = 9.5 req/s` và `burst = 12` đủ hấp thụ dao động Poisson nên `baseline` đạt `success_rate = 1.0`, 0 request bị `429` (`results/baseline.json`).
  2. **Cô lập `noisy` ở `fairness`:** khi `noisy` bắn 30 req/s và `shop` gửi 5 req/s, `TokenBucket` cắt `noisy` xuống còn ~9,5 req/s (chặn 199/305 request bằng `429`), giữ tổng lưu lượng vào provider quanh `9.5 + 5 = 14.5 req/s` ≤ năng lực ~15,2 req/s của `main-large`.
  3. **Bảo vệ đầu gối ở `ramp`:** `max_inflight = 10` (6 slot đang chạy + tối đa 4 request chờ, độ trễ chờ ước tính $\le \frac{4}{6}\times 395 \approx 263\text{ ms}$) kết hợp ngưỡng tail latency `recent_p95_ttft_ms > 650 ms` (khi `inflight >= 6` để không làm chết hàng đợi cập nhật `recent_ttft`) đảm bảo request được nhận luôn có TTFT nằm trong SLO 800 ms.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- Nếu cho mọi request vượt công suất xếp hàng chờ 6 decode slots, hàng đợi tăng tuyến tính khiến **mọi** request đến sau (kể cả của `shop`) đều phải chờ nhiều giây, chắc chắn vi phạm SLO TTFT 800 ms (và thậm chí timeout `504`). Từ chối sớm bằng `429` (theo tenant) và `503` (shedding toàn cục) giữ hàng đợi ngắn, giải phóng thread và bảo vệ goodput cho các request được chấp nhận.
- Số đo trước (`results/before/fairness.json`) và sau (`results/fairness.json`):
  - **`shop`:** `good_rate` tăng từ **`0.1111`** lên **`0.9722`** (đạt ≥ 0,90); `ttft_ms.p95` giảm từ **`9983.7 ms`** xuống **`246.7 ms`** (giảm ~40 lần); status đổi từ `35×200, 1×504` sang `35×200, 1×503`.
  - **`noisy`:** `good_rate` thực tế cũng tăng từ **`0.0525`** (`p95 = 9894.4 ms`, `266×200, 11×504, 28×429`) lên **`0.3246`** (`p95 = 338.1 ms`, `99×200, 199×429, 7×503`) — dù bị chặn sớm `429`/`503`, số request đạt SLO của chính `noisy` tăng hơn 6 lần.

**C3.** Token bucket khi có nhiều replica và bản production:
- Khi gateway scale ngang lên **3 replica** mà `TokenBucket` vẫn lưu trong bộ nhớ RAM từng tiến trình, mỗi replica cấp độc lập `rate = 9.5 req/s, burst = 12` → tổng hạn mức thực tế cho một tenant tăng gấp 3 (`28.5 req/s`, burst `36`), làm mất tác dụng cô lập tenant và gây quá tải provider. Tương tự, `inflight` cục bộ cũng không phản ánh đúng tổng tải toàn cụm.
- **Yêu cầu bản production:**
  1. Dùng kho trạng thái tập trung **Redis + Lua script nguyên tử** (ví dụ thuật toán Token Bucket hoặc GCRA chạy trọn trong một lệnh `EVALSHA` để tránh race condition giữa bước đọc–refill–trừ token).
  2. **Giới hạn theo token (ITPM/TPM — input + output tokens/phút)** thay vì chỉ đếm request/giây, vì một prompt dài 10.000 token tiêu tốn prefill và quota provider gấp trăm lần prompt ngắn (có thể trừ ước lượng trước theo `input_tokens + max_tokens` rồi hoàn lại phần dư sau khi stream xong).
  3. Cấu hình hạn mức riêng theo tier của từng tenant (`shop`, `bank`, `batch`) thay vì dùng chung một ngưỡng cứng.

---

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:
- So sánh `results/before/ramp.csv` (`results/before/ramp_meta.json`: `first_step_below_slo_rps = 16`, `max_goodput_rps = 16.33`) và `results/ramp.csv` (`results/ramp_meta.json`: `first_step_below_slo_rps = 12`, `max_goodput_rps = 16.17`):

| `offered_rps` | Starter: `goodput_rps` / `good_rate` / `p95 TTFT` | Policy mới: `goodput_rps` / `good_rate` / `p95 TTFT` |
|---:|---|---|
| 4 | `3.50` / `1.0000` / `155.8 ms` | `3.50` / `1.0000` / `163.0 ms` |
| 8 | `6.33` / `1.0000` / `177.6 ms` | `6.33` / `1.0000` / `170.2 ms` |
| 12 | `11.83` / `1.0000` / `390.1 ms` | `11.50` / `0.9718` / `374.0 ms` |
| 16 | `16.33` / `0.9333` / `810.3 ms` | `15.83` / `0.9048` / `376.0 ms` |
| 20 | `7.17` / `0.3707` / `1581.3 ms` | `15.50` / `0.8017` / `393.0 ms` |
| 24 | `7.00` / `0.2897` / `3178.1 ms` | `15.67` / `0.6483` / `450.0 ms` |
| 28 | **`3.00`** / `0.1017` / `5219.5 ms` | **`16.17`** / `0.5480` / `458.2 ms` |

- **Đầu gối:** Với starter, hệ thống chạm đầu gối quanh **16 req/s** (`p95 = 810.3 ms > 800 ms`), sau đó **sụp đổ goodput** từ `16.33` xuống còn `3.0 req/s` ở bậc 28 req/s (`p95 = 5219.5 ms`). Với policy mới, đầu gối công suất vẫn nằm quanh ~15–16 req/s (ở bậc 12 req/s có 2/71 request bị shed do cụm Poisson ngắn nên `good_rate = 0.9718`), nhưng qua đầu gối goodput **đi ngang ổn định** ở `15.5–16.17 req/s` và `p95 TTFT` luôn giữ `≤ 458.2 ms`. Tại bậc **28 req/s**, goodput đạt `16.17 / 16.17 = 100%` của `max_goodput_rps` (vượt xa ngưỡng ≥ 80%).

**D2.** Kiểm Little's law:
- Định luật Little: $L = \lambda \cdot W \Rightarrow \lambda_{\max} = \dfrac{S}{W}$, với $S = 6$ decode slots của `main-large` (`vlab/provider.py`).
- Theo tham số lý tưởng trong `vlab/provider.py` (`base_ttft = 0.12 s`, `tpot = 0.008 s`, `max_tokens = 32`):
  $$W_{\text{lý thuyết}} = 0.12 + 31 \times 0.008 = 0.368\text{ s} \Rightarrow \lambda_{\max,\text{lý thuyết}} = \frac{6}{0.368} \approx \mathbf{16.30\text{ req/s}}$$
- Theo số đo thực tế từ `results/baseline.requests.jsonl` (`mean_ttft = 133.32 ms`, `mean_tpot = 8.43 ms`, **`mean_total_ms` = $W_{\text{đo}} = 395.0\text{ ms} = 0.395\text{ s}$** gồm cả overhead HTTP/timer):
  $$\lambda_{\max,\text{đo}} = \frac{6}{0.395} \approx \mathbf{15.19\text{ req/s}}$$
- **Đối chiếu:** `max_goodput_rps` đo được ở `results/ramp_meta.json` là **`16.17 req/s`** (và starter `results/before/ramp_meta.json` là `16.33 req/s`), bám rất sát khoảng dự đoán 15,2–16,3 req/s của định luật Little (chênh lệch nhỏ ~5% do thời gian đo mỗi bậc chỉ 6 s và biến thiên phân phối đều `0.7..1.3×` của TTFT).

**D3.** Số replica cho 60 req/s và giả định:
- **Giả định:** (1) phân phối độ dài prompt/output giữ như baseline (`max_tokens = 32`, $W \approx 0.395\text{ s}$); (2) mỗi replica provider tương đương 1 instance `main-large` (6 decode slots, công suất đỉnh ~15,2 req/s); (3) giữ mức sử dụng mục tiêu **75%** (headroom 25% để hấp thụ dao động Poisson và giữ `p95 TTFT ≤ 800 ms` không cần shed liên tục) → công suất an toàn trong SLO mỗi replica provider là $15.2 \times 0.75 \approx 11.4\text{ req/s}$ (phù hợp bậc 12 req/s ở `ramp.csv`); (4) dự phòng **N+1** cho triển khai rolling update / sự cố 1 node.
- **Provider replicas:** $\lceil 60 / 11.4 \rceil = 6$ replica phục vụ tải + 1 replica dự phòng N+1 = **7 replica provider** (cung cấp ~80 req/s trong SLO và >100 req/s công suất đỉnh).
- **Gateway replicas:** Gateway nhẹ hơn nhiều (chủ yếu I/O-bound, giữ kết nối SSE và gọi Redis); với 60 req/s và $W \approx 0.4\text{ s}$, tổng kết nối đồng thời toàn cụm chỉ khoảng $60 \times 0.4 = 24$ kết nối (đỉnh ~40–50). Một replica gateway async/multi-threaded dễ dàng gánh 60 req/s, nhưng để đạt tính sẵn sàng 99% và zero-downtime deploy (N+1 qua `/readyz`) cần tối thiểu **2–3 replica gateway** sau load balancer + 1 cụm Redis chung cho token bucket.

---

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule (cấu hình tại [submission/alerts.json](../submission/alerts.json), kết quả tại `results/alerts.json`):
- Với SLO 99% trong 30 ngày (720 giờ), tỉ lệ ngân sách bị tiêu trong cửa sổ dài $W_{\text{long}}$ (giờ) tại mức burn rate $B$ là:
  $$\text{\% budget tiêu} = B \times \frac{W_{\text{long}}}{720} \times 100\%$$

| Luật (`name`) | `severity` | Cửa sổ dài / ngắn | `burn_rate` | % budget tiêu trong cửa sổ dài | Kết quả replay (`results/alerts.json`) |
|---|---|---|---:|---:|---|
| `page-fast` | `page` | `60 phút` / `5 phút` | `14.4` | $14.4 \times \frac{1}{720} = \mathbf{2\%}$ | Bắt `fast_burn` sau **34 phút** (`budget_consumed = 4.66%`), `noise = 0` |
| `page-slow` | `page` | `360 phút` / `30 phút` | `6.0` | $6.0 \times \frac{6}{720} = \mathbf{5\%}$ | Bắt `slow_burn` sau **273 phút** (`budget_consumed = 2.40%`), `noise = 0` |
| `ticket-chronic` | `ticket` | `4320 phút` (3 ngày) / `360 phút` (6 giờ) | `1.0` | $1.0 \times \frac{72}{720} = \mathbf{10\%}$ | Bắt `chronic` sau **2200 phút** (~36,7 giờ, `budget_consumed = 19.13%`), không page, `noise = 0` |

- **Vai trò hai cửa sổ (tỉ lệ ngắn/dài = 1/12):** Cửa sổ dài chống báo động giả trước các lỗi ngắn (`blip` 3 phút chỉ tiêu 0,29% budget và 6 spike nhiễu 1 phút → `blip_paged = false`, `noise_pages = 0`); cửa sổ ngắn đảm bảo cảnh báo tự tắt nhanh (trong 5–30 phút) khi sự cố đã được khắc phục thay vì tiếp tục kêu suốt phần còn lại của cửa sổ dài.

**E2.** Runbook cảnh báo `page-fast` (Multi-window Burn Rate ≥ 14,4× trong 1 h & 5 m):
1. **Triệu chứng:** Cảnh báo `page-fast` (`severity: page`) bắn khi tỉ lệ lỗi vượt $14.4\%$ liên tục ở cả cửa sổ 1 giờ và 5 phút (tiêu ≥ 2% error budget 30 ngày mỗi giờ; nếu không xử lý sẽ cạn sạch ngân sách tháng trong ~50 giờ).
2. **Kiểm tra nhanh dashboard & log JSON (`results/*.requests.jsonl`, `*.spans.jsonl`, `/healthz`, `/readyz`):**
   - Nhóm theo `status` và `reason` (`provider_503`, `provider_429`, `breaker_open`, `tenant_rate_limit`, `shed`, `provider_504`) để xác định lỗi đến từ provider hay từ gateway.
   - Nhóm theo `tenant` (`shop`, `bank`, `batch`, `noisy`) để xem có noisy neighbour hay ảnh hưởng diện rộng.
   - Kiểm tra `model`, `fallback`, `attempts`, `ttft_ms`, `tpot_ms` và lần dấu yêu cầu mẫu bằng `correlation_id` (khớp `trace_id` trong span OTel GenAI).
   - Gọi `/healthz` và `/readyz` của gateway và provider để xác định tiến trình còn sống hay đang drain.
3. **Các bước giảm thiểu theo thứ tự ưu tiên:**
   - **Bước 1 (Provider lỗi 503/504 hoặc sập `main-large`):** Xác nhận `CircuitBreaker` đã chuyển `open` và traffic đang chuyển sang `fallback-small` (`fallback: true`). Nếu breaker chưa mở hoặc `main-large` chập chờn gây tăng `attempts`, chuyển định tuyến cưỡng bức sang `fallback-small` và giảm `max_attempts` tạm thời để chặn khuếch đại tải.
   - **Bước 2 (Lỗi `429` ITPM từ provider):** Xác định tenant đang đốt token nhiều nhất qua trường `input_tokens` và `tenant`; hạ tạm `tenant_rate_per_s` / `tenant_burst` cho tenant ồn hoặc bật giới hạn ITPM/chuyển key dự phòng.
   - **Bước 3 (Quá tải/TTFT > 800 ms, nhiều `shed` hoặc `504`):** Hạ `max_inflight` để giữ hàng đợi ngắn, ưu tiên giữ `good_rate` cho tenant lõi (`shop`, `bank`), đồng thời scale thêm replica provider/gateway nếu lỗi kéo dài.
   - **Bước 4 (Lỗi sau deploy mới):** Nếu thời điểm bắt đầu trùng lịch phát hành, rollback cấu hình `policy.py` hoặc phiên bản gateway gần nhất ngay lập tức.
4. **Tiêu chí escalate:** Sau **15 phút** giảm thiểu mà cửa sổ ngắn 5 phút vẫn có burn rate > 14,4×, hoặc cả `main-large` lẫn `fallback-small` đều lỗi, hoặc ảnh hưởng vượt 10% error budget tháng → escalate lên **Incident Commander / SRE Lead** và thông báo trạng thái cho đội CSKH/kinh doanh.
5. **Tiêu chí đóng cảnh báo:** Cửa sổ ngắn 5 phút giảm về dưới ngưỡng (`error_rate < 1%`), `p95 TTFT ≤ 800 ms`, `fallback_share` trở về mức dự kiến (hoặc đã ổn định trên fallback được chấp thuận), ghi lại mốc thời gian để mở postmortem.

**E3.** Postmortem không đổ lỗi cho sự cố `fast_burn` (≤ 1 trang):
- **Tóm tắt sự cố:** Vào phút `7800` (ngày thứ 5 lúc 10:00 giờ mô phỏng, khung cao điểm 300 req/phút), dịch vụ AI Gateway CSKH ghi nhận tỉ lệ lỗi tăng vọt lên **25%** kéo dài **60 phút** (`results/alerts.json`). Cảnh báo `page-fast` bắn sau **34 phút**; sự cố chấm dứt tại phút `7860`.
- **Tác động:** Tiêu thụ **4,66% error budget 30 ngày** (`budget_consumed = 0.0466` trong `results/alerts.json`), tương đương ~4.500 request lỗi trên ~18.000 request trong giờ cao điểm (dù không mất hoàn toàn dịch vụ, trải nghiệm CSKH bị gián đoạn đáng kể). Không mất dữ liệu khách hàng.
- **Timeline (theo phút mô phỏng):**
  - `T+0m` (`min 7800`): Tỉ lệ lỗi provider tăng đột ngột từ nền 0,1% lên 25% (burn rate ~25×).
  - `T+34m` (`min 7834`): Burn rate cửa sổ 60 phút và 5 phút cùng vượt 14,4×; cảnh báo `page-fast` đánh thức on-call.
  - `T+38m`: On-call kiểm tra log JSON (`reason`, `status`, `model`), xác nhận lỗi đến từ cụm upstream `main-large` trả 503 cục bộ, không phải do tenant spam.
  - `T+45m`: Kích hoạt giảm thiểu (xác nhận định tuyến fallback sang `fallback-small` cho phần lưu lượng lỗi và giảm áp lực retry).
  - `T+60m` (`min 7860`): Upstream ổn định trở lại, tỉ lệ lỗi về nền 0,1%; cửa sổ ngắn 5 phút hạ nhiệt và đóng cảnh báo.
- **Nguyên nhân gốc giả định:** Một cụm node/decode worker của provider `main-large` gặp suy giảm cục bộ (trả 503 ở mức ~25% — thấp hơn ngưỡng mở circuit breaker theo lỗi liên tiếp nhưng đủ cao để đốt nhanh error budget khi lưu lượng ban ngày tăng gấp 3,75 lần ban đêm).
- **Điều làm tốt:** (1) Cảnh báo `page-fast` phát hiện đúng sự cố đốt nhanh mà không gây nhiễu ở các ngày khác (`noise_pages = 0`); (2) Log JSON có `correlation_id`, `status`, `reason`, `model` giúp khoanh vùng nhanh nguyên nhân trong vài phút; (3) Có sẵn `fallback-small` làm đường thoát an toàn.
- **Điều cần cải thiện:** (1) Thời gian phát hiện 34 phút là khá dài với mức lỗi 25% — có thể bổ sung luật cửa sổ ngắn hơn (ví dụ 30m/2m hoặc 2h/10m nếu phù hợp ngân sách) hoặc cảnh báo phụ theo tỉ lệ lỗi provider; (2) Circuit breaker theo "N lỗi liên tiếp" kém nhạy với lỗi ngẫu nhiên 25% — cần chuyển sang breaker theo **tỉ lệ lỗi trên cửa sổ trượt** (ví dụ lỗi > 15% trong 50 request gần nhất).
- **Action items:**
  1. *(Owner: Platform/Gateway SRE, hạn: tuần tới)* Nâng cấp `CircuitBreaker` sang cơ chế sliding-window failure rate thay vì chỉ đếm lỗi liên tiếp.
  2. *(Owner: Observability SRE, hạn: 2 tuần)* Tạo dashboard tập trung hiển thị burn rate 5m/1h/6h kèm breakdown theo `reason` và `fallback_share`.
  3. *(Owner: On-call SRE Lead, hạn: 2 tuần)* Diễn tập GameDay mô phỏng lỗi 25% một phần để kiểm tra thời gian chuyển đổi fallback tự động < 5 phút.

---

## Ghi chú dùng AI

- **Công cụ sử dụng:** Antigravity AI Assistant.
- **Phạm vi hỗ trợ:** Đọc hiểu cấu trúc mã nguồn harness (`vlab/`, `lab.py`, `labkit/`), giải thích các khái niệm SRE (SLI/SLO, full jitter, circuit breaker, token bucket, Little's law, multi-window burn rate).
- **Cách kiểm chứng:** Toàn bộ số liệu đều sinh trực tiếp từ `lab.py` (không sửa tay `results/`), đã tự tính lại p95 TTFT từ `results/baseline.requests.jsonl` và kiểm tra khớp `results/baseline.json`, đối chiếu đầy đủ các ngưỡng Rubric R1–R5 và kiểm tra hình thức bằng `python -m labkit`; học viên sẽ đọc soát lại toàn bộ mã nguồn, số liệu và lập luận trước khi commit và nộp bài.
