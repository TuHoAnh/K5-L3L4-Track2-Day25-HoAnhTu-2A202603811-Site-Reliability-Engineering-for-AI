# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Hồ Anh Tú · MSSV: 2A202603811 · Máy đo (CPU, số lõi, OS, Python): Intel Core i7-1195G7, 4 lõi vật lý / 8 lõi logic, Windows 11 (10.0.26300), Python 3.13.2

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI latency: `ttft_ms` p95 ≤ 800 ms; SLI availability: `success_rate` ≥ 99% trong 30 ngày. `tpot_ms` là SLI tốc độ sinh token: baseline p50 = 8.72 ms, p95 = 10.21 ms (`results/baseline.json`). Tách TTFT và TPOT vì TTFT đo thời gian đến token đầu, gồm queueing, retry và backoff nên phản ánh độ phản hồi cảm nhận; TPOT đo tốc độ stream mỗi token đầu ra, độc lập với độ dài phản hồi.

**A2.** Tính từ `results/baseline.requests.jsonl`: 137 request (136 status `200`, 1 status `429`); `success_rate = 0.9927`, `good_rate = 0.9927`, `meets_slo = true`, TTFT p95 tính lại = 218.5 ms, khớp `results/baseline.json` (218.5 ms).

**A3.** Error budget 30 ngày: `1% × (30 × 24 × 60) = 432` phút trên tổng 43,200 phút. Ở 300 req/phút có `300 × 43,200 = 12,960,000` request; ngân sách lỗi `1% × 12,960,000 = 129,600` request thất bại.

## Phần B: Resilience dưới chaos

**B1.** Các giá trị theo thứ tự success_rate / p95 TTFT / amplification:

| Phiên bản                                                                              | errors                  | outage                 | ratelimit                 |
| -------------------------------------------------------------------------------------- | ----------------------- | ---------------------- | ------------------------- |
| starter (`results/before/chaos.json`)                                                  | 0.7681 / 169.8 ms / 1.0 | 0.0 / None / 1.0       | 0.8519 / 201.5 ms / 1.0   |
| + `max_attempts=3`, `is_retryable`, `backoff_delay` (`results/step1_retry/chaos.json`) | 1.0 / 245.6 ms / 1.29   | 0.0 / None / 3.0       | 0.8642 / 924.8 ms / 1.444 |
| + CircuitBreaker + `fallback_model="fallback-small"` (`results/chaos.json`)            | 1.0 / 235.4 ms / 1.29   | 1.0 / 180.7 ms / 1.304 | 0.8642 / 899.0 ms / 1.395 |

Retry giúp `errors` đạt success_rate 1.0, nhưng retry mù quáng khi `outage` tạo amplification 3.0x. Thêm CircuitBreaker và fallback khôi phục `outage` lên success_rate 1.0 với amplification 1.304x.

**B2.** Retry `429`, `500`, `502`, `503`, `504` vì chúng là lỗi tạm thời do rate limit, thiếu capacity, upstream hoặc timeout; thử lại hay chuyển fallback có thể thành công. Không retry các 4xx như `400`, `401`, `403`, `404`: lỗi payload/client/xác thực mang tính xác định, retry không sửa được mà chỉ tăng latency và tải.

**B3.** Trong `ratelimit`, starter có success_rate/good_rate = 0.8519/0.8519 và p95 TTFT = 201.5 ms. Retry với cap `0.40 s` nâng success_rate lên 0.8642 nhưng good_rate còn 0.8025 và p95 TTFT tăng lên 924.8 ms; toàn bộ Part B hiện có success_rate = 0.8642, good_rate = 0.8148, p95 TTFT = 899.0 ms và amplification = 1.395. `retry-after` của provider thường ≥ 1.0 s, nên chờ nguyên giá trị đã vượt SLO TTFT 800 ms trước khi retry, kéo dài request in-flight và có thể làm tăng xếp hàng. Chính sách chọn: retry `429` với full jitter và tôn trọng `retry-after` nhưng cap delay tại `0.40 s`, để một lần sleep không tự nó vượt ngưỡng TTFT. Khi ITPM theo key cạn liên tục, retry không tạo thêm token budget; cần kết hợp rate limit/load shedding phía gateway.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** `main-large` có 6 decode slot và thời gian phục vụ xấp xỉ `W = 0.40 s`; theo Little, capacity xấp xỉ `6 / 0.40 = 15 req/s`. Giới hạn mỗi tenant `tenant_rate_per_s = 10.0` cho `shop` headroom khi tải bình thường 5–8 req/s, đồng thời hạn chế `noisy` từ 30 xuống 10 req/s; tổng tải được phép `5 + 10 = 15 req/s`, trong capacity xấp xỉ. `tenant_burst = 10` tương đương 1 giây token, hấp thụ spike Poisson tự nhiên ở 5–8 req/s mà không cho phép tenant ồn đẩy một burst lớn vào hàng đợi provider.

**C2.** Khi offered load 35 req/s vượt capacity xấp xỉ 15 req/s, xếp hàng kéo dài làm TTFT vượt SLO 800 ms và tiêu tốn decode slot cho request đã trễ. `should_shed` trả 503 khi `inflight >= 12`, hạ ngưỡng xuống `6` khi `recent_p95_ttft_ms > 650 ms`, nhưng vẫn cho request dưới ngưỡng qua để cập nhật `recent_ttft`.

- Trước (`results/before/fairness.json`): `shop.good_rate = 0.1111`, p95 TTFT `10140.6 ms`; `noisy.good_rate = 0.0525`, p95 TTFT `14231.3 ms`; `all.good_rate = 0.0587`.
- Sau (`results/fairness.json`): `shop.good_rate = 0.9722`, p95 TTFT `340.5 ms` (35 status `200`, 1 status `503`); `noisy.good_rate = 0.3443`, p95 TTFT `434.9 ms` (105 status `200`, 196 status `429`, 4 status `503`); `all.good_rate = 0.4106`.

**C3.** Nhiều replica cần dùng Redis làm state chung và Lua script nguyên tử cho thao tác kiểm/trừ token trong cùng một operation; như vậy tránh race condition và việc nhân giới hạn theo số replica. Bản production nên giới hạn theo token input và output/max tokens thay vì theo request, vì chi phí tính toán và giới hạn ITPM/OTPM phụ thuộc vào lượng token.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Trước (`results/before/ramp_meta.json`), `first_step_below_slo_rps = 16` và `max_goodput_rps = 15.67 req/s`. Đến 12 req/s, `good_rate = 1.0` (p95 TTFT = 456.2 ms); tại 16 req/s, p95 = 857.3 ms > 800 ms và `good_rate = 0.8952`. Sau đầu gối, goodput sụt còn 6.33 req/s ở 20 req/s (p95 = 1672.9 ms), 7.0 ở 24 req/s (p95 = 3361.3 ms), và 3.0 req/s ở 28 req/s (19.1% của max; p95 = 5425.5 ms, `good_rate = 0.1017`). Sau khi cải thiện (`results/ramp_meta.json`), `first_step_below_slo_rps = 16`, `max_goodput_rps = 16.5 req/s`; tại 12 req/s p95 = 398.9 ms; goodput giữ 16.17 req/s tại 16/20/24 req/s (p95 = 499.5/530.0/517.5 ms), và 16.5 req/s tại 28 req/s (100% max goodput; p95 = 529.7 ms ≤ 800 ms, `good_rate = 0.5593`).

**D2.** `main-large` có `L = 6` decode slot. Ước lượng `W ≈ 0.376 s` từ TTFT cơ sở 0.12 s cộng khoảng 32 token × 0.008 s/token; baseline có p50 TTFT = 131.0 ms và p50 TPOT = 8.72 ms. Little cho `λ_max = L / W ≈ 6 / 0.376 ≈ 16.0 req/s` (hay 15.0 req/s nếu W = 0.40 s), phù hợp với knee quanh 16 req/s và max goodput 15.67 req/s trước / 16.5 req/s sau. Từ goodput 16.17 req/s suy ra `W ≈ 6 / 16.17 ≈ 0.371 s`. Ở 28 req/s sau cải thiện, TTFT p50 gateway = 451.2 ms; cộng khoảng 279 ms decode cho `W_gw ≈ 0.73 s`, nên `L_gw ≈ 16.5 × 0.73 ≈ 12.0`, xấp xỉ `max_inflight = 12`.

**D3.** Giả định cùng request profile (khoảng 72 input token, 32 output token, `W ≈ 0.38 s`), phân phối tải cân bằng, và provider mỗi replica 6 slot. Giữ mỗi replica dưới 12 req/s (good_rate = 1.0, p95 TTFT ≤ 398.9 ms; tại 16 req/s SLO đã không đạt), cần `ceil(60 / 12) = 5` provider replica. Theo dư phòng N+1, `ceil(60 / 15) + 1 = 5` replica nếu mỗi replica có thể gánh 15 req/s. Quota ITPM tổng cần `60 req/s × 72 token × 60 s = 259,200 ITPM`, tương đương 5 quota/key mức 60k ITPM hoặc quota provider cao hơn. Gateway hiện tại xử lý khoảng 28–35 req/s trên một process; giả sử capacity khoảng 30 req/s/process, `ceil(60 / 30) = 2` process cho tải thường, cộng N+1 là 3 gateway replica sau load balancer, với rate limit dùng chung qua Redis/Lua như Phần C.

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Error budget 30 ngày là 1% = 43,200 phút = 720 giờ; phần trăm budget trong cửa sổ dài = `burn_rate × long_window_h / 720`.

| Rule                  | Cửa sổ dài / ngắn, ngưỡng, severity          | Ngưỡng budget                 | Kết quả replay                                                                                                                                  |
| --------------------- | -------------------------------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `fast-burn-page`      | 60m / 5m, 14.4×, page                        | `14.4 × (1 / 720) = 2%`/giờ   | Bắt `fast_burn` sau 34 phút; `budget_consumed = 0.0466` (4.66%). Không page `blip` hoặc các spike ngắn; `noise_pages = 0`.                      |
| `slow-burn-page`      | 360m (6h) / 30m, 6×, page                    | `6 × (6 / 720) = 5%`/6 giờ    | Bắt `slow_burn` sau 273 phút; `budget_consumed = 0.024` (2.4%).                                                                                 |
| `chronic-burn-ticket` | 4320m (72h = 3 ngày) / 360m (6h), 1×, ticket | `1 × (72 / 720) = 10%`/3 ngày | Bắt `chronic` sau 2200 phút; `budget_consumed = 0.1913` (19.13%), không page. `chronic_paged = false`, `blip_paged = false`, `noise_pages = 0`. |

**E2. Runbook: `fast-burn-page`**

- **Kích hoạt:** burn rate phải vượt 14.4× ở cả cửa sổ 60 phút và 5 phút; tương ứng mức tiêu hao 2% error budget trong mỗi giờ. Mục tiêu triage ban đầu: 5 phút.
- **Triage:** Xác nhận alert và SLO; xem gateway request logs (`results/*.requests.jsonl`) và OTel spans (`results/*.spans.jsonl`), nhóm theo `status`, `model`, `reason`, `tenant`. Phân biệt `503`/`504` lỗi upstream/timeout; `reason=breaker_open`; `429` có `reason=provider_429` do provider ITPM; `reason=tenant_rate_limit` do bucket tenant; `reason=shed` do admission control (`max_inflight = 12` hoặc recent p95 TTFT > 650 ms, ngưỡng shed hạ còn 6). Đối chiếu model fallback và span `http.response.status_code`.
- **Giảm thiểu theo nguyên nhân:** với `503`/`504`, kiểm tra breaker và xác nhận failover sang `fallback-small`; với `provider_429`, giảm tải theo key/tenant hoặc yêu cầu provider nâng quota ITPM; với `tenant_rate_limit`, throttle key tenant gây tải; với `shed`, giữ hoặc giảm `max_inflight` để bảo vệ TTFT p95 ≤ 800 ms. Nếu sự cố bắt đầu sau một release, rollback theo quy trình.
- **Escalate/đóng:** escalate cho Provider Liaison và Tech Lead nếu chưa kiểm soát sau 15 phút. Chỉ đóng incident khi burn rate cửa sổ 5 phút < 1× và TTFT p95 ≤ 800 ms liên tục 15 phút; ghi lại nguyên nhân, thao tác và mốc thời gian.

**E3. Postmortem (`fast_burn`, mô phỏng)**

- **Tóm tắt/tác động:** fault upstream được tiêm trong mô phỏng từ ngày 6, 10:00–11:00 (`[7800, 7860)`, 60 phút), error ratio 0.25 (25× burn). Sự cố tiêu hao `budget_consumed = 0.0466`, tức 4.66% budget 30 ngày; tải nền là khoảng 300 req/phút. `fast-burn-page` phát page sau 34 phút.
- **Timeline:** 10:00 fault bắt đầu (7800); 10:34 alert page (7834); 10:35–10:55 triage và giảm thiểu; 11:00 hết fault (7860).
- **Nguyên nhân hệ thống:** mô phỏng tiêm lỗi upstream 25%; cửa sổ 60m và ngưỡng 14.4× tạo độ trễ phát hiện 34 phút khi burn là 25×. Đây là hạn chế phát hiện/cách ly của hệ thống, không quy trách nhiệm cho cá nhân.
- **Điều làm tốt / cần cải thiện:** không có false page (`noise_pages = 0`); cần rút ngắn thời gian phát hiện và xác minh failover trong lúc upstream lỗi.
- **Action items:** SRE on-call tổ chức chaos drill `lab.py chaos` trong 7 ngày; nhóm Gateway kiểm tra breaker tự động và failover `fallback-small` dưới fault injection 25% trong 14 ngày; Provider Liaison xác minh kênh escalation/quota và cập nhật runbook trong 14 ngày.

## Ghi chú dùng AI

Đã dùng AI architecture/SRE advisor và Codex trong VS Code để trao đổi về Little's law, thiết kế backoff/breaker/token bucket, tính burn rate và biên tập câu chữ. Các con số và nhận định trong báo cáo được kiểm chứng bằng cách chạy các kịch bản `lab.py` tại chỗ và đối chiếu `results/*.json`, `results/*.csv`, `results/*.requests.jsonl`.
