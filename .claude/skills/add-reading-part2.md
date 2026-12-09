# Skill: Thêm đề Reading Part 2

Skill này dùng khi user paste JSON data từ hệ thống thi (attempt data + solution data) và muốn thêm vào Reading Part 2 (dạng sắp xếp câu).

## Input yêu cầu

User sẽ paste 2 JSON blocks:
1. **Attempt data** — chứa `title`, `givenText` (câu cho sẵn), `items[]` (5 câu cần sắp xếp + vị trí)
2. **Solution data** — chứa `correctAnswer` và `explanation` cho từng item

## Quy trình thực hiện

### Bước 1: Kiểm tra trùng lặp

Đọc file `aptisUI/public/data/exams/reading-part2.json` và kiểm tra:
- So sánh `title` với `data.title` hoặc `data.questions.questionTitle` của các entry hiện có
- Nếu title giống hoặc gần giống, **THÔNG BÁO cho user** và hỏi có muốn tiếp tục không
- Nếu nội dung câu giống nhau (cùng chủ đề, cùng key phrases), cũng thông báo

### Bước 2: Trích xuất dữ liệu từ JSON paste

Từ **Attempt data**, lấy:
- `title` → dùng làm `data.title` và `questionTitle`
- `givenText` → dùng làm `exampleSentence`
- `items[].prompt` → 5 câu cần sắp xếp
- `items[].answerText` → vị trí đúng (giá trị 2-6, cần trừ 1 để thành 1-5)

Từ **Solution data**, lấy:
- `items[].explanation` → dùng để viết suggestion HTML (giải thích tiếng Việt)
- `items[].correctAnswer` → xác nhận lại vị trí đúng

**Xác định thứ tự đúng:**
Sắp xếp 5 câu theo `answerText` (hoặc `correctAnswer`) tăng dần → đó là thứ tự đọc đúng. Câu `givenText` luôn ở vị trí đầu (trước câu 1).

### Bước 3: Paraphrase (BẮT BUỘC)

Part 2 là dạng **sắp xếp câu**, mỗi câu là MỘT ĐƠN VỊ NGẮN → chỉ có MỘT MỨC paraphrase duy nhất (nhẹ).

**Quy tắc paraphrase:**
- **Từ nối & đại từ: GIỮ NGUYÊN** — `First`, `Next`, `Then`, `After that`, `Finally`, `In addition to`, `This`, `These`, `Such`, `because`, `however`, `also`... Đây là **manh mối sắp xếp**, KHÔNG ĐƯỢC ĐỔI
- **Nội dung câu: para NHẸ** — giữ keyword chính, chỉ đổi 1-2 từ phụ
- **exampleSentence (câu cho sẵn): para NHẸ** — giữ ý rõ ràng, đổi nhẹ 1-2 từ
- **Proper names**: đổi sang tên khác cùng loại (tên người → tên người khác, tên món → tên món khác...)

**Ví dụ ĐÚNG:**
- Gốc: "First, take two fresh apples and cut them into small pieces."
- Para: "First, take two ripe mangoes and slice them into small chunks."
  - `First` → giữ nguyên (từ nối)
  - `apples` → `mangoes` (đổi tên riêng)
  - `cut` → `slice`, `pieces` → `chunks` (para nhẹ)

**Ví dụ SAI:**
- Gốc: "Finally, fill a glass with the juice and serve it."
- Para: "At the end, pour the drink into a cup and present it." ← SAI vì đổi `Finally` thành `At the end`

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
      "content": "<p><span style=\"color: rgb(33, 37, 41);\">Put the sentences below in the right order. The first sentence is done for you.</span></p>",
      "correctAnswer": [1, 2, 3, 4, 5],
      "file": null,
      "answerList": [
        {
          "id": "<random hex>",
          "numberOrder": 3,
          "content": "<câu đã paraphrase>",
          "_id": "<random hex>"
        }
      ],
      "subQuestionAnswerList": [],
      "suggestion": "<HTML suggestion — xem Bước 5>",
      "subQuestion": [],
      "questionType": "READING",
      "isExample": false,
      "questionPart": "TWO",
      "image": null,
      "exampleSentence": "<givenText đã paraphrase>",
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
- `correctAnswer` luôn là `[1, 2, 3, 4, 5]`
- `answerList` có đúng **5 items** (không có distractor như Part 4)
- `answerList[].numberOrder` = `answerText` - 1 (attempt dùng 2-6, entry dùng 1-5)
- `answerList` trong file JSON phải được **XÁO TRỘN** (không theo thứ tự numberOrder) — giống đề thi thật
- `subQuestion` luôn là mảng rỗng `[]`
- `subQuestionAnswerList` luôn là mảng rỗng `[]`
- `exampleSentence` là câu cho sẵn (givenText) đã paraphrase

### Bước 5: Viết Suggestion HTML

Suggestion theo format hiện có trong reading-part2.json (tất cả inline styles, KHÔNG dùng class):

```html
<div style="font-family:inherit;line-height:1.6;">
  <p style="margin:0 0 10px;font-weight:700;color:#116e63;font-size:12.5px;text-transform:uppercase;letter-spacing:.04em;">
    🔢 Thứ tự đúng &amp; giải thích — Topic: [Title]
  </p>
  <p style="margin:0 0 12px;font-size:12px;color:#757F95;font-style:italic;">
    Đọc và dịch từng câu theo đúng thứ tự, chú ý các từ nối/đại từ (this, these, they, because, after, then, nowadays...) — đó chính là manh mối liên kết câu trước với câu sau.
  </p>
  <ol style="margin:0;padding-left:0;list-style:none;">
    <!-- Lặp 5 câu theo thứ tự đúng (numberOrder 1→5) -->
    <li style="margin-bottom:14px;">
      <div style="display:flex;gap:8px;align-items:baseline;">
        <span style="flex-shrink:0;width:20px;height:20px;border-radius:50%;background:#116e63;color:#fff;font-size:11px;font-weight:700;display:inline-flex;align-items:center;justify-content:center;">[N]</span>
        <div style="font-weight:600;color:#19232B;font-size:13.5px;">[Câu tiếng Anh đã paraphrase]</div>
      </div>
      <div style="margin:4px 0 4px 28px;color:#4a5568;font-size:13px;">
        [Dịch tiếng Việt ngắn gọn]
      </div>
      <div style="margin-left:28px;padding:6px 10px;background:#fff8e6;border-radius:8px;font-size:12.5px;color:#7a5b00;">
        → [Giải thích từ nối/đại từ liên kết với câu trước — dựa trên explanation từ solution data]
      </div>
    </li>
  </ol>
</div>
```

**Màu sắc chuẩn (KHÔNG đổi):**
- `#116e63` — teal (header, badge số thứ tự)
- `#19232B` — dark text (câu tiếng Anh)
- `#4a5568` — gray (dịch tiếng Việt)
- `#7a5b00` trên `#fff8e6` — yellow box (giải thích từ nối)
- `#757F95` — gray italic (ghi chú mở đầu)

### Bước 6: Thêm vào cả 2 file

Thêm entry vào **CẢ HAI** file:
1. `aptisUI/public/data/exams/reading-part2.json`
2. `server/scripts/exported_exams/reading-part2.json`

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
[attempt JSON — chứa title, givenText, items]
[solution JSON — chứa correctAnswer, explanation]
thêm đề này vào reading part 2
```

## Checklist cuối cùng

- [ ] Đã kiểm tra trùng lặp với data hiện có
- [ ] Đã paraphrase 5 câu (giữ từ nối, đổi nhẹ nội dung)
- [ ] Đã paraphrase exampleSentence (nhẹ)
- [ ] Đã paraphrase title (nhẹ)
- [ ] `answerList` có đúng 5 items, numberOrder đúng (1-5), được xáo trộn
- [ ] `correctAnswer` là `[1, 2, 3, 4, 5]`
- [ ] Đã viết suggestion HTML đầy đủ (5 câu theo thứ tự + dịch + giải thích từ nối)
- [ ] Đã thêm vào cả 2 file JSON
- [ ] Đã validate JSON cả 2 file
- [ ] _id và các id khác là random hex 24 ký tự, KHÔNG trùng với entry nào khác
