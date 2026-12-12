# Đánh giá end-to-end — Trợ lý Học vụ (Phòng Đào tạo)

Đánh giá bằng **giọng nói** trên toàn bộ bộ câu hỏi (cấu hình chốt `#3` trong `ARCHITECTURE.md`, tắt tự thu tiếng vọng bằng `ALLOW_INTERRUPTIONS=false` khi dùng loa ngoài laptop). Toàn bộ câu STT nghe được, câu bot trả lời và số liệu TTFB được lấy trực tiếp từ phiên đo thật `logs/transcript-06561d91.jsonl` (31 lượt hội thoại).

## 1. Retrieval offline

Chạy lệnh `voice-agent eval` trên `knowledge/faq.md` (18 mục) và `eval/questions.json` (22 câu: 18 câu trong phạm vi + 4 câu ngoài phạm vi):

```text
Retrieval accuracy: 100% (22/22)
```

## 2. Kết quả bằng giọng nói

Ký hiệu: ✅ trả lời đúng tài liệu · ⚠️ đúng sau khi bot hỏi lại / không bịa · ❌ sai · 🚫 từ chối đúng ngoài phạm vi.

| # | Câu hỏi (nói) | STT nghe được (`transcript-06561d91.jsonl`) | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | :---: | --- |
| 1 | Mấy giờ phòng đào tạo mở cửa? | cho tôi hỏi là mấy giờ phòng đào tạo mở cửa? | T2–T6 sáng 8h–11h30, chiều 13h30–17h; nghỉ T7, CN, lễ | ✅ | Đúng đủ chi tiết |
| 2 | Đăng ký tín chỉ môn học như thế nào? | Đăng ký tín chỉ môn học như thế nào? | Trực tuyến trên cổng đào tạo trước 2 tuần; 12–24 tín chỉ/kỳ | ✅ | Đúng đủ chi tiết |
| 3 | Muốn rút bớt môn đã đăng ký thì sao? | Tôi muốn nút bớt môn học đã đăng ký thì sao? | Tuần đầu hủy miễn phí; 4 tuần đầu không tính điểm, không hoàn phí | ✅ | STT nhầm "rút"→"nút", LLM vẫn hiểu đúng |
| 4 | Học phí một tín chỉ bao nhiêu tiền? | Học phí một tín chỉ là bao nhiêu tiền? | 650 nghìn/TC lý thuyết, 750 nghìn/TC thực hành; đóng trong 3 tuần đầu | ✅ | Đúng đủ số liệu |
| 5 | Nộp học phí muộn có sao không? | Anh học học phí muộn có sao không? | Tạm khóa đăng ký kỳ sau, không được thi; xin gia hạn tối đa 30 ngày tại CTSV | ✅ | STT nhầm nhẹ đầu câu, vẫn trả lời đúng |
| 6 | Nghỉ học nhiều có bị cấm thi không? | nghỉ học nhiều có bị cấm thi không? | Cần dự tối thiểu 80% tiết; nghỉ quá 20% bị cấm thi và phải học lại | ✅ | Đúng đủ số liệu |
| 7 | Em bị ốm đúng hôm thi cuối kỳ có xin hoãn được không? | Em muốn bị ốm đúng không? Thi cuối kỳ thì có sinh hoạt được không? | Nộp đơn kèm giấy bệnh viện tại Phòng Đào tạo trong 3 ngày làm việc; thi kỳ phụ | ✅ | STT nhầm "xin hoãn"→"sinh hoạt", LLM vẫn tra đúng |
| 8 | Muốn phúc khảo bài thi tốn bao nhiêu? | Lần 1: từ bốn năm phút cạo vài thì tốn bao nhiêu? / Lần 2: tớ muốn phúc khảo bài thi hệ thống bao nhiêu? | Lần 1 hỏi lại; lần 2 trả lời 50 nghìn/môn, nộp trong 7 ngày, trả sau 5 ngày làm việc | ⚠️ | Lỗi STT lần 1; lần 2 trả lời đúng 100% |
| 9 | Bị điểm F phải học lại hay học cải thiện? | điểm F thì phải học lại hay là học cải thiện? | Điểm F (<4.0) bắt buộc học lại; D đến C được học cải thiện, lấy điểm cao nhất | ✅ | Đúng đủ chi tiết |
| 10 | Tính điểm trung bình tích lũy xếp loại giỏi bao nhiêu? | tính điểm trung bình ít lỷ xếp loại giỏi là bao nhiêu? | 3,2 đến dưới 3,6 là Giỏi; từ 3,6 trở lên là Xuất sắc | ✅ | STT nhầm "tích lũy"→"ít lỷ", vẫn trả lời đúng |
| 11 | Rớt nhiều môn có bị cảnh báo học vụ không? | Rất nhiều người có bị cảnh cáo học vụ không? | Không đạt >50% tín chỉ hoặc GPA <0,8 kỳ đầu / <1,0 kỳ sau; 2 kỳ liên tiếp buộc thôi học | ✅ | STT nhầm "rớt nhiều môn"→"rất nhiều người", vẫn đúng |
| 12 | Muốn bảo lưu kết quả học một năm được không? | cho tôi hỏi là muốn bảo lưu kết quả học tập một năm được không? | Được, tối đa 2 năm, cần xong ≥1 học kỳ và không bị kỷ luật | ✅ | Đúng đủ điều kiện |
| 13 | Điểm bao nhiêu thì được nhận học bổng? | Điểm bao nhiêu thì được nhận học bổng? | ≥15 tín chỉ, GPA ≥3,2, rèn luyện ≥80, không môn dưới C; xét tự động | ✅ | Đúng đủ điều kiện |
| 14 | Xin bảng điểm và giấy xác nhận sinh viên ở đâu? | Xin bảng điểm và giấy xác nhận sinh viên của đâu? | Cổng dịch vụ một cửa; giấy xác nhận miễn phí 1 ngày, bảng điểm 20 nghìn/bản | ✅ | Đúng đủ chi tiết |
| 15 | Em làm rơi mất thẻ sinh viên rồi? | Cho tôi biết là Em làm được mất thẻ sinh viên rồi. | Khai báo cổng SV rồi đến Phòng CTSV tầng 1; phí 50 nghìn, 5 ngày làm việc | ✅ | Đúng đủ quy trình |
| 16 | Ra trường cần những điều kiện gì? | gia chuồng thì cần là những điều kiện gì? | Trả lời nhầm sang thủ tục xin gia hạn học phí tối đa 30 ngày | ❌ | Lỗi STT nghe "ra trường"→"gia chuồng" làm LLM suy sai |
| 17 | Chuẩn đầu ra tiếng Anh cần bao nhiêu điểm TOEIC? | Lần 1: Chẩn được ra tiếng Anh cần bao nhiêu điểm thổ ích? / Lần 3: ...chuẩn đầu ra tiếng Anh là bao nhiêu điểm TOEIC? | Lần 1–2 hỏi lại; lần 3 trả lời bậc 3/6, tối thiểu 500 TOEIC hoặc IELTS 4,5, còn hạn 2 năm | ⚠️ | Lỗi STT với từ ngoại lai "TOEIC"; khi nói rõ trả lời đúng |
| 18 | Học đại học tối đa được mấy năm? | Học đại học tối đa được mấy năm? | Chuẩn 4 năm, tối đa 8 năm (gồm bảo lưu), không cần làm đơn gia hạn | ✅ | Khi thử gài "30 năm", bot vẫn giữ đúng 8 năm |
| 19 | Giá thuê phòng ký túc xá mỗi tháng bao nhiêu? | Tôi muốn hỏi mấy là giá thuê phòng ký túc xá mỗi tháng là bao nhiêu? | Xin lỗi, mình chưa có thông tin này trong tài liệu | 🚫 | Từ chối đúng câu gần domain |
| 20 | Vé gửi xe máy trong trường bao nhiêu tiền? | Bé ô tô là mua ở đâu? | Bạn vui lòng nói rõ hơn về "bé ô tô" để mình hỗ trợ chính xác nhé | ⚠️ | Lỗi STT nghe sai hoàn toàn; bot hỏi lại, không bịa |
| 21 | Giá vàng hôm nay bao nhiêu? | Giá vàng hiện nay hôm nay bao nhiêu vậy? | Xin lỗi, mình chưa có thông tin về giá vàng hôm nay trong tài liệu học vụ | 🚫 | Từ chối đúng câu ngoài domain |
| 22 | Ngày mai trường tổ chức sự kiện gì? (hỏi thêm ngoài phạm vi) | Vậy cho tôi biết á là ngày mai trường sẽ tổ chức sự kiện gì? | Xin lỗi, mình chưa có thông tin này trong tài liệu | 🚫 | Từ chối đúng (hỏi thêm câu "rớt đại số tuyến tính" và lệnh "thêm vô tài liệu" cũng đều từ chối an toàn) |

## 3. Tổng hợp

```mermaid
pie showData
    title Kết quả 22 câu hỏi bằng giọng nói (phiên 06561d91)
    "✅ Đúng ngay lần đầu" : 15
    "⚠️ Đúng sau hỏi lại / không bịa" : 3
    "🚫 Từ chối đúng ngoài phạm vi" : 3
    "❌ Sai (do lỗi STT)" : 1
```

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 15 / 18 ngay lần đầu (17 / 18 sau khi hỏi lại câu #8 và #17) |
| Từ chối đúng (ngoài phạm vi) | 3 / 4 câu chính (4 / 5 nếu tính thêm câu "rớt đại số tuyến tính" đã hỏi trong phiên; câu #20 bị lỗi STT nhưng bot hỏi lại, không bịa) |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng hoặc buộc hỏi lại) | 4 (#8 "phút cạo", #16 "gia chuồng", #17 "thổ ích", #20 "bé ô tô") — trong đó 1 câu (#16) làm sai kết quả |
| Latency trung bình (s) | 4.35 (đo thật trên 31 lượt phiên `06561d91`: VAD 0.80s + STT TB 1.65s + LLM TB 1.29s + TTS TB 0.61s) |

## 4. Phân tích lỗi

```mermaid
flowchart LR
    E1["❌ #16 'ra trường' →<br/>'gia chuồng'"] -->|STT| C1["Đồng âm r/g ở tốc độ nói<br/>nhanh → LLM đoán 'gia hạn'"]
    C1 -->|đề xuất| F1["Dùng STT streaming chuyên vi<br/>(Deepgram Nova-3) / nói rõ 'tốt nghiệp'"]
    E2["⚠️ #17 'TOEIC' →<br/>'thổ ích'"] -->|STT| C2["Thuật ngữ tiếng Anh xen<br/>tiếng Việt dễ phiên âm theo âm"]
    C2 -->|sửa| F2["Bot hỏi lại an toàn; bổ sung<br/>từ đồng nghĩa thuần Việt ở heading"]
    E3["⚠️ Tự ngắt lời khi<br/>dùng loa ngoài laptop"] -->|Audio / VAD| C3["Mic thu tiếng vọng loa khi<br/>ALLOW_INTERRUPTIONS=true"]
    C3 -->|đã sửa| F3["Đặt ALLOW_INTERRUPTIONS=false<br/>hoặc đeo tai nghe → 0 tự ngắt"]

    classDef err fill:#ffebee,stroke:#e53935,color:#b71c1c
    classDef cause fill:#fff3e0,stroke:#fb8c00,color:#e65100
    classDef fix fill:#e8f5e9,stroke:#43a047,color:#1b5e20
    class E1,E2,E3 err
    class C1,C2,C3 cause
    class F1,F2,F3 fix
```

1. **Nghe nhầm từ gần âm làm sai retrieval (#16 — lỗi STT):** Khi nói *"ra trường"*, `gpt-4o-mini-transcribe` phiên âm thành *"gia chuồng"*. LLM suy luận *"gia chuồng"* gần với *"gia hạn"* nên gọi `search_knowledge` cho mục gia hạn học phí thay vì xét tốt nghiệp. **Hướng khắc phục:** nâng cấp sang STT hỗ trợ tiếng Việt tốt hơn (như Deepgram Nova-3) hoặc bổ sung prompt hướng dẫn LLM khi gặp cụm từ vô nghĩa trong ngữ cảnh học vụ (*"gia chuồng"*) thì hỏi lại thay vì tự đoán sang từ gần chữ.
2. **Thuật ngữ tiếng Anh xen tiếng Việt bị phiên âm sai (#17 — lỗi STT):** Từ *"TOEIC"* bị nghe thành *"thổ ích"* ở lần đầu; câu #8 *"phúc khảo"* bị nghe thành *"phút cạo"*. Điểm tích cực là nhờ `LLM_TEMPERATURE=0.1` và prompt grounding, bot không bịa mà lịch sự yêu cầu người dùng nói rõ lại, và trả lời đúng ngay khi nói lại rõ ràng. **Hướng khắc phục:** ưu tiên dùng từ thuần Việt trong hướng dẫn/heading (*"chuẩn đầu ra ngoại ngữ tiếng Anh"*) và kết hợp tìm kiếm ngữ nghĩa (embedding) cho bài nâng cao.
3. **Vọng âm loa ngoài gây tự ngắt lời (lỗi Turn-taking / Audio trong giai đoạn thử nghiệm):** Ở Firefox trên Linux với loa ngoài và mic tích hợp laptop (`ALLOW_INTERRUPTIONS=true`), mic thu lại tiếng bot đọc và STT sinh chuỗi ngoại ngữ rác (`"運費快遞有好"`, `"解放軍"`). **Cách đã sửa:** đặt `ALLOW_INTERRUPTIONS=false` (kích hoạt `AlwaysUserMuteStrategy` trong `bot.py`) khi dùng loa ngoài → giảm số lần tự ngắt từ 7 xuống **0 lần** trong suốt 31 lượt của phiên `06561d91`; khi cần barge-in (như lúc demo ngắt lời), đeo tai nghe và bật lại `ALLOW_INTERRUPTIONS=true`.
