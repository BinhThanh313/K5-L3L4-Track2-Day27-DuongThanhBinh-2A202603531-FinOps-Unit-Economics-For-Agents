# Bài làm Ngày 27 · FinOps

Họ tên: Dương Thanh Bình
Mã sinh viên: 2A202603531

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

Kết quả: `pytest -q` → **55 passed**. File kết quả đi kèm:
`cost_ledger.txt` (bài 1), `showback.md` (bài 2), `pareto.csv` + `pareto.png` (bài 3), `gate_results.txt` (bài 7).

## Bài 1 · Unit economics

Output: RAG request Sonnet = **$0.0214**. A · Sonnet: $0.0100/call, **$0.1652/resolved ticket**. B · Haiku: $0.0005/call, **$0.6486/resolved ticket**.

1. B rẻ hơn A **20 lần per call** ($0.0005 so với $0.0100), nhưng **đắt hơn khoảng 3.9 lần per resolved ticket** ($0.6486 so với $0.1652). Phần lớn cost của B là **human escalation**: 30 ticket × $1.50 = $45.0 trên tổng $45.4 (≈ 99%). Model calls chỉ tốn $0.20 (100 × 4 × $0.0005), tool cost $0.20.
2. Gọi H là chi phí escalation mỗi ticket. A = (3.0 + 0.2 + 8H) / 92, B = (0.2 + 0.2 + 30H) / 70. Cho bằng nhau: 70(3.2 + 8H) = 92(0.4 + 30H) ⇒ 187.2 = 2200H ⇒ **H ≈ $0.085/ticket** (khi đó cả hai ≈ $0.0422/resolved ticket). Escalation đắt hơn $0.085 thì A (Sonnet) rẻ hơn, và mọi chi phí nhân sự thực tế đều cao hơn nhiều mức này.
3. "Requests served" và "per token" chỉ đo **đầu vào**, không đo **kết quả**. Model rẻ có thể cần nhiều call hơn (retry, nhiều vòng loop: B dùng 4 call/ticket so với 3) và giải quyết được ít ticket hơn (70% so với 92%). Phần thất bại đẩy sang người, mà chi phí này không nằm trên hoá đơn LLM. Dashboard per-token sẽ báo B "rẻ hơn 20 lần" trong khi tổng chi phí cho mỗi vấn đề được giải quyết lại tăng gần 4 lần. Metric nên dùng là cost per resolved ticket, gồm cả tool và human cost.

## Bài 2 · Visibility & attribution

Showback prod theo tenant: acme $0.1320 (40.8%), lawfirm $0.1160 (35.8%), startup_x $0.0487 (15.1%), `(untagged)` $0.0270 (8.3%); tổng $0.3237. Thiếu tag bắt buộc: req-007 (`user_id`), req-008 (`feature`). `untagged_share` = **5.8%**.

1. Report trả lời: **acme** tốn nhất ($0.1320, 40.8%), lawfirm đứng thứ hai ($0.1160). Nhưng nhóm `(untagged)` theo tenant là **$0.0270** (req-012 không có tag tenant lẫn team_id), lớn hơn khoảng cách giữa acme và lawfirm ($0.016). Nếu khoản này thuộc về lawfirm thì lawfirm ($0.143) sẽ vượt acme. Vì vậy cần báo kèm: "acme dẫn đầu, nhưng 8.3% spend chưa xác định được tenant nên thứ hạng chưa chắc chắn". Ngoài ra req-010 của lawfirm chỉ gán được nhờ fallback `team_id`, tức là tag tenant cũng chưa đầy đủ.
2. Luật ở gateway: (a) **tự điền** tag suy ra được từ dữ liệu tin cậy: `tenant` lấy từ `team_id` của API key, `model` lấy từ request, `user_id` lấy từ JWT/session; (b) với tag không suy ra được (`feature`), **bắt buộc theo từng API key**: mỗi key gắn sẵn `feature` mặc định khi cấp key, nên request thiếu tag sẽ được điền theo key thay vì bị chặn; (c) chỉ **reject (HTTP 400)** request ở `env:prod` khi vẫn thiếu tag sau khi đã tự điền, và trước đó chạy ở chế độ **warn-only** 1–2 tuần để đo tỉ lệ vi phạm và sửa client. Như vậy request hợp lệ không bị chặn nhầm, còn traffic không gán được tag sẽ bị phát hiện từ sớm.
3. Bắt đầu bằng **showback**: dữ liệu mới có 12 dòng, tag còn thiếu (5.8–8.3% spend chưa gán được), và chưa có quy ước chia shared cost (cache, eval, dev). Showback giúp các tenant làm quen với số liệu và sửa tag trước khi tiền thật bị chuyển. **Rủi ro**: showback không có hệ quả tài chính, nên team có thể không thay đổi hành vi ("chỉ là con số tham khảo"), cost tiếp tục tăng. Cách giảm rủi ro: đặt mốc chuyển sang chargeback khi `untagged_share` < 2% trong 1 tháng, kèm budget alert theo tenant.

## Bài 3 · Routing & cascade theo Pareto

Baseline 100% Sonnet: resolution 98.3%, **$0.00819/resolved**. Biểu đồ: `pareto.png`.

1. Với gate 90%, ngưỡng được chọn là **0.6**: resolution 90.5%, escalate 17.4%, **$0.00199/resolved**. Mức này tiết kiệm **≈ 75.6%** cost per resolved ticket so với gọi thẳng Sonnet (1 − 0.0019943/0.0081862, số chưa làm tròn trong `pareto.csv`; tính từ số đã làm tròn thì ≈ 75.7%, khớp mức −76% ở bài 7). Đổi lại, resolution giảm từ 98.3% xuống 90.5%.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu chuyển lên **1.0** ($0.03454/resolved). Cost per resolved ở 0.6 tăng vọt lên $0.15945 vì 9.5% ticket thất bại, mỗi ticket tốn $1.5, và khoản này lấn át hoàn toàn chênh lệch giá model (vài phần nghìn đô). Khi lỗi đắt, tối ưu chuyển sang **tối đa hoá resolution rate**. Thực tế cả ngưỡng 1.0 cũng thua Sonnet-only ($0.03413) vì vẫn trả thêm call Haiku vô ích, nên với human cost này **không nên dùng cascade**: gọi thẳng Sonnet là rẻ nhất.
3. Ở ngưỡng **1.0**, cascade đắt hơn gọi thẳng Sonnet ($0.00860 so với $0.00819): 100% ticket bị escalate, nên mỗi ticket trả **cả hai lần call** (Haiku + Sonnet), trong khi resolution vẫn bằng Sonnet-only (98.3%) vì câu trả lời cuối là của Sonnet. Call Haiku thành chi phí thuần (≈ 5% cost Sonnet). Nói chung, cascade chỉ có lời khi phần ticket Haiku tự giải quyết đủ lớn để bù cho chi phí "thử Haiku" trên các ticket phải escalate.
4. Trước khi lên production cần kiểm: (a) **calibration** của confidence Haiku trên traffic thật (dữ liệu giả lập giả định confidence tương quan tốt với độ đúng); (b) eval set **đại diện** cho phân phối thật (tỉ lệ dễ/khó, ngôn ngữ, từng tenant/feature), và đo resolution **theo từng nhóm**, không chỉ trung bình; (c) khoảng tin cậy: 90.5% chỉ cao hơn gate 0.5 điểm, nên với 1,000 mẫu sai số có thể vượt mức này, cần biên an toàn (ví dụ chọn 0.7); (d) **latency/TTFT** p95 khi escalate (hai call nối tiếp) so với SLO; (e) chạy **shadow/canary** rồi qua cut gate (bài 7); (f) theo dõi drift để quét lại ngưỡng định kỳ.

## Bài 4 · Prompt caching

Không cache: $0.02140/req → **$64,200/tháng**. Cache hit 80%: $0.01004/req → **$30,120/tháng** (giảm ≈ 53%). Thứ tự prefix: ổn định trước 9 hit / 1 miss; order ID lên đầu 2 hit / 8 miss.

1. Hit rate hoà vốn với Sonnet: **TTL 5 phút ≈ 20.8%** (0.25/1.20); **TTL 1 giờ ≈ 51.3%** (1/1.95); Haiku TTL 5 phút ≈ 21.7%. TTL 1 giờ đáng trả thêm khi khoảng cách giữa các request dùng chung prefix **thường > 5 phút nhưng < 1 giờ** (traffic thưa, ban đêm, tenant nhỏ, agent loop có tool call chạy lâu). Khi đó TTL 5m sẽ hết hạn và phải ghi lại liên tục, còn TTL 1h giữ được hit rate thực tế trên 51%. Nếu traffic dày (nhiều request mỗi phút), TTL 5m đã đủ và rẻ hơn.
2. Cache là **khớp prefix chính xác** tính từ token đầu tiên. Đặt order ID (thay đổi theo từng request) lên đầu khiến mọi prefix sau đó khác nhau, nên chỉ request trùng đúng order ID mới hit (2/10 trong mô phỏng: A1 và B2 lặp lại). Mỗi miss vẫn **ghi** 8,000+ token prefix vào cache với hệ số 1.25×, nên trả write premium mà gần như không bao giờ đọc lại. Ở hit rate 20% (< 20.8% hoà vốn), chi phí còn **cao hơn không cache** (đúng như ứng viên `cut_prefix_order_id_first`: +11% cost ở bài 7).
3. Sau khi cache (hit 80%), output 500 token × $10/MTok = $0.0050 trên $0.01004, tức **≈ 50%** cost request. Prefix còn ≈ 46%, suffix ≈ 4%. Đòn bẩy tiếp theo là **giảm output**: đặt `max_tokens`, yêu cầu định dạng ngắn gọn hoặc structured output, cắt phần lặp; với reasoning thì giới hạn thinking budget. Sau đó có thể **route** câu dễ sang Haiku (bài 3) và dùng **Batch API** (−50%) cho tác vụ không cần realtime.
4. (tuỳ chọn) Chưa thực hiện vì không có môi trường llama.cpp. Kỳ vọng: layout prefix ổn định trước có hit rate cao và TTFT thấp hơn rõ (KV cache của 8,000 token prefix được tái sử dụng, chỉ cần prefill ≈ 200 token suffix); layout order ID lên đầu phải prefill lại toàn bộ prompt nên TTFT gần như không giảm.

## Bài 5 · Semantic-cache trap

Embedding offline (character trigram), 16 cặp (8 near-miss, 8 paraphrase):

| Ngưỡng | Hits | False hits | False-hit rate | Với entity guard |
|---:|---:|---:|---:|---|
| 0.80 | 11 | 8 | 73% | 3 hits, 0 false |
| 0.85 | 8 | 7 | 88% | 1 hit, 0 false |
| 0.90 | 7 | 6 | 86% | 1 hit, 0 false |
| 0.95 | 0 | 0 | 0% | 0 hit |

1. Ở ngưỡng 0.85, false-hit rate là **88%** (7/8 hit trả sai đáp án). Hậu quả: khách hỏi đơn #48291 lại nhận trạng thái hoặc địa chỉ của đơn #48213, nhận xác nhận hoàn tiền hay huỷ đơn cho đơn **khác**, được báo mã SALE20 dùng được theo kết quả của SALE50, hoặc **lộ thông tin đơn hàng của số điện thoại người khác** (rò rỉ dữ liệu cá nhân). Đây là lỗi sai nội dung và lỗi bảo mật, còn tệ hơn trả lời chậm.
2. Ở 0.95 false hit về 0 nhưng **hit rate cũng về 0**: cache vô dụng, mất toàn bộ khoản tiết kiệm. Near-miss lại có similarity **cao hơn** nhiều paraphrase (SALE50/SALE20 = 0.930, còn paraphrase "đổi trả hàng lỗi" chỉ 0.509), nên không có ngưỡng nào tách được hai nhóm. Similarity đo độ giống bề mặt, không đo việc đáp án có giống nhau hay không. Chỉnh ngưỡng không sửa được lỗi này, cần một kiểm tra khác (entity guard, scope cache theo user, hoặc không cache câu hỏi phụ thuộc dữ liệu cá nhân).
3. Entity guard chỉ so **token có chữ số**, nên bỏ sót: phủ định / đối nghĩa ("có trả góp" vs "**không** trả góp", "đã giao" vs "chưa giao", "hủy" vs "đặt lại"); ngày giờ viết bằng chữ ("thứ hai" vs "chủ nhật", "hôm nay" vs "ngày mai"); tên riêng, sản phẩm, địa điểm không có số ("iPhone đen" vs "iPhone trắng", "Hà Nội" vs "TP.HCM"); số viết bằng chữ ("hai món" vs "ba món"); ngữ cảnh người dùng (cùng câu "đơn của tôi đâu?" nhưng từ hai user khác nhau). Cần thêm: cache key theo `user_id`/tenant, phát hiện phủ định, NER cho ngày/địa điểm/sản phẩm, và không cache intent phụ thuộc trạng thái.
4. (tuỳ chọn) Chưa đo vì không có `GEMINI_API_KEY`. Phân tích: embedding thật đẩy paraphrase lên cao (tốt cho true hit), nhưng cũng coi "#48213" và "#48291" gần như giống hệt nhau, vì mô hình ngữ nghĩa bỏ qua khác biệt chữ số. Near-miss vì vậy vẫn ở mức ≥ 0.95. Bẫy **nặng thêm**: team thấy hit rate cao trên paraphrase nên yên tâm hạ ngưỡng, trong khi false hit trên near-miss không giảm. Entity guard càng trở nên bắt buộc.

## Bài 6 · Log sampling

Tổng 50,000 log → giữ **8,538** (giảm **5.9×**); ERROR giữ được **98/98**. Ở 1M log/ngày, 4 KB/log: **$2.10/ngày → $0.36/ngày**.

1. Giảm **5.9×**. Mức này thấp hơn "10–100×" vì: (a) **11.3%** trace (567/5,000) thuộc nhóm **phải giữ 100%** (≈ 5% có WARN, 2% ERROR, 3% chậm > 10s, 1% cost > $1), và mỗi trace đó giữ đủ 10 log: 5,670/8,538 log được giữ (≈ 66%) đến từ nhóm này; (b) với trace bình thường, 6/10 log là INFO được giữ 10% (chỉ DEBUG mới xuống 1%), nên mức giảm trên nhóm này chỉ ≈ 15×. Tỉ lệ lỗi/chậm của dữ liệu giả lập khá cao; ở hệ thống ít lỗi hơn hoặc nhiều DEBUG hơn, mức giảm sẽ tiến về 10–100×.
2. Một `bucket(trace_id)` chung giúp quyết định giữ/bỏ **nhất quán trong cả trace**: trace được chọn giữ trọn mọi log INFO (và DEBUG khi bucket < 1%), nên đọc được **toàn bộ chuỗi bước của agent loop**. Tung đồng xu riêng từng log sẽ để lại các trace "lỗ chỗ" (bước 1, 4, 9), không tái dựng được luồng thực thi hay liên kết tool call với kết quả. Bucket cũng **xác định và tái lập được** (deterministic): nhiều service hay nhiều lần chạy cùng đưa ra một quyết định cho cùng trace_id, và vì 1% ⊂ 10% nên trace có DEBUG luôn có đủ INFO.
3. Head sampling quyết định **lúc trace bắt đầu**, khi chưa biết trace sẽ chậm hay tốn bao nhiêu. Nó sẽ bỏ ≈ 90% trace **chậm > 10s** và trace **cost > $1** (outlier do agent loop lặp vô hạn, retry, context phình to), mà đây chính là những trace cần nhất cho debug latency và FinOps. Lỗi xảy ra muộn trong loop (WARN/ERROR ở bước sau) cũng bị bỏ nếu trace không được chọn từ đầu. Tail sampling buffer trace đến khi kết thúc rồi mới quyết định.
4. Một số cách không làm vỡ ngân sách: (a) tăng nhẹ tỉ lệ **trace bình thường được giữ trọn**, ví dụ thêm một tầng "1% trace giữ 100% kể cả DEBUG" (đã có sẵn nhờ bucket < 0.01) hoặc nâng lên 2–5% **có giới hạn số trace/phút** (rate-limited sampling); (b) **stratified sampling** theo feature/tenant/model để mỗi nhóm có đủ mẫu thay vì lấy ngẫu nhiên toàn cục; (c) chuyển phần bị bỏ sang **metrics/aggregates** (đếm bước, token, latency histogram) với chi phí rất thấp, chỉ index log mẫu; (d) giữ log không index trong **archive** rẻ (S3) để rehydrate khi cần; (e) bật **debug động** theo trace_id/tenant trong thời gian ngắn khi điều tra. Mỗi thay đổi tính trước bằng `log_cost` để nằm trong budget.

## Bài 7 · Cut-validation gate

| Ứng viên | Eval | p95 latency | p95 TTFT | Cost | Kết quả |
|---|---:|---:|---:|---:|---|
| Cascade th=0.6 | 0.905 | 3,900 ms | 700 ms | −76% | **PASS** (exit 0) |
| 100% Haiku | 0.818 | 1,900 ms | 300 ms | −94% | FAIL: `eval_below_min`, `eval_regression` |
| Prefix order ID first | 0.920 | 3,350 ms | 560 ms | +11% | FAIL: `no_savings` |
| Scale-to-zero | 0.920 | 9,400 ms | 8,900 ms | −17% | FAIL: `latency_p95`, `ttft_p95` |

SLO: eval ≥ 0.90, drop ≤ 0.02, p95 latency ≤ 4,000 ms, p95 TTFT ≤ 800 ms.

1. Rẻ nhất là **100% Haiku** ($0.00049/resolved, −94%). Nó bị loại vì **chất lượng**: eval 0.818 < 0.90 tối thiểu, và giảm 0.102 so với baseline (cho phép tối đa 0.02). Khớp với bài 1 và bài 3: model rẻ per call nhưng giải quyết ít ticket hơn, phần thất bại chuyển thành chi phí escalation và trải nghiệm khách hàng kém. Ứng viên tốt nhất qua gate là cascade 0.6 (−76%).
2. Cold start ban đêm đẩy p95 TTFT lên 8,900 ms. Cách giữ phần lớn tiết kiệm: **scale-to-min = 1** (giữ một replica ấm, nhỏ hoặc quantized) thay vì về 0, để trả rất ít tiền GPU idle mà vẫn loại được cold start. Cách khác là **fallback sang API** (Haiku/Sonnet) cho request đến khi đang cold start, trong lúc node khởi động. Có thể kết hợp **pre-warm theo lịch/dự báo** (khởi động trước giờ có traffic) và giảm cold start bằng cách giữ sẵn model weights trên đĩa local hoặc snapshot. Sau đó chạy lại gate để xác nhận p95 TTFT ≤ 800 ms.
3. Mục đích của một lần **cắt cost** là giảm cost. Ứng viên chi phí bằng hoặc cao hơn (order ID first: +11% vì trả write premium mà gần như không có cache hit) đem thêm **rủi ro và độ phức tạp** (cấu hình mới, thay đổi prompt) mà không có lợi ích, nên ship nó là hồi quy. Gate phải bắt được trường hợp "tưởng là tối ưu" nhưng thực ra làm đắt hơn, vì loại lỗi này không hiện ra ở eval hay latency (cả hai đều giữ nguyên). Không có gate này, đội có thể báo "đã bật prompt caching" như một thành tích trong khi hoá đơn tăng.
4. Gắn script ở: (a) **CI** của repo cấu hình router/prompt: mọi PR đổi model, ngưỡng cascade, prompt layout, cache hay infra phải chạy eval offline và gate, exit 1 thì chặn merge; (b) **trước khi rollout** cấu hình router (bước pre-deploy trong pipeline CD), sau đó chạy lại trên số liệu **canary/shadow** từ traffic thật trước khi tăng lên 100%; (c) định kỳ (hằng tuần) trên production để phát hiện drift. **Override**: chỉ owner dịch vụ (tech lead/SRE on-call) **cùng** product owner hoặc FinOps lead được phê duyệt, bắt buộc có lý do ghi trong PR, thời hạn hết hiệu lực và ticket theo dõi. Riêng lỗi `eval_below_min` thì không ai được override nếu chưa có sign-off của bộ phận chất lượng.
