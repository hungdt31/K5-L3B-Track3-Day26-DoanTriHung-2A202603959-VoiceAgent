# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

TODO: domain đã chọn, người dùng mục tiêu, phạm vi câu hỏi agent được trả lời.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | TODO | TODO | TODO |
| LLM | TODO | TODO | TODO |
| TTS | TODO | TODO | TODO |
| VAD / turn-taking | TODO | TODO | TODO |
| Knowledge base | TODO (số mục, nguồn) | `KB_TOP_K`, `KB_MIN_SCORE` | TODO |

## 3. Grounding và an toàn

TODO: system prompt bắt buộc điều gì; khi nào gọi tool; xử lý `found=false`; cách tránh
LLM trả lời ngoài tài liệu; thông tin nào không ghi vào log.

## 4. Thí nghiệm tuning

Đo latency = `VAD_STOP_SECS` + tổng TTFB (`STT` + `LLM` + `TTS`) trích trực tiếp từ log Pipecat (`enable_metrics=True`) trên cùng bộ **5 câu hỏi cố định** bằng giọng nói (4 câu trong KB: *hoãn thi cuối kỳ*, *điều kiện ra trường*, *học lại — có ngập ngừng giữa câu*, *phúc khảo bài thi* + 1 câu ngoài phạm vi: *làm sao để thi tốt*):

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env.example`: `VAD_STOP_SECS=0.2`, `VAD_CONFIDENCE=0.7`, `gpt-4o-transcribe`, `temp=0.3`, `max_tokens=300`, `KB_TOP_K=3`) · phiên `9080ffa2` | 4.29 | 3 (1 cắt giữa câu, 2 tự ngắt) | 4/5 | `VAD 0.2s` cắt đôi câu khi ngập ngừng (*"Khi mà tôi muốn"*); STT nghe nhầm *"ra trường"* → *"vào trường"* |
| 1 | `VAD_STOP_SECS=0.8` · phiên `d051a476` | 4.23 | 0 cắt giữa câu (5 tự ngắt) | 3/5 | Hết cắt giữa câu người dùng (*"Khi mà tôi muốn tìm hiểu về học lại..."* trọn vẹn), nhưng `gpt-4o-transcribe` vẫn nghe nhầm *"ra trường"* → *"gia trường"* và dễ tự ngắt do tạp âm |
| 2 | #1 + `STT_MODEL=gpt-4o-mini-transcribe` · phiên `460b8413` | 4.23 | 0 cắt giữa câu (7 tự ngắt) | 4/5 | STT nhận đúng cả 4/4 câu trong KB (kể cả *"ra trường"*); nhưng `temp=0.3` khiến LLM tự chế lời khuyên ở câu ngoài phạm vi và bot vẫn hay tự ngắt |
| 3 | #2 + `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`, `KB_TOP_K=2`, `VAD_CONFIDENCE=0.85` · phiên `9bc0f9b6` | 4.08 | 0 cắt giữa câu (2 tự ngắt) | 5/5 | Latency thấp nhất (`4.08s`), giảm mạnh tự ngắt do tiếng loa/tạp âm, bám sát tài liệu hơn và không bịa câu ngoài phạm vi |

```mermaid
xychart-beta
    title "Latency trung bình theo cấu hình đo thực tế (giây)"
    x-axis ["#0 baseline", "#1 VAD 0.8", "#2 mini-STT", "#3 chốt"]
    y-axis "giây" 0 --> 5
    bar [4.29, 4.23, 4.23, 4.08]
```

**Kết luận cấu hình chốt và trade-off:** Chốt **cấu hình #3** (`VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.85`, `STT_MODEL=gpt-4o-mini-transcribe`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`, `KB_TOP_K=2`, giữ `ALLOW_INTERRUPTIONS=true`).

- **Trade-off VAD (`0.2s` → `0.8s`):** Chấp nhận chờ thêm `0.6s` im lặng ở đầu lượt, nhưng đổi lại loại bỏ hoàn toàn tình trạng cắt đôi câu khi sinh viên ngập ngừng; nhờ rút gọn prompt/response ở #3 (`KB_TOP_K=2`, `LLM_MAX_TOKENS=150`), tổng latency thực tế còn thấp hơn cả baseline (`4.08s` vs `4.29s`).
- **Trade-off `VAD_CONFIDENCE` (`0.7` → `0.85`):** Giữ `ALLOW_INTERRUPTIONS=true` để vẫn ngắt lời tự nhiên khi cần, đồng thời nâng ngưỡng tin cậy VAD để giảm đáng kể tình trạng bot tự ngắt vì tiếng vọng loa/tạp âm (từ 7 lần xuống 2 lần).
- **Trade-off `LLM_TEMPERATURE` (`0.3` → `0.1`) & `LLM_MAX_TOKENS` (`300` → `150`):** Giảm độ đa dạng câu chữ một chút nhưng tăng mạnh độ bám tài liệu (grounding) và làm câu trả lời ngắn gọn, dễ nghe hơn qua giọng nói.
- **Nút cổ chai còn lại:** `OpenAISTTService` dạng HTTP non-streaming vẫn chiếm ~`1.5s–1.8s`/lượt; nếu cần giảm latency xuống dưới ~`2s` trong môi trường production, bước tiếp theo là chuyển sang STT streaming (như Deepgram Nova-3).

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | TODO |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | TODO | TODO |
| Provider lỗi 401/429/timeout | TODO | TODO |
| Người dùng im lặng lâu | TODO | TODO |

## 6. Reproducibility

TODO: phiên bản Python, `pipecat-ai`, model, lệnh chạy, phần cứng/mạng khi đo latency.
