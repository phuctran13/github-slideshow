---
type: style-guide
version: 2.0
updated: 2026-06-10
tags: [meta, obsidian, conventions]
---

# Style Guide — AI QE Learning Vault

## YAML Frontmatter chuẩn

```yaml
---
type: <concept|daily|research|plan|project|code-note>
date: YYYY-MM-DD
phase: <1|2|3|4|5|6>
topic: tên chủ đề ngắn gọn
domain: <python|statistics|ml|computer-vision|spc|quality-eng>
status: <draft|review|evergreen>
tags: [tag1, tag2]
related: "[[note-a]], [[note-b]]"
source: URL hoặc tên tài liệu
---
```

> [!IMPORTANT] Dataview compatibility
> Dùng `related` là string (không phải list) để Dataview query wikilinks được. Tags không có `#` trong frontmatter.

## Taxonomy of Tags

### Domain
`python` · `statistics` · `ml` · `deep-learning` · `computer-vision`
`spc` · `fmea` · `quality-eng` · `manufacturing` · `mlops`

### Note type
`concept` · `how-to` · `case-study` · `quiz-result` · `code-note`

### Status
`wip` · `review` · `evergreen`

### Phase
`phase-1` · `phase-2` · `phase-3` · `phase-4` · `phase-5` · `phase-6`

---

## Templates

### Template: Concept Note

```markdown
---
type: concept
date: <% tp.date.now("YYYY-MM-DD") %>
phase: 
topic: 
domain: 
status: draft
tags: [concept]
related: ""
source: 
---

# <Tên khái niệm>

## Định nghĩa

*(1–2 câu, plain language)*

## Tại sao quan trọng với AI QE?

## Cơ chế / Cách hoạt động

## Ví dụ thực tế — Tripod / Manufacturing context

> [!EXAMPLE]
> Ví dụ cụ thể với optical lens, dimensional data, hoặc inspection data

## Kết nối với kiến thức cũ

- [[concept-liên-quan]] →

## Code ví dụ tối giản

```python
# sample
```

## Câu hỏi mở

- ?

---
*Bloom check: [ ] Remember [ ] Understand [ ] Apply [ ] Analyze*
```

---

### Template: Daily Learning Log

```markdown
---
type: daily
date: <% tp.date.now("YYYY-MM-DD") %>
phase: 
status: done
tags: [daily]
---

# Daily Log — <% tp.date.now("YYYY-MM-DD") %>

## Mục tiêu hôm nay
- [ ] 

## Đã làm được

## Khái niệm mới → link note
- [[]] — tóm tắt 1 câu

## Điều chưa hiểu / Câu hỏi
-

## Kế hoạch ngày mai
-

**Thời gian học:** ___ phút
```

---

### Template: Research Note

```markdown
---
type: research
date: <% tp.date.now("YYYY-MM-DD") %>
phase: 
topic: 
domain: 
status: draft
tags: [research]
source: 
---

# Research: <Chủ đề>

## Câu hỏi nghiên cứu

## TL;DR (3 bullet points)
-
-
-

## Chi tiết

## Ứng dụng tại Tripod / Manufacturing

## Gaps — điều chưa rõ

## Tài liệu tham khảo
```

---

### Template: Weekly Plan

```markdown
---
type: plan
date: <% tp.date.now("YYYY-MM-DD") %>
phase: 
week: 
status: active
tags: [plan, weekly]
---

# Phase <N> · Tuần <N> — Kế hoạch học tập

**Mục tiêu tuần:** 

| Ngày | Chủ đề | Tài nguyên | Thời gian | Done |
|------|--------|------------|-----------|------|
| T2   |        |            | 45 min    | [ ]  |
| T3   |        |            | 45 min    | [ ]  |
| T4   |        |            | 45 min    | [ ]  |
| T5   |        |            | 45 min    | [ ]  |
| T6   |        |            | 45 min    | [ ]  |
| T7   | Review + quiz |       | 60 min    | [ ]  |

## Output kỳ vọng
- [ ] Note: [[]]
- [ ] Code: 

## Retrospective
**Hoàn thành:** ___%  
**Vướng mắc:**  
**Điều chỉnh tuần sau:**  
```

---

### Template: Code Note

```markdown
---
type: code-note
date: <% tp.date.now("YYYY-MM-DD") %>
phase: 
topic: 
domain: 
status: draft
tags: [code-note]
---

# Code: <Mô tả ngắn>

## Mục đích

## Input / Output

## Code

```python

```

## Giải thích từng phần

## Cách dùng trong manufacturing context

## Cải tiến có thể làm sau
```

---

## Dataview Queries hay dùng

### Xem tất cả concept notes theo phase
````
```dataview
TABLE topic, domain, status
FROM #concept
SORT phase ASC, date DESC
```
````

### Tracking weekly plans
````
```dataview
TABLE week, status
FROM #plan AND #weekly
SORT date DESC
```
````

### Notes cần review
````
```dataview
LIST
FROM ""
WHERE status = "review"
SORT date ASC
```
````

---

## Quy tắc đặt tên file

```
concept-[tên-kebab].md          concept-control-chart.md
daily-YYYY-MM-DD.md             daily-2026-06-10.md
research-[chủ đề].md            research-spc-automation.md
plan-phase[N]-week[NN].md       plan-phase1-week01.md
code-[tên-script].md            code-spc-calculator.md
```

## Callouts

```markdown
> [!NOTE]      thông tin thêm
> [!TIP]       mẹo thực hành
> [!WARNING]   lỗi thường gặp, cạm bẫy
> [!IMPORTANT] không bỏ qua
> [!EXAMPLE]   ví dụ minh họa — ưu tiên Tripod context
> [!QUESTION]  câu hỏi chưa trả lời
> [!SUCCESS]   đã hiểu / đã làm được
```

## Kích thước note lý tưởng

| Loại | Số từ | Ghi chú |
|------|-------|---------|
| Concept | 200–400 | Atomic — một ý chính |
| Daily | 100–250 | Súc tích |
| Research | 400–1200 | Được dài hơn |
| Code note | không giới hạn | Code + giải thích |
| Plan | theo template | — |
