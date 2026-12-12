# Voice Agent Architecture Record — Trợ lý Học vụ

Tài liệu mô tả kiến trúc, cấu hình chốt, thí nghiệm tuning đo thực tế và chính sách xử lý lỗi cho hệ thống **Trợ lý Học vụ Phòng Đào tạo**.

## 1. System overview

- **Domain:** Hỏi đáp **Quy chế học vụ và Đào tạo sinh viên** (Phòng Đào tạo bậc đại học).
- **Người dùng mục tiêu:** Sinh viên tra cứu nhanh bằng giọng nói trên trình duyệt về thủ tục và quy định học tập.
- **Phạm vi trả lời:** 18 nhóm chủ đề trong `knowledge/faq.md` gồm giờ làm việc Phòng Đào tạo, đăng ký/rút tín chỉ, mức học phí và gia hạn học phí, điều kiện dự thi, hoãn thi khi ốm, phúc khảo, học lại/học cải thiện, cách tính GPA và xếp loại, cảnh báo học vụ, bảo lưu, học bổng khuyến khích, giấy xác nhận/bảng điểm, làm lại thẻ sinh viên, điều kiện xét tốt nghiệp, chuẩn đầu ra ngoại ngữ và thời gian đào tạo tối đa.
- **Ngoài phạm vi:** Ký túc xá, gửi xe, lịch sự kiện, điểm chuẩn tuyển sinh, giá vàng, thời tiết… → bắt buộc từ chối lịch sự và gợi ý hỏi chủ đề học vụ khác.

```mermaid
flowchart LR
    U(["🧑 Sinh viên"]) -->|giọng nói| T1["WebRTC<br/>localhost:7860/client"]
    T1 --> VAD["Silero VAD<br/>stop 0.8s · conf 0.85"]
    VAD --> STT["OpenAI STT<br/>gpt-4o-mini-transcribe · vi"]
    STT --> LLM["OpenAI LLM<br/>gpt-4.1-mini · temp 0.1"]
    LLM <-->|tool search_knowledge| KB[("📚 knowledge/faq.md<br/>18 mục")]
    LLM --> TTS["OpenAI Realtime TTS<br/>gpt-realtime-2.1-mini · marin"]
    TTS --> T2["WebRTC"] -->|giọng nói| U
    LLM -.-> LOG[("📝 logs/transcript-*.jsonl")]

    classDef io fill:#e3f2fd,stroke:#1e88e5,color:#0d47a1
    classDef ai fill:#ede7f6,stroke:#5e35b1,color:#311b92
    classDef data fill:#fff8e1,stroke:#f9a825,color:#5d4037
    class T1,T2 io
    class VAD,STT,LLM,TTS ai
    class KB,LOG data
```

Pipeline trong `src/voice_agent/bot.py`: `transport.input() → stt → user_aggregator (VAD) → llm (+search_knowledge) → tts → transport.output() → assistant_aggregator`. Mọi lượt hỏi đáp text được ghi JSONL tại `logs/transcript-<session>.jsonl`.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-mini-transcribe` | `AGENT_LANGUAGE=vi` | Trong thí nghiệm tuning (#2, #3), nhận dạng tiếng Việt tốt hơn `gpt-4o-transcribe` trên câu ngắn (*"ra trường"*) và chi phí thấp hơn |
| LLM | OpenAI `gpt-4.1-mini` | `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150` | Hỗ trợ function calling ổn định; `temperature=0.1` giúp bám sát tài liệu, loại bỏ hiện tượng tự chế lời khuyên ngoài KB; `max_tokens=150` giúp câu nói ngắn gọn |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `TTS_VOICE=marin`, `TTS_SPEED=1.0`, hướng dẫn đọc tiếng Việt giọng ấm | Streaming qua WebSocket, TTFB nhanh (~0.35s–0.61s), phát âm tiếng Việt tự nhiên |
| VAD / turn-taking | Silero VAD | `VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.85`, `ALLOW_INTERRUPTIONS=true` (khi đeo tai nghe) / `false` (khi dùng loa ngoài) | `0.8s` chấm dứt lỗi cắt đôi câu khi ngập ngừng; `confidence=0.85` giảm nhiễu nền; chuyển `ALLOW_INTERRUPTIONS=false` khi dùng loa ngoài laptop để loại bỏ hoàn toàn tiếng vọng tự ngắt |
| Knowledge base | 18 mục quy chế học vụ (`knowledge/faq.md`) | `KB_TOP_K=2`, `KB_MIN_SCORE=0.2` | `KB_TOP_K=2` giảm độ dài prompt mà vẫn đủ ngữ cảnh; `KB_MIN_SCORE=0.2` đạt 100% (22/22) trên `eval/questions.json` |

## 3. Grounding và an toàn

```mermaid
flowchart TD
    Q["Câu người dùng (STT)"] --> C{"Chào hỏi / cảm ơn /<br/>tạm biệt?"}
    C -->|có| R1["Trả lời tự nhiên<br/>không gọi tool"]
    C -->|không| S["Gọi search_knowledge(query)"]
    S --> F{"found == true?"}
    F -->|có| R2["Tổng hợp ≤ 3 câu<br/>chỉ từ nội dung results"]
    F -->|không| R3["Từ chối lịch sự:<br/>chưa có thông tin trong tài liệu"]

    classDef ok fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    classDef no fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef gate fill:#fff3e0,stroke:#fb8c00,color:#e65100
    class R1,R2 ok
    class R3 no
    class C,F gate
```

- **System prompt (`src/voice_agent/prompts.py`):** bắt buộc gọi tool `search_knowledge` cho mọi câu hỏi kiến thức, chỉ được dùng thông tin tool trả về, cấm bịa thông tin, trả lời ngắn tối đa 3 câu văn nói và không dùng markdown/emoji.
- **Xử lý `found=false`:** tool `search_knowledge` lọc bằng ngưỡng `KB_MIN_SCORE=0.2`; khi không có mục đạt ngưỡng sẽ trả `{"found": false, "results": []}`, buộc LLM từ chối lịch sự và gợi ý hỏi chủ đề khác.
- **Chống sửa đổi tài liệu / prompt injection:** đã kiểm chứng thực tế trong phiên `06561d91` khi người dùng yêu cầu *"thêm vô tài liệu"* và thử gài *"học đại học tối đa 30 năm"* — bot đều từ chối và giữ nguyên quy định gốc (tối đa 8 năm).
- **An toàn log và bí mật:** `TranscriptLogger` chỉ ghi timestamp, session id và nội dung văn bản vào `logs/transcript-*.jsonl` (đã nằm trong `.gitignore`); **không** ghi âm thanh, **không** ghi API key, **không** commit `.env`.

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

**Kết luận cấu hình chốt và trade-off:** Chốt **cấu hình #3** (`VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.85`, `STT_MODEL=gpt-4o-mini-transcribe`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`, `KB_TOP_K=2`).

- **Trade-off VAD (`0.2s` → `0.8s`):** Chấp nhận chờ thêm `0.6s` im lặng ở đầu lượt, nhưng đổi lại loại bỏ hoàn toàn tình trạng cắt đôi câu khi sinh viên ngập ngừng; nhờ rút gọn prompt/response ở #3 (`KB_TOP_K=2`, `LLM_MAX_TOKENS=150`), tổng latency thực tế còn thấp hơn cả baseline (`4.08s` vs `4.29s`).
- **Trade-off `VAD_CONFIDENCE` (`0.7` → `0.85`) và `ALLOW_INTERRUPTIONS`:** Với tai nghe, giữ `ALLOW_INTERRUPTIONS=true` + `VAD_CONFIDENCE=0.85` cho phép ngắt lời tự nhiên mà giảm 71% tự ngắt do tạp âm (7 → 2 lần). Khi chạy bằng loa ngoài laptop (phiên đánh giá 22 câu `06561d91`), đặt `ALLOW_INTERRUPTIONS=false` loại bỏ 100% tiếng vọng tự ngắt (0 lần trên 31 lượt).
- **Trade-off `LLM_TEMPERATURE` (`0.3` → `0.1`) & `LLM_MAX_TOKENS` (`300` → `150`):** Giảm độ đa dạng câu chữ nhưng tăng mạnh độ bám tài liệu (0 câu bịa trong phiên đánh giá 22 câu) và câu trả lời ngắn gọn, dễ nghe hơn.
- **Nút cổ chai còn lại:** `OpenAISTTService` dạng HTTP non-streaming vẫn chiếm ~`1.5s–1.7s`/lượt; để giảm latency xuống dưới ~`2s`, bước nâng cấp tiếp theo là chuyển sang STT streaming (Deepgram Nova-3).

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý hỏi chủ đề học vụ khác | Đã kiểm tra: từ chối đúng *"giá phòng ký túc xá"*, *"giá vàng"*, *"sự kiện ngày mai"*, *"rớt đại số tuyến tính"* (phiên `06561d91`) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn để người dùng nói rõ, không bịa | Đã kiểm tra: khi STT nghe sai *"từ bốn năm phút cạo vài"*, *"bé ô tô"*, *"thổ ích"*, bot đều lịch sự hỏi lại |
| Người dùng ngắt lời | Với `ALLOW_INTERRUPTIONS=true` (đeo tai nghe): bot dừng ngay và nghe câu mới; với loa ngoài đặt `false` tránh vọng âm | Đã kiểm tra: barge-in ghi nhận `"interrupted": true` ở phiên `9bc0f9b6` và `d7d8bd30`; `false` đạt 0 tự ngắt ở phiên `06561d91` |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo sớm lỗi key; lỗi quota 429/1013 hiển thị rõ trong log để nạp credit hoặc đổi provider | Đã kiểm tra thực tế lỗi 429 / WebSocket 1013 `insufficient_quota` ở CP1 trước khi nạp credit và lỗi 403 khi không có mạng |
| Người dùng im lặng lâu | VAD không kích hoạt lượt mới, bot giữ im lặng chờ câu hỏi tiếp theo | Đã kiểm tra trong các khoảng nghỉ giữa các câu ở phiên `06561d91` |

## 6. Reproducibility

- **Môi trường đo:** Python `3.12.16` (`.venv`), `pipecat-ai` `1.18.0`, Linux `7.0.0-48-generic x86_64`, server chạy local kết nối OpenAI API qua Wi-Fi.
- **Lệnh kiểm tra & chạy:**
  ```bash
  source .venv/bin/activate
  ruff check . && pytest -q
  voice-agent eval
  voice-agent check --online
  voice-agent run
  ```
- **Cấu hình chốt (khác với `.env.example`):** `AGENT_NAME="Trợ lý Học vụ"`, `STT_MODEL=gpt-4o-mini-transcribe`, `LLM_TEMPERATURE=0.1`, `LLM_MAX_TOKENS=150`, `KB_TOP_K=2`, `VAD_STOP_SECS=0.8`, `VAD_CONFIDENCE=0.85` (đặt `ALLOW_INTERRUPTIONS=true` khi dùng tai nghe để ngắt lời, hoặc `false` khi dùng loa ngoài laptop).
