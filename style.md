---
type: style-guide
version: 1.0
tags: [#meta, #obsidian, #conventions]
---

# Style Guide — Obsidian Learning Vault

## YAML Frontmatter (bắt buộc cho mọi note)

```yaml
---
type: <concept|daily|research|plan|project|reference>
date: YYYY-MM-DD
phase: <1|2|3|4|5>          # Phase học tập
topic: <tên chủ đề>
status: <draft|review|done>
tags: [#tag1, #tag2]
related: [[note-A]], [[note-B]]
source: <URL hoặc tên sách>  # nếu có
---
```

## Taxonomy of Tags

### By Domain
- `#python` `#ml` `#ai` `#statistics` `#data`
- `#quality-engineering` `#manufacturing` `#spc` `#fmea`
- `#mlops` `#deployment` `#monitoring`

### By Note Type
- `#concept` — khái niệm cốt lõi
- `#how-to` — hướng dẫn thực hành
- `#case-study` — ví dụ thực tế
- `#question` — câu hỏi chưa giải đáp
- `#quiz-result` — kết quả kiểm tra

### By Status
- `#wip` — đang viết
- `#review` — cần xem lại
- `#evergreen` — note chín muồi, không cần sửa nhiều

## Templates

### Template: Concept Note

```markdown
---
type: concept
date: YYYY-MM-DD
phase: N
topic: Tên khái niệm
status: draft
tags: [#concept, #domain-tag]
related: [[]]
source:
---

# Tên khái niệm

## Định nghĩa (1-2 câu)

## Tại sao quan trọng với AI QE?

## Cơ chế hoạt động

## Ví dụ trong manufacturing/quality

## Liên kết với kiến thức cũ

[[concept-A]] → giải thích kết nối

## Câu hỏi mở
- ?

## Code ví dụ (nếu có)

```python
# minimal example
```
```

---

### Template: Daily Learning Log

```markdown
---
type: daily
date: YYYY-MM-DD
phase: N
status: done
tags: [#daily, #log]
---

# Daily Log — YYYY-MM-DD

## Mục tiêu hôm nay
- [ ] 

## Đã làm được
- 

## Khái niệm mới học
- [[concept-name]]: tóm tắt 1 câu

## Điều còn chưa hiểu
- 

## Kế hoạch ngày mai
- 

## Thời gian học: __ phút
```

---

### Template: Research Note

```markdown
---
type: research
date: YYYY-MM-DD
phase: N
topic:
status: draft
tags: [#research]
source:
---

# Research: [Tên chủ đề]

## Câu hỏi nghiên cứu

## Tóm tắt (TL;DR)

## Chi tiết

### Phần 1

### Phần 2

## Ứng dụng thực tế cho Tripod/Manufacturing

## Kết luận & Next steps

## Tài liệu tham khảo
```

---

### Template: Study Plan (Weekly)

```markdown
---
type: plan
date: YYYY-MM-DD
phase: N
status: active
tags: [#plan, #weekly]
---

# Kế hoạch tuần [N] — Phase [P]

## Mục tiêu tuần
- 

## Lịch học

| Ngày | Chủ đề | Tài nguyên | Thời gian | Done? |
|------|--------|------------|-----------|-------|
| T2   |        |            | 45 min    | [ ]   |
| T3   |        |            | 45 min    | [ ]   |
| T4   |        |            | 45 min    | [ ]   |
| T5   |        |            | 45 min    | [ ]   |
| T6   |        |            | 45 min    | [ ]   |
| T7   | Review + Quiz |       | 60 min    | [ ]   |

## Output kỳ vọng
- [ ] Note về [[concept-A]]
- [ ] Code example chạy được

## Retrospective (điền cuối tuần)

**Hoàn thành**: %  
**Vướng mắc**:  
**Điều chỉnh tuần sau**:  
```

## Quy tắc đặt tên file

```
concept-[tên-kebab-case].md        → concept-supervised-learning.md
daily-YYYY-MM-DD.md                → daily-2026-06-10.md
research-[chủ đề].md               → research-ai-defect-detection.md
plan-phase[N]-week[N].md           → plan-phase1-week01.md
project-[tên].md                   → project-spc-automation.md
```

## Callout Obsidian hay dùng

```markdown
> [!NOTE] Ghi chú thông thường
> [!TIP] Mẹo hay, shortcut
> [!WARNING] Cẩn thận, lỗi thường gặp
> [!IMPORTANT] Quan trọng, không bỏ qua
> [!EXAMPLE] Ví dụ minh họa
> [!QUESTION] Câu hỏi cần trả lời
> [!SUCCESS] Đã hiểu / Đã làm được
```

## Quy ước Wikilinks

```markdown
[[concept-name]]                    # link đơn giản
[[concept-name|tên hiển thị]]       # link với alias
[[daily-2026-06-10#Section]]        # link đến section
```

## Code blocks

Luôn chỉ định ngôn ngữ:
```python   # Python code
```bash     # Terminal commands  
```yaml     # Config files
```json     # Data samples
```

## Kích thước note lý tưởng

- **Concept note**: 200–500 từ (atomic — một ý chính)
- **Daily log**: 100–300 từ
- **Research note**: 500–1500 từ
- **Plan**: theo cấu trúc template, không giới hạn
