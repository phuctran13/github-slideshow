# CLAUDE.md — AI Quality Engineer Learning Hub

## Mục đích dự án

Repository này là **học tập cá nhân** của một DQE tại nhà máy Tripod, đang xây dựng lộ trình trở thành **AI Quality Engineer**. Toàn bộ nội dung được thiết kế để đồng bộ với Obsidian vault.

## Bối cảnh người dùng

- **Vai trò hiện tại**: DQE (Design/Data Quality Engineer) — Tripod Factory
- **Mục tiêu**: AI Quality Engineer
- **Nền tảng**: Quality Engineering, kiểm soát chất lượng sản xuất
- **Ngôn ngữ**: Tiếng Việt + English kỹ thuật

## Cấu trúc thư mục

```
github-slideshow/
├── CLAUDE.md           # File này — context cho Claude Code
├── memory.md           # Trạng thái học tập hiện tại, key learnings
├── style.md            # Quy tắc viết, template Obsidian
├── _posts/             # Nội dung slideshow / bài học trình chiếu
├── notes/              # Ghi chú học tập (tạo khi cần)
│   ├── concepts/       # Khái niệm core (AI, ML, QE)
│   ├── daily/          # Daily learning log
│   └── research/       # Nghiên cứu chuyên sâu
└── plans/              # Kế hoạch học tập, roadmap
```

## Hướng dẫn cho Claude

### Khi hỗ trợ học tập
- Giải thích khái niệm kỹ thuật bằng **ví dụ từ môi trường sản xuất/nhà máy** khi có thể
- Ưu tiên liên kết AI/ML với **Quality Engineering workflows** (FMEA, SPC, 8D, PPAP)
- Format output tương thích **Obsidian markdown**: dùng `[[wikilinks]]`, `#tags`, `> callouts`
- Không tạo comment thừa trong code; giữ note súc tích

### Khi tạo/chỉnh sửa note
- Luôn thêm YAML frontmatter theo chuẩn trong `style.md`
- Dùng cấu trúc Zettelkasten: atomic notes, liên kết rõ ràng
- Tags theo taxonomy trong `style.md`

### Khi quiz/grill
- Bắt đầu từ mức **Bloom's Taxonomy: Remember → Understand**
- Tăng dần lên **Apply → Analyze** khi người dùng trả lời đúng
- Đưa feedback kèm ví dụ thực tế từ manufacturing/quality context

### Commit conventions
```
feat(notes): add concept note on [topic]
update(plan): revise week-N learning goals
fix(memory): correct status of [module]
study(daily): log YYYY-MM-DD session
```

## Lộ trình học tập tổng quan

| Phase | Nội dung | Thời gian |
|-------|----------|-----------|
| 1 | Python cơ bản + Data fundamentals | 2 tháng |
| 2 | ML/AI fundamentals (supervised, unsupervised) | 2 tháng |
| 3 | AI for Quality: defect detection, SPC automation | 2 tháng |
| 4 | MLOps, model deployment, monitoring | 2 tháng |
| 5 | AI QE portfolio projects | ongoing |

## Liên kết Obsidian

Vault đồng bộ qua GitHub. Mỗi file `.md` trong repo = 1 note trong Obsidian.
Dùng `[[filename]]` để tạo internal links (Obsidian tự resolve).
