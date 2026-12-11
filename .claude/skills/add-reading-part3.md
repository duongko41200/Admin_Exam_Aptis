# Skill: Thêm đề Reading Part 3

Skill này dùng khi user paste JSON data từ hệ thống thi (attempt data + solution data) và muốn thêm vào Reading Part 3 (dạng ghép ý kiến — opinion matching).

## Input yêu cầu

User sẽ paste 2 JSON blocks:
1. **Attempt data** — chứa `title`, `passages[]` (4 đoạn văn của Person A/B/C/D), `items[]` (7 câu hỏi)
2. **Solution data** — chứa `correctAnswer` và `explanation` cho từng item

## Quy trình thực hiện

### Bước 1: Kiểm tra trùng lặp

Đọc file `aptisUI/public/data/exams/reading-part3.json` và kiểm tra:
- So sánh `title` với `data.title` hoặc `data.questions.questionTitle` của các entry hiện có
- Nếu title giống hoặc gần giống, **THÔNG BÁO cho user** và hỏi có muốn tiếp tục không
- Nếu nội dung passages giống nhau (cùng chủ đề, cùng key phrases), cũng thông báo

### Bước 2: Trích xuất dữ liệu từ JSON paste

Từ **Attempt data**, lấy:
- `title` → dùng làm `data.title` và `questionTitle`
- `passages[]` → 4 đoạn văn, mỗi đoạn có `text` và `label` (Person A/B/C/D)
- `items[].prompt` → 7 câu hỏi dạng "Who [does X]?"
- `items[].options` → luôn là Person A, Person B, Person C, Person D

Từ **Solution data**, lấy:
- `items[].correctAnswer` → đáp án đúng (Person A/B/C/D) cho từng câu hỏi
- `items[].explanation` → giải thích vì sao đáp án đó đúng
- `items[].distractorRationale` → giải thích vì sao đáp án khác sai (nếu có)

### Bước 3: Paraphrase (BẮT BUỘC)

Part 3 là dạng **ghép ý kiến** — 4 người viết đoạn văn, 7 câu hỏi "Who...?" → Cần paraphrase CẢ đoạn văn VÀ câu hỏi.

**Paraphrase đoạn văn (passages):**
- **Ý CHÍNH (câu chứa thông tin trả lời câu hỏi):** para NHẸ — giữ keyword chính, đổi 1-2 từ phụ. Đây là manh mối để ghép với câu hỏi, KHÔNG ĐƯỢC đổi quá nhiều
  - Ví dụ: "I never use public transport because I live in a rural area" → "I never take public transport since I reside in a countryside area" (giữ "never", "public transport")
- **Ý PHỤ (chi tiết bổ sung, ví dụ minh họa):** para THOẢI MÁI hơn — đổi cấu trúc câu, dùng từ đồng nghĩa, thêm/bớt chi tiết
- Giữ nguyên label: Person A, Person B, Person C, Person D (KHÔNG đổi)
- Nếu có tên riêng (người, địa điểm, phương tiện cụ thể): **đổi sang tên khác** cùng loại
- KHÔNG thay đổi số đoạn (luôn 4 đoạn) và KHÔNG thay đổi ý chính từng đoạn
- KHÔNG hoán đổi nội dung giữa các Person

**Paraphrase câu hỏi (7 items):**
- Giữ cấu trúc "Who [does X]?" — KHÔNG đổi "Who" ở đầu
- Para NHẸ phần nội dung câu hỏi — giữ keyword chính, đổi 1-2 từ phụ
- Ví dụ ĐÚNG: "Who never uses public transport?" → "Who never travels by public transport?"
- Ví dụ ĐÚNG: "Who uses a variety of forms of public transport?" → "Who takes several different types of public transport?"
- Ví dụ SAI: "Who never uses public transport?" → "Who avoids all forms of transit?" (đổi quá nhiều, mất keyword "public transport")
- `correctAnswer` KHÔNG đổi (vẫn là Person A/B/C/D gốc)

**Title: KHÔNG paraphrase** — giữ nguyên title gốc từ attempt data

### Bước 4: Tạo entry JSON

Cấu trúc entry:
```json
{
  "_id": "<random 24-char hex>",
  "data": {
    "title": "<title đã paraphrase>",
    "timeToDo": 35,
    "questions": {
      "id": "<random 24-char hex>",
      "questionTitle": "<title đã paraphrase>",
      "content": "<HTML 4 đoạn văn đã paraphrase — xem format bên dưới>",
      "correctAnswer": "",
      "file": null,
      "answerList": [
        {
          "id": "<random hex>",
          "numberOrder": null,
          "content": "Person A",
          "_id": "<random hex>"
        },
        {
          "id": "<random hex>",
          "numberOrder": null,
          "content": "Person B",
          "_id": "<random hex>"
        },
        {
          "id": "<random hex>",
          "numberOrder": null,
          "content": "Person C",
          "_id": "<random hex>"
        },
        {
          "id": "<random hex>",
          "numberOrder": null,
          "content": "Person D",
          "_id": "<random hex>"
        }
      ],
      "subQuestionAnswerList": [],
      "suggestion": "<HTML suggestion — xem Bước 5>",
      "subQuestion": [
        {
          "content": "<câu hỏi đã paraphrase>",
          "correctAnswer": "<Person X>",
          "file": null,
          "answerList": null,
          "image": null,
          "suggestion": null,
          "_id": "<random hex>"
        }
        // ... 7 items
      ],
      "questionType": "READING",
      "isExample": false,
      "questionPart": "THREE",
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

**Format HTML cho `content` (4 đoạn văn):**
```html
<p class="ql-align-justify">Person A:</p><p class="ql-align-justify">[Đoạn văn Person A đã paraphrase]</p><p class="ql-align-justify"><br></p><p class="ql-align-justify">Person B:</p><p class="ql-align-justify">[Đoạn văn Person B đã paraphrase]</p><p class="ql-align-justify"><br></p><p class="ql-align-justify">Person C:</p><p class="ql-align-justify">[Đoạn văn Person C đã paraphrase]</p><p class="ql-align-justify"><br></p><p class="ql-align-justify">Person D:</p><p class="ql-align-justify">[Đoạn văn Person D đã paraphrase]</p>
```

Lưu ý: Mỗi label "Person X:" là một thẻ `<p>` riêng, nội dung đoạn văn là thẻ `<p>` tiếp theo. Giữa các Person có `<p class="ql-align-justify"><br></p>` ngăn cách.

**Lưu ý quan trọng:**
- `correctAnswer` ở top level luôn là `""` (chuỗi rỗng)
- `answerList` luôn có đúng **4 items**: Person A, Person B, Person C, Person D — tất cả `numberOrder: null`
- `subQuestion` có đúng **7 items** — mỗi item có `content` (câu hỏi) và `correctAnswer` (Person X)
- `exampleSentence` luôn là `null`
- `subQuestionAnswerList` luôn là mảng rỗng `[]`
- Một Person có thể là đáp án đúng cho NHIỀU câu hỏi (ví dụ Person C đúng cho cả câu 2 và câu 5)

### Bước 5: Viết Suggestion HTML

Suggestion gồm 2 phần chính: **Dịch đoạn văn** + **Phân tích từng câu hỏi**

```html
<div style="font-family:inherit;line-height:1.65;">
  <!-- PHẦN 1: Dịch đoạn văn -->
  <div style="background:#f0f9f8;border-left:3px solid #116e63;border-radius:8px;padding:14px 16px;margin-bottom:16px;">
    <p style="margin:0 0 10px;font-weight:700;color:#116e63;font-size:12.5px;text-transform:uppercase;letter-spacing:.04em;">
      📖 Dịch đoạn văn — [Title]
    </p>
    <!-- Lặp 4 person -->
    <p style="margin:0 0 8px;">
      <strong style="color:#19232B;">A:</strong> [Dịch đoạn văn Person A sang tiếng Việt, tự nhiên, dễ hiểu]
    </p>
    <p style="margin:0 0 8px;">
      <strong style="color:#19232B;">B:</strong> [Dịch đoạn văn Person B]
    </p>
    <p style="margin:0 0 8px;">
      <strong style="color:#19232B;">C:</strong> [Dịch đoạn văn Person C]
    </p>
    <p style="margin:0 0 8px;">
      <strong style="color:#19232B;">D:</strong> [Dịch đoạn văn Person D]
    </p>
  </div>

  <!-- PHẦN 2: Phân tích từng câu hỏi -->
  <div>
    <p style="margin:0 0 10px;font-weight:700;color:#116e63;font-size:12.5px;text-transform:uppercase;letter-spacing:.04em;">
      🔍 Phân tích từng câu hỏi
    </p>
    <ol style="margin:0;padding-left:20px;">
      <!-- Lặp 7 câu hỏi -->
      <li style="margin-bottom:14px;">
        <div style="font-weight:600;color:#19232B;">
          [N]. [Dịch câu hỏi sang tiếng Việt]
        </div>
        <div style="margin:6px 0;padding:8px 12px;background:#fff8e6;border-radius:8px;font-style:italic;color:#7a5b00;font-size:13px;">
          "[Trích dẫn câu/cụm từ quan trọng từ đoạn văn ĐÃ PARAPHRASE — bằng tiếng Anh]"
        </div>
        <div style="font-size:13px;color:#4a5568;">
          → Đáp án: <strong style="color:#116e63;">Person [X]</strong> — [Giải thích ngắn gọn bằng tiếng Việt vì sao Person này đúng]
        </div>
      </li>
    </ol>
  </div>
</div>
```

**Màu sắc chuẩn (KHÔNG đổi):**
- `#116e63` — teal (headers, person label đáp án)
- `#19232B` — dark text (person label dịch, câu hỏi)
- `#4a5568` — gray (giải thích tiếng Việt)
- `#7a5b00` trên `#fff8e6` — yellow box (trích dẫn tiếng Anh)
- `#757F95` — gray italic (ghi chú nếu có)
- `#f0f9f8` với border `#116e63` — teal container (dịch đoạn văn)

### Bước 6: Thêm vào cả 2 file

Thêm entry vào **CẢ HAI** file:
1. `aptisUI/public/data/exams/reading-part3.json`
2. `server/scripts/exported_exams/reading-part3.json`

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
[attempt JSON — chứa title, passages, items]
[solution JSON — chứa correctAnswer, explanation]
thêm đề này vào reading part 3
```

## Checklist cuối cùng

- [ ] Đã kiểm tra trùng lặp với data hiện có
- [ ] Đã paraphrase 4 đoạn văn (giữ ý chính nhẹ, ý phụ thoải mái hơn, giữ label Person A-D)
- [ ] Đã paraphrase 7 câu hỏi (giữ "Who...", đổi nhẹ nội dung, giữ keyword)
- [ ] Title giữ nguyên gốc (KHÔNG paraphrase)
- [ ] `answerList` có đúng 4 items (Person A-D), tất cả `numberOrder: null`
- [ ] `subQuestion` có đúng 7 items, mỗi item có `content` (câu hỏi) và `correctAnswer` (Person X)
- [ ] `correctAnswer` ở top level là `""` (chuỗi rỗng)
- [ ] `exampleSentence` là `null`
- [ ] Đã viết suggestion HTML đầy đủ (dịch 4 đoạn văn + phân tích 7 câu hỏi với trích dẫn + giải thích)
- [ ] Đã thêm vào cả 2 file JSON
- [ ] Đã validate JSON cả 2 file
- [ ] _id và các id khác là random hex 24 ký tự, KHÔNG trùng với entry nào khác
