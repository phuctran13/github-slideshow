# CLAUDE.md — AI Quality Engineer Learning Hub

## Bối cảnh người dùng

| Attribute | Detail |
|-----------|--------|
| Vai trò hiện tại | DQE — Tripod Factory (optical/precision manufacturing) |
| Mục tiêu | AI Quality Engineer |
| Python level | Trung bình — biết pandas/numpy cơ bản, đã viết script nhỏ |
| Thời gian học | 3–5 giờ/tuần (~45 phút/ngày, 5 ngày) |
| Obsidian | Dùng thường xuyên, có Dataview + Templater |
| Ngôn ngữ | Tiếng Việt + English kỹ thuật |

## Mục tiêu AI QE cụ thể (theo thứ tự ưu tiên xây dựng kỹ năng)

1. **SPC / Process automation** — tự động hóa control charts, phát hiện out-of-control sớm
2. **Predictive quality** — dùng ML dự đoán chất lượng từ thông số sản xuất
3. **Defect detection tự động** — Computer Vision kiểm tra lỗi sản phẩm
4. **AI-assisted FMEA / 8D** — AI hỗ trợ phân tích rủi ro, root cause analysis

## Lộ trình học tập (thực tế với 3–5 giờ/tuần)

| Phase | Nội dung | Thời gian | Deliverable |
|-------|----------|-----------|-------------|
| 1 | Python nâng cao + Statistics cho QE | 6 tuần | SPC calculator bằng Python |
| 2 | ML fundamentals (supervised + unsupervised) | 8 tuần | Predictive quality model đơn giản |
| 3 | AI for SPC + Predictive quality | 8 tuần | Dashboard SPC tự động |
| 4 | Computer Vision cho defect detection | 8 tuần | Prototype defect classifier |
| 5 | AI-assisted FMEA/8D + MLOps cơ bản | 8 tuần | End-to-end pipeline |
| 6 | Portfolio projects | ongoing | 2–3 dự án hoàn chỉnh |

> Phase 1 ngắn vì đã có nền Python trung bình. Tập trung vào scipy.stats, pandas cho time-series SPC.

## Cấu trúc thư mục

```
github-slideshow/
├── CLAUDE.md               # Context này
├── memory.md               # Trạng thái học tập hiện tại
├── style.md                # Quy tắc viết, templates
├── notes/
│   ├── concepts/           # Khái niệm core (AI, ML, QE, stats)
│   ├── daily/              # Daily learning log
│   └── research/           # Nghiên cứu chuyên sâu
└── plans/                  # Kế hoạch học tập, roadmap chi tiết
```

## Hướng dẫn cho Claude

### Khi giải thích khái niệm
- Ưu tiên ví dụ từ **optical lens / precision manufacturing** (Tripod context)
- Liên kết ML/AI với quy trình QE đã biết: SPC → anomaly detection, FMEA → risk scoring, 8D → root cause ML
- Không giải thích Python syntax cơ bản (đã biết); tập trung vào patterns và libraries

### Khi tạo code
- Dùng pandas, numpy, matplotlib/seaborn, scikit-learn
- Ưu tiên data từ manufacturing: sensor readings, measurement data, inspection results
- Code phải chạy được standalone, có sample data nếu cần

### Khi tạo/chỉnh sửa note
- YAML frontmatter theo `style.md`
- Compatible với Dataview queries (dùng đúng field names)
- Templater-safe: không dùng syntax conflict với `<% %>`

### Khi quiz/grill
- Bloom's Taxonomy: bắt đầu Understand/Apply (đã qua Remember vì có nền)
- Khi đúng → tăng lên Analyze/Evaluate
- Feedback kèm ví dụ từ Tripod manufacturing context

## Commit conventions

```
feat(notes): add concept note on [topic]
feat(code): add [script/notebook] for [purpose]
update(plan): revise phase-N week-N goals
update(memory): log YYYY-MM-DD session
fix(notes): correct [topic] explanation
```
