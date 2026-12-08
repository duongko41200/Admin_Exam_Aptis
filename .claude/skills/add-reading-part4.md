# Skill: Thêm đề Reading Part 4

Skill này dùng khi user paste JSON data từ hệ thống thi (attempt data + solution data) và muốn thêm vào Reading Part 4.

## Input yêu cầu

User sẽ paste 2 JSON blocks:
1. **Attempt data** — chứa passages (trong `data.questions.content`), answerList, subQuestion
2. **Solution data** — chứa `correctAnswer` cho từng subQuestion

## Quy trình thực hiện

### Bước 1: Kiểm tra trùng lặp

Đọc file `aptisUI/public/data/exams/reading-part4.json` và kiểm tra:
- So sánh `data.title` hoặc `data.questions.questionTitle` với các entry hiện có
- Nếu title giống hoặc gần giống (ví dụ chỉ khác version number), **THÔNG BÁO cho user** và hỏi có muốn tiếp tục không
- Nếu nội dung passages giống nhau (cùng chủ đề, cùng key phrases), cũng thông báo

### Bước 2: Trích xuất dữ liệu từ JSON paste

Từ **Attempt data**, lấy:
- `data.questions.questionTitle` → dùng làm `title` và `questionTitle`
- `data.questions.content` → HTML chứa 7 đoạn văn (passages)
- `data.questions.answerList[]` → danh sách 8 tiêu đề (7 đúng + 1 nhiễu)
- `data.questions.subQuestion[]` → 7 sub-questions (mỗi cái ứng 1 đoạn)

Từ **Solution data**, lấy:
- `correctAnswer` cho từng subQuestion → xác định đoạn nào khớp tiêu đề nào

### Bước 3: Paraphrase (BẮT BUỘC)

**Paraphrase đoạn văn (passages):**
- **Ý CHÍNH (câu liên quan trực tiếp đến heading):** para NHẸ — giữ nguyên từ khóa chính (keyword), đổi 1-2 từ phụ xung quanh. Người học nắm keyword là làm được bài
  - Ví dụ: "More people today choose to live in hotels because this can cost less" → "A growing number of people today choose to live in hotels as this can cost less" (giữ "choose", "cost less", đổi "More people"→"A growing number", "because"→"as")
- **Ý PHỤ (chi tiết bổ sung, ví dụ minh họa):** para THOẢI MÁI hơn — đổi cấu trúc câu, dùng từ đồng nghĩa, thêm/bớt chi tiết. Người học không hiểu ý phụ cũng không sao
- Giữ nguyên các từ khóa chính (key terms) — đặc biệt các từ liên quan trực tiếp đến tiêu đề
- Nếu có tên riêng (người, địa điểm, tổ chức): **đổi sang tên khác** nhưng giữ cùng loại
- KHÔNG thay đổi số đoạn (luôn 7 đoạn)
- KHÔNG thay đổi ý chính của từng đoạn

**Paraphrase đáp án (answerList headings):**
- PHẢI GIỮ NGUYÊN từ khóa chính (keyword) — người học key keyword phải vẫn khoanh đúng được
- Chỉ đổi 1-2 từ PHỤ, đảo nhẹ cấu trúc, KHÔNG đổi từ chính
- Ví dụ ĐÚNG: "The Price of Convenience is High" → "The High Price of Convenience" (giữ price, convenience)
- Ví dụ ĐÚNG: "Competitive Business" → "A Competitive Market" (giữ competitive)
- Ví dụ SAI: "A Financially Viable Solution" → "An Economically Smart Choice" (đổi hết từ chính → quá khác)
- Đáp án nhiễu (distractor) cũng paraphrase nhẹ tương tự

### Bước 4: Tạo entry JSON

Cấu trúc entry:
```json
{
  "_id": "<random 24-char hex>",
  "data": {
    "title": "<questionTitle đã paraphrase>",
    "timeToDo": 35,
    "questions": {
      "id": "<random 24-char hex>",
      "questionTitle": "<title>",
      "content": "<HTML 7 đoạn văn đã paraphrase>",
      "correctAnswer": "",
      "file": null,
      "answerList": [
        {
          "id": "<random hex>",
          "numberOrder": null,
          "content": "<heading đã paraphrase>",
          "_id": "<random hex>"
        }
        // ... 8 items (7 đúng + 1 nhiễu)
      ],
      "subQuestionAnswerList": [],
      "suggestion": "<HTML suggestion — xem Bước 5>",
      "subQuestion": [
        {
          "content": "aptis tien phong",
          "correctAnswer": "<heading ĐÃ PARAPHRASE tương ứng>",
          "file": null,
          "answerList": null,
          "image": null,
          "suggestion": null,
          "_id": "<random hex>"
        }
        // ... 7 items, mỗi item ứng 1 đoạn
      ],
      "questionType": "READING",
      "isExample": false,
      "questionPart": "FOUR",
      "image": null,
      "exampleSentence": null,
      "_id": "<random hex>"
    },
    "skill": "READING",
    "description": null,
    "id": "<random hex>"
  },
  "createdAt": "<ISO datetime hiện tại>",
  "updatedAt": "<ISO datetime hiện tại>",
  "__v": 0
}
```

**Lưu ý quan trọng:**
- `subQuestion[i].correctAnswer` phải là heading ĐÃ PARAPHRASE (khớp với `answerList[].content`), KHÔNG dùng heading gốc
- Thứ tự `answerList` không cần giống thứ tự đoạn văn
- Item cuối answerList luôn là distractor (đáp án nhiễu), content = "đáp án nhiễu" hoặc một heading không khớp đoạn nào

### Bước 5: Viết Suggestion HTML

Suggestion phải theo format sau (tất cả inline styles, KHÔNG dùng class):

```html
<p>
  <strong style="color: rgb(33, 37, 41);">Nhớ theo đoạn văn:</strong>
  <span style="color: rgb(33, 37, 41);">&nbsp;</span>
  [Tóm tắt câu chuyện bằng tiếng Việt, chèn keyword in đậm bằng tag <strong>]
</p>
<p>
  <strong>Mẹo nhớ Keyword:</strong>&nbsp;
  [keyword1] → [keyword2] → ... → [keyword7].
</p>
<div style="font-family:inherit;line-height:1.65;margin-top:18px;border-top:2px dashed #d4d4d4;padding-top:16px;">
  <!-- Ghi chú -->
  <p style="margin:0 0 10px;font-size:12px;color:#757F95;font-style:italic;">
    Ghi chú: đây là dạng bài nối tiêu đề cho từng đoạn văn (matching headings). Tiêu đề đôi khi được diễn đạt khái quát/trừu tượng chứ không phải lúc nào cũng trùng nguyên văn từ khóa trong đoạn — cần đọc hiểu ý chính từng đoạn rồi loại trừ dần.
  </p>

  <!-- Dịch đoạn văn -->
  <div style="background:#f0f9f8;border-left:3px solid #116e63;border-radius:8px;padding:14px 16px;margin-bottom:16px;">
    <p style="margin:0 0 10px;font-weight:700;color:#116e63;font-size:12.5px;text-transform:uppercase;letter-spacing:.04em;">
      📖 Dịch đoạn văn — [Title]
    </p>
    <!-- Lặp 7 đoạn -->
    <p style="margin:0 0 8px;">
      <strong style="color:#19232B;">Đoạn [N]:</strong> [Dịch tiếng Việt ngắn gọn, tự nhiên]
    </p>
  </div>

  <!-- Phân tích ghép tiêu đề -->
  <div>
    <p style="margin:0 0 10px;font-weight:700;color:#116e63;font-size:12.5px;text-transform:uppercase;letter-spacing:.04em;">
      🔍 Phân tích ghép tiêu đề từng đoạn
    </p>
    <ol style="margin:0;padding-left:20px;list-style:none;">
      <!-- Lặp 7 đoạn -->
      <li style="margin-bottom:14px;">
        <div style="font-weight:600;color:#19232B;">
          Đoạn [N] → <span style="color:#116e63;">"[Heading đã paraphrase]"</span>
        </div>
        <div style="margin:6px 0;padding:8px 12px;background:#fff8e6;border-radius:8px;font-style:italic;color:#7a5b00;font-size:13px;">
          "[Trích dẫn câu/cụm từ quan trọng từ đoạn văn ĐÃ PARAPHRASE]"
        </div>
        <div style="font-size:13px;color:#4a5568;">
          [Giải thích tiếng Việt vì sao đoạn này khớp với tiêu đề]
        </div>
      </li>
    </ol>
  </div>
</div>
```

**Màu sắc chuẩn (KHÔNG đổi):**
- `#116e63` — teal (headers, badges, heading text)
- `#19232B` — dark text (đoạn label, heading label)
- `#4a5568` — gray (Vietnamese explanation)
- `#7a5b00` trên `#fff8e6` — yellow box (trích dẫn)
- `#757F95` — gray italic (ghi chú)
- `#f0f9f8` với border `#116e63` — teal container (dịch đoạn văn)

### Bước 6: Thêm vào cả 2 file

Thêm entry vào **CẢ HAI** file:
1. `aptisUI/public/data/exams/reading-part4.json`
2. `server/scripts/exported_exams/reading-part4.json`

Append vào cuối mảng JSON (trước `]` đóng).

### Bước 7: Validate JSON

Chạy:
```bash
python -I -c "import json; json.load(open(r'<filepath>', encoding='utf-8')); print('OK')"
```
cho cả 2 file.

## Ví dụ cách gọi

User paste:
```
[attempt JSON]
[solution JSON]
thêm đề này vào reading part 4
```

## Checklist cuối cùng

- [ ] Đã kiểm tra trùng lặp với data hiện có
- [ ] Đã paraphrase passages (giữ keyword, đổi cấu trúc câu, đổi tên riêng)
- [ ] Đã paraphrase answerList headings (nhẹ, không quá khác)
- [ ] `subQuestion[].correctAnswer` khớp với `answerList[].content` đã paraphrase
- [ ] Đã viết suggestion HTML đầy đủ (mẹo nhớ + dịch + phân tích)
- [ ] Đã thêm vào cả 2 file JSON
- [ ] Đã validate JSON cả 2 file
- [ ] _id và các id khác là random hex 24 ký tự, KHÔNG trùng với entry nào khác
