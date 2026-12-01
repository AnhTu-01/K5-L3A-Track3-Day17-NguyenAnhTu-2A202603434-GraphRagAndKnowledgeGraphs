# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Anh Tú · **MSSV:** 2A202603434 · **Provider / model:** `LLM_PROVIDER=openai` (endpoint tương thích OpenAI), `MODEL_STRONG` và `MODEL_FAST` xem ghi chú bên dưới

> **Ghi chú trung thực.** (1) Mã Part 2–7 được viết với sự hỗ trợ của trợ lý AI (Claude); mình chạy toàn bộ bước dựng chỉ mục và benchmark bằng key riêng và đọc, kiểm lại kết quả. (2) Mình sửa `kb/llm.py` hai chỗ: nâng mức token tối thiểu cho provider `openai` (model Gemini tính token suy nghĩ vào giới hạn đầu ra nên câu trả lời bị cắt cụt) và kéo dài thời gian thử lại khi bị giới hạn tốc độ (429). (3) **Hai model khác nhau trong một benchmark.** Ghi chú trang, wiki, đồ thị, closed_book, flat, agentic, wiki và phần lớn graph chạy bằng `gemini-3.5-flash-lite` (cả strong và fast, bản miễn phí). Do hết hạn mức, các lượt chạy sau cùng (toàn bộ hybrid và một số câu cuối của graph) dùng `baidu/ernie-5.5-flash-preview:free` qua OpenRouter, cả sinh câu trả lời lẫn chấm điểm. Dòng đầu của `out/benchmark.md` chỉ ghi model hiện hành trong `.env` (ERNIE), không đúng cho mọi hàng. Vì vậy so sánh graph/hybrid với các hệ thống còn lại không hoàn toàn sạch.

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống đi qua cùng một client `llm.chat()`, cùng `generate()` và `ANSWER_SYSTEM`, cùng `max_tokens`, cùng model và cùng bộ chấm; chỉ ngữ cảnh thay đổi. Token được đếm trong `Usage` gắn với từng thread; `imap/pmap` chạy mỗi câu trong một thread, đặt lại bộ đếm cho từng việc rồi cộng bộ đếm con vào bộ đếm của thread cha (có khoá), nên token của các thread song song vẫn được cộng đủ.
2. **Metadata trang:** `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`. `next` và `links` dùng cho `follow_links` ở agentic và cho cạnh `NEXT`, `LINKS_TO`; `symbols` dùng cho cạnh `MENTIONS`, `MEMBER_OF` và làm hạt giống GraphRAG; `section` dùng cho `IN_SECTION` và để chỉ so sánh trùng lặp giữa các section khác nhau.
3. **Loại câu hỏi (25 câu):** single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán ban đầu: flat RAG thua ở multi_hop, cross_component, aggregation, conflict (đối chiếu ở mục 7: dự đoán chỉ đúng một phần).

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |

Trang dài nhất: `graph-nexus-timeline-js-api` (41.246 ký tự) · ngắn nhất: `examples-teammessages` (105 ký tự) · Số cặp gần trùng: 16 (đều là `timeline-react-*` so với `timeline-js-*`) · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), rồi `Chart.merge`, `Chart.options`, `Chart.expand`, `Chart.setProperties`, `Graph.neighbours` (6 trang mỗi cái).

Nhận xét: 45 trong 110 trang là bản JS và bản React của cùng một tài liệu, nên top-k dễ bị các bản trùng chiếm chỗ. Thông tin cho câu multi-hop và cross-component nằm rải trên nhiều trang, còn câu conflict cần hai trang nói khác nhau, nên một chunk đơn lẻ không thể làm lộ mâu thuẫn.

## 2. Chunking, BM25, flat RAG

Đo trên 23 câu có gold page: số câu có **đủ** gold page trong top-6 là **19 (fixed)** và **20 (heading)**. Hai cách khác nhau đúng một câu.

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| q11 (conflict) | pdf-export, about-security, third-party-libraries | 2/3 | **3/3** |
| q09 (cross_component) | 2 trang | 1/2 | 1/2 |
| q18 (multi_hop) | 2 trang | 1/2 | 1/2 |
| q04 (single_hop) | 2 trang | 2/2 | 2/2 |

Breadcrumb đưa tiêu đề trang và đường dẫn H2/H3 vào chính văn bản của chunk, nên một chunk ngắn như "Dependencies: None." vẫn mang tên tính năng (PDF Export) và BM25 khớp được theo tên; q11 là ví dụ duy nhất heading cứu thêm một gold page. Tokenizer tách `camelCase` và tên có dấu chấm (`GraphNexus.webGLSupport` → `web`, `gl`, `support`) nên câu hỏi dùng từ thường vẫn khớp tên API. Mẫu nhỏ (một câu chênh lệch), nên chưa kết luận chắc được về chunking.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 (dừng ngay bước 1) | 1 | `answer()` | judge cho là đủ ngữ cảnh |
| q23 (phải đọc thêm trang) | 2 | `open_page(graph-nexus-basics-combos)` → `answer()` | đủ sau khi mở trang |
| q07 (aggregation) | 3 | `search(centrality measures direction)` → `search(Graph Centrality Closeness Bet…)` → `answer()` | đủ sau hai lần tìm |
| q24 (unanswerable) | 2 | `search(commercial license price cost)` → `search(pricing commercial license cos…)` | bị kẹt: lần tìm thứ hai không thêm bằng chứng mới, `sufficient=False` |
| q25 (unanswerable) | 1 | `search(Svelte)` | bị kẹt, không có gì mới, `sufficient=False` |

Không câu nào dùng `follow_links` trong lần chạy này; hành động bổ sung chủ yếu là `search` (q02, q07, q24, q25) và một lần `open_page` (q23). Chi phí: agentic trung bình **2,2 lời gọi LLM mỗi câu** so với **1,0** của flat (kể cả lời gọi judge), và token vào **1.996 so với 1.051** (khoảng 1,9 lần).

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được (trích nguyên văn từ `data/wiki/_lint.md`):**
  `CONFLICT: Using PDF chart export requires importingPDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security] vs PDF export has no external dependencies [graph-nexus-features-pdf-export].`
  **Kiểm tra trên trang gốc:** `graph-nexus-features-pdf-export.md` mục "Dependencies" ghi "None. The PDF writer is built into Nexus…", còn `graph-nexus-about-security.md` ghi PDF chart export cần import PDFKit. Đây là mâu thuẫn thật.
- Một mâu thuẫn thật khác: `graph-nexus-best-practices-obfuscation-requirements` yêu cầu file chứa Nexus lớn hơn bản gốc ít nhất 20%, trong khi `graph-nexus-timeline-js-obfuscation-requirements` nói không yêu cầu obfuscation hay đệm kích thước bundle.
- Có cả **cảnh báo giả**: ví dụ "no runtime dependencies" so với "Vue 3 là optional peer dependency" (`frameworks`) thực ra không mâu thuẫn, vì peer dependency tuỳ chọn không phải runtime dependency. Wiki sinh 15 dòng conflict nhưng không phải dòng nào cũng đúng.
- **Chi phí index wiki (`out/index_costs.json`):** 22 lời gọi, 35.510 token vào / 23.920 token ra. Số này chỉ tính phần biên dịch 22 bài; 110 lời gọi ghi chú trang chạy ở lần trước và không nằm trong con số này, nên chi phí thực cao hơn.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Node: Symbol 266, Page 110, Option 89, Feature 65, Value 33, Method 30, Library 21, Component 19, Section 11, Object 11, Mode 11, Event 10 | 676 | — |
| LINKS_TO 347, MENTIONS 434, MEMBER_OF 256, IN_SECTION 110, NEXT 95 | 1.242 | deterministic |
| CONFIGURED_BY 122, PART_OF 99, REQUIRES 95, DEFAULT_IS 38, IGNORES 11, REPLACED_BY 5, ALTERNATIVE_TO 4, INCOMPATIBLE_WITH 4 | 378 | llm |
| MENTIONED_IN 533, RELATED 348 | 881 | derived |

- **Tỉ lệ triple bị loại:** mô hình trả 379 triple thô; sai ontology **0 (0%)**, sai evidence **1 (0,26%)**, còn lại **378** hợp lệ. Tỉ lệ rất thấp vì ontology ngắn và prompt rõ; nó cũng cho thấy bộ lọc chỉ bắt được lỗi hình thức.
- **3 triple hữu ích:** `Chart.export -[REQUIRES]-> Cross-Origin Images (CORS)`; `3D view -[CONFIGURED_BY]-> view3d`; `Self Links -[CONFIGURED_BY]-> selfLinks`.
- **1 triple sai lọt qua bộ lọc:** `Markers -[REQUIRES]-> Markers` (trang `timeline-react-markers`, evidence "Pass markers through the Timeline markers prop"). Lọt vì bộ lọc chỉ kiểm tra quan hệ có trong ontology và câu trích có trên trang; nó không kiểm tra câu trích có thực sự ủng hộ quan hệ, cũng không loại cạnh tự nối (đầu trùng đuôi).

## 6. GraphRAG

- **q11:** subgraph có 204 node, 512 cạnh; 6 trang đưa vào ngữ cảnh gồm `graph-nexus`, `about-performance`, `installing-graph-nexus-and-typescript`, `about-alpha-beta-features`, `about-security`, `basics-architecture`: chỉ **1/3** gold page (`about-security`). Top-6 của flat có **3/3** (`third-party-libraries`, `about-security`, `pdf-export`). Kết quả: q11 graph 0,0 so với flat 0,5. Trang `pdf-export`, nguồn của mâu thuẫn, không vào được subgraph.
- **Bỏ hub cut-off:** subgraph tăng từ 204 lên 270 node (+32%) và từ 512 lên 698 cạnh. Mình **chưa đo** chất lượng câu trả lời khi bỏ cut-off (không chạy thêm benchmark), nên chỉ kết luận được là ngữ cảnh phình ra.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 34% | 0% | 6.32 | 1.0 | 41 / 76 | 0.0000 | 0 |
| flat | 94% | 93% | 5.87 | 1.0 | 1051 / 70 | 0.0000 | 0 |
| agentic | 98% | 92% | 17.68 | 2.2 | 1996 / 103 | 0.0000 | 0 |
| wiki | 60% | 96% | 1.63 | 1.0 | 1960 / 40 | 0.0000 | 0 |
| graph | 78% | 72% | 8.04 | 1.0 | 2495 / 70 | 0.0000 | 0 |
| hybrid | 88% | 96% | 3.47 | 1.0 | 2510 / 291 | 0.0000 | 0 |

1. **Hệ thống thắng theo loại câu** (cỡ mẫu nhỏ): aggregation (n=2): agentic 100% so với flat 75%, ví dụ q07 agentic 1,0 còn flat 0,5 vì agentic tìm thêm hai lần về centrality; conflict (n=1): wiki 100% (q11) vì wiki đưa sẵn dòng CONFLICT, trong khi flat và agentic chọn một phía (0,5); cross_component (n=3): agentic, graph, hybrid đều 100%, flat 83%, wiki 0%; multi_hop và single_hop: flat và agentic 100%, wiki thấp nhất (75%, 65%). Dự đoán "flat thua multi_hop" sai: flat đạt 100% ở multi_hop.
2. **Recall không giải thích hết accuracy:** wiki có recall 96% nhưng accuracy chỉ 60% (ví dụ q04, q07, q09, q14 recall 1,0 mà điểm 0): wiki nén thành các câu fact nên mất chi tiết. Ngược lại graph có recall thấp (72%) và các câu recall 0 (q07, q13, q18) đều điểm 0, ở đây recall thấp giải thích được lỗi.
3. **Điểm hoà vốn:** không có. Chi phí index graph là 159.871 token (130.582 vào + 29.289 ra) và wiki là 59.430 token (chưa tính 110 lời gọi ghi chú). Mỗi câu hỏi graph tốn 2.565 token và wiki 2.000, trong khi flat chỉ 1.121 token: graph và wiki **đắt hơn flat ở từng truy vấn**, nên không bao giờ hoàn vốn theo token. Giá USD đặt 0 (bản miễn phí) nên không tính hoà vốn theo tiền được.
4. **Kiểm tay 5 câu** (q11, q07, q03, q13, q18, hàng flat): đồng ý với judge **4/5**; không đồng ý q18: đáp án mong đợi gồm cả "mỗi năm khoảng một bản major", câu trả lời không nêu mà judge vẫn cho 1,0 vì "ngụ ý". Thiên lệch có thể có: judge cùng model với generator nên có xu hướng chấm cao cho văn phong của chính nó, và phần hybrid được chấm bằng model khác với phần còn lại.

**Giới hạn:** 25 câu, mỗi hệ thống chạy một lần, một số loại chỉ có 1 đến 3 câu (conflict n=1), nên chênh lệch vài điểm phần trăm không có ý nghĩa thống kê; giá token đặt 0 vì dùng bản miễn phí nên cột cost không so sánh được; hai model khác nhau trong cùng bảng (xem ghi chú đầu báo cáo); và model lite yếu hơn model mạnh, nên kết luận về graph có thể khác khi dùng model mạnh hơn.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn BM25 trên chunk theo heading kèm vòng lặp agentic có kiểm tra đủ ngữ cảnh, vì nó đạt 98% với chỉ 2,2 lời gọi mỗi câu và không tốn chi phí dựng chỉ mục."*

Flat đã đạt 94% với một lời gọi và rẻ hơn nên là lựa chọn mặc định; agentic thêm khoảng 4 điểm với gần gấp đôi lời gọi, đáng dùng khi câu hỏi cần ghép nhiều trang (q07, q09). Wiki và graph không thắng ở số liệu này, nhưng dòng `CONFLICT` của wiki tìm ra mâu thuẫn thật trong tài liệu (PDF export), nên nên dùng wiki như công cụ kiểm tra chất lượng tài liệu thay vì làm hệ thống trả lời.
