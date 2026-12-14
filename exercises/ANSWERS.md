# Bài làm Ngày 27 · FinOps

Họ tên: Dương Thanh Bình
Mã sinh viên: 2A202603531

Kết quả từng bài nằm trong [sổ chi phí](cost_ledger.txt), [báo cáo theo tenant](showback.md), [bảng ngưỡng cascade](pareto.csv), [biểu đồ Pareto](pareto.png) và [kết quả chạy gate](gate_results.txt).

## Bài 1 · Unit economics

Output: request RAG Sonnet $0.0214. A (Sonnet): $0.0100/call, $0.1652/resolved ticket. B (Haiku): $0.0005/call, $0.6486/resolved ticket.

1. B rẻ hơn A 20 lần mỗi call nhưng đắt hơn khoảng 3.9 lần mỗi ticket giải quyết được. Gần như toàn bộ cost của B là escalation: 30 × $1.50 = $45.0 trên tổng $45.4. Model call chỉ tốn $0.20, tool $0.20.
2. Gọi H là chi phí chuyển một ticket cho người xử lý. Điểm hoà vốn thoả (3.2 + 8H)/92 = (0.4 + 30H)/70, tức H ≈ $0.085. Trên mức này, A rẻ hơn. Bài mô phỏng dùng H = $1.50.
3. Với cùng 100 ticket, B gọi model 400 lần và giải quyết được 70 ticket. A chỉ gọi 300 lần mà giải quyết được 92. Đếm lượt gọi có thể khiến B trông năng suất hơn, còn nhìn giá token thì bỏ sót tiền xử lý 30 ticket còn lại.

## Bài 2 · Visibility & attribution

Showback prod theo tenant: acme $0.1320 (40.8%), lawfirm $0.1160 (35.8%), startup_x $0.0487 (15.1%), `(untagged)` $0.0270 (8.3%); tổng $0.3237. Thiếu tag: req-007 (`user_id`), req-008 (`feature`). `untagged_share` = 5.8%.

1. acme tốn nhất, lawfirm thứ hai. Tuy vậy phần `(untagged)` ($0.0270, từ req-012 không có cả tenant lẫn team_id) lớn hơn khoảng cách giữa hai tenant ($0.016); nếu khoản này là của lawfirm thì lawfirm vượt acme. Nên trả lời CFO kèm điều kiện: acme dẫn đầu nhưng còn 8.3% spend chưa rõ tenant. req-010 cũng chỉ gán được nhờ fallback `team_id`.
2. Gateway tự điền các tag suy ra được: `tenant` từ team của API key, `user_id` từ session/JWT, `model` từ request. `feature` gắn mặc định theo API key lúc cấp key. Chỉ trả lỗi 400 cho request prod vẫn thiếu tag sau khi đã tự điền, và chạy warn-only 1–2 tuần trước để sửa client.
3. Bắt đầu bằng showback, vì tag còn thiếu và chưa có quy ước chia shared cost. Rủi ro: không có hệ quả tài chính nên team có thể bỏ qua số liệu. Có thể đặt điều kiện chuyển sang chargeback khi `untagged_share` < 2% trong một tháng.

## Bài 3 · Routing & cascade theo Pareto

Baseline 100% Sonnet: resolution 98.3%, $0.00819/resolved. Biểu đồ: `pareto.png`.

1. Gate 90% chọn ngưỡng 0.6: resolution 90.5%, escalate 17.4%, $0.00199/resolved, tiết kiệm khoảng 75.6% so với Sonnet-only (tính từ số chưa làm tròn trong `pareto.csv`; bài 7 làm tròn thành −76%). Đổi lại resolution giảm từ 98.3% xuống 90.5%.
2. Với `human_cost_usd=1.5`, ngưỡng tốt nhất thành 1.0 ($0.03454/resolved). Ở 0.6 cost tăng lên $0.15945 vì 9.5% ticket thất bại, mỗi ticket $1.5, lớn hơn nhiều so với chênh lệch giá model. Ngay cả ngưỡng 1.0 vẫn thua Sonnet-only ($0.03413), nên với mức human cost này không nên dùng cascade.
3. Ngưỡng 1.0: cascade tốn $0.00860 so với $0.00819 của Sonnet-only. Mọi ticket đều bị escalate nên trả cả call Haiku lẫn Sonnet, trong khi resolution không đổi (98.3%) vì câu trả lời cuối vẫn là của Sonnet.
4. Trong 1.000 ticket giả lập, ngưỡng 0.6 chỉ dư 5 ticket so với mức tối thiểu 900. Trước khi triển khai, cần thử lại trên ticket thật theo tenant và độ khó, xem Haiku có tự tin ở những câu trả lời sai hay không. Các ticket phải gọi tiếp Sonnet còn cần đo p95 latency vì phải chờ hai lượt gọi.

## Bài 4 · Prompt caching

Không cache: $0.02140/req, $64,200/tháng. Cache hit 80%: $0.01004/req, $30,120/tháng (giảm khoảng 53%). Thứ tự prefix: ổn định trước 9 hit/1 miss; order ID lên đầu 2 hit/8 miss.

1. Hoà vốn với Sonnet: TTL 5 phút khoảng 20.8% (0.25/1.20), TTL 1 giờ khoảng 51.3% (1/1.95). TTL 1 giờ đáng dùng khi các request chung prefix thường cách nhau hơn 5 phút nhưng dưới 1 giờ (traffic thưa, tenant nhỏ, agent chạy tool lâu). Traffic dày thì TTL 5 phút là đủ.
2. Khi order ID đứng đầu, mỗi ID mới làm đổi prefix. Trong 10 request chỉ có 2 lần dùng lại prefix, còn 8 lần phải trả phí ghi cache. Tỉ lệ hit 20% thấp hơn mức hoà vốn 20.8% của TTL 5 phút.
3. Sau cache, output (500 × $10/MTok = $0.0050) chiếm khoảng 50% cost, prefix 46%, suffix 4%. Bước tiếp theo là giảm output: đặt `max_tokens`, yêu cầu câu trả lời ngắn hoặc structured output. Sau đó route câu dễ sang Haiku và dùng Batch cho việc không cần realtime.
4. (tuỳ chọn) Chưa làm vì không có llama.cpp.

## Bài 5 · Semantic-cache trap

Embedding offline (character trigram), 16 cặp:

| Ngưỡng | Hits | False hits | False-hit rate | Với entity guard |
|---:|---:|---:|---:|---|
| 0.80 | 11 | 8 | 73% | 3 hits, 0 false |
| 0.85 | 8 | 7 | 88% | 1 hit, 0 false |
| 0.90 | 7 | 6 | 86% | 1 hit, 0 false |
| 0.95 | 0 | 0 | 0% | 0 hit |

1. Ở 0.85, false-hit rate là 88% (7/8). Khách hỏi đơn #48291 có thể nhận trạng thái của đơn #48213, được báo SALE20 dùng được theo kết quả của SALE50, hoặc thấy thông tin đơn của số điện thoại khác, tức là vừa sai vừa lộ dữ liệu.
2. Ở 0.95 hết false hit nhưng cũng hết hit, cache không còn tác dụng. Near-miss còn có similarity cao hơn paraphrase (SALE50/SALE20 = 0.930, trong khi một cặp paraphrase chỉ 0.509), nên không ngưỡng nào tách được hai nhóm.
3. Guard chỉ so các token có chữ số nên bỏ sót phủ định ("có" / "không" trả góp), ngày viết bằng chữ ("thứ hai" / "chủ nhật"), tên sản phẩm, địa điểm, số viết bằng chữ, và trường hợp cùng câu hỏi nhưng khác user. Cần thêm cache key theo user/tenant và không cache câu hỏi phụ thuộc dữ liệu cá nhân.
4. Chưa đo với Gemini. Nếu điểm của các câu cùng nghĩa tăng nhưng điểm của các cặp khác mã đơn vẫn thấp hơn, có thể nâng ngưỡng để giữ được nhiều hit đúng hơn. Nếu cả hai nhóm cùng tăng điểm thì vẫn có nguy cơ trả nhầm đơn.

## Bài 6 · Log sampling

50,000 log, giữ 8,538 (giảm 5.9 lần); giữ đủ 98/98 ERROR. Với 1M log/ngày, 4 KB/log: $2.10/ngày còn $0.36/ngày.

1. Giảm 5.9 lần. Thấp hơn 10–100 lần vì 567/5,000 trace (11.3%) phải giữ toàn bộ 10 log, chiếm 5,670 trong 8,538 log giữ lại. Với trace bình thường, 6/10 log là INFO giữ 10%, nên chỉ giảm khoảng 15 lần. Dữ liệu giả lập có tỉ lệ lỗi và trace chậm khá cao.
2. Với trace bình thường, bucket dưới 0.01 giữ cả INFO và DEBUG. Từ 0.01 đến dưới 0.10 chỉ giữ INFO. Nhờ vậy, khi đọc được dòng DEBUG của một tool call thì vẫn còn các dòng INFO của cùng trace để đối chiếu. Lấy mẫu riêng từng dòng có thể làm mất ngữ cảnh đó.
3. Head sampling quyết định khi trace mới bắt đầu, lúc chưa biết nó có chậm hay tốn tiền không, nên bỏ khoảng 90% các trace chậm và trace đắt, cũng là những trace cần nhất khi debug.
4. Khi cần điều tra một tenant, có thể tạm tăng tỉ lệ giữ trace bình thường của riêng tenant đó. Mỗi trace mẫu có 10 log, nên dùng `log_cost` để tính số trace có thể giữ thêm mỗi ngày trong ngân sách debug.

## Bài 7 · Cut-validation gate

| Ứng viên | Eval | p95 latency | p95 TTFT | Cost | Kết quả |
|---|---:|---:|---:|---:|---|
| Cascade th=0.6 | 0.905 | 3,900 ms | 700 ms | −76% | PASS (exit 0) |
| 100% Haiku | 0.818 | 1,900 ms | 300 ms | −94% | FAIL: `eval_below_min`, `eval_regression` |
| Prefix order ID first | 0.920 | 3,350 ms | 560 ms | +11% | FAIL: `no_savings` |
| Scale-to-zero | 0.920 | 9,400 ms | 8,900 ms | −17% | FAIL: `latency_p95`, `ttft_p95` |

SLO: eval ≥ 0.90, drop ≤ 0.02, p95 latency ≤ 4,000 ms, p95 TTFT ≤ 800 ms.

1. Rẻ nhất là 100% Haiku ($0.00049/resolved, −94%) nhưng eval 0.818, dưới mức 0.90 và giảm 0.102 so với baseline (cho phép 0.02). Giống bài 1 và bài 3: rẻ mỗi call nhưng giải quyết ít ticket hơn.
2. Giữ tối thiểu một replica ấm thay vì scale về 0, hoặc chuyển request sang API trong lúc node đang khởi động; có thể bật trước theo lịch traffic. Sau đó chạy lại gate để kiểm tra p95 TTFT ≤ 800 ms.
3. Thay đổi không giảm cost thì chỉ thêm rủi ro và độ phức tạp. Ứng viên order ID first giữ nguyên eval và latency, nên chỉ kiểm tra cost mới phát hiện được nó làm hoá đơn tăng 11%.
4. Chạy gate trong CI khi PR đổi model, ngưỡng cascade, prompt hoặc cache. Exit 1 thì chặn merge. Trước khi triển khai toàn bộ, chạy lại trên số liệu canary. Nếu cần ngoại lệ, mình đề xuất tech lead và người phụ trách SLO cùng duyệt, ghi rõ trong PR chỉ số nào vượt ngưỡng.
