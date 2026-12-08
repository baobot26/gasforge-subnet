# 2026 Bittensor Global Hackathon — GasForge (Track 1)

- **Dự án:** **GasForge** — Decentralized EVM Gas Optimization & Verification Subnet
- **Track đã chọn:** **Track 1 — Build a Subnet** (`$11,000` pool: `$7,000` + Bitstarter Slot / `$2,000` / `$1,000` + 10x `$100` Community)
- **Nền tảng:** HackQuest — https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon
- **Đơn vị tổ chức:** Federation (Opentensor Foundation initiative)
- **Cộng đồng chính thức:** Telegram — https://t.me/+duYu3Ym-dNIwMzFl
- **Liên hệ BTC:** `guhuo.b1wl7ch@gmail.com`

---

## Mốc thời gian quan trọng (UTC+7)

> **Lưu ý gấp:** Mốc **Checkpoint #1 (Project Proposal)** đóng vào **2026-12-09 22:59 (UTC+7)** (23:59 UTC+8).

| Mốc | Thời gian (UTC+7) | Thời gian gốc (UTC+8) | Nơi nộp |
|---|---|---|---|
| **Checkpoint #1: Project Proposal** | `2026-12-09 22:59` | `2026-12-09 23:59` | [Typeform CP#1](https://xsxo494365r.typeform.com/to/xCL8Loac) |
| **Checkpoint #2: Working Prototype** | `2026-12-22 22:59` | `2026-12-22 23:59` | [Typeform CP#2](https://xsxo494365r.typeform.com/to/tUCKuQgw) |
| **Holiday Break** | `2026-12-22 23:00` → `2027-01-03 22:59` | `2026-12-23` → `2027-01-03` | Nghỉ lễ (không bắt buộc deliverable) |
| **Final Submission & Khóa đội hình** | `2027-01-12 22:59` | `2027-01-12 23:59` | [HackQuest](https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon) |
| **Công bố kết quả (dự kiến)** | `2027-01-16 22:59` | `2027-01-16 23:59` | HackQuest |

---

## Cấu trúc thư mục

```text
2026-bittensor-global-hackathon/
├── README.md                              # Tổng quan nhanh, mốc nộp & checklist tiến độ
├── CONTEST.md                             # Toàn bộ thể lệ, 3 tracks, giải thưởng, rubric & tài liệu Bittensor
├── PROPOSAL.md                            # Bản Proposal tiếng Anh chuẩn nộp cho Checkpoint #1 (Doc Link)
├── notes/
│   └── ideation.md                        # Chốt Track 1 (GasForge), lý do chọn & quản trị rủi ro
├── submissions/
│   ├── checkpoint-1-proposal.md           # Các trường copy-paste cho Typeform CP#1
│   ├── checkpoint-2-prototype.md          # Bản nháp + checklist cho Checkpoint #2
│   └── final-submission.md                # Form nộp bài cuối cùng trên HackQuest & checklist deliverables
└── src/                                   # Mã nguồn subnet (validator, miners, Foundry sandbox, dashboard)
```

---

## Checklist tiến độ

- [x] Chốt Track (`Track 1 — Build a Subnet`) & ý tưởng (`GasForge`) trong [notes/ideation.md](./notes/ideation.md)
- [x] Soạn hoàn chỉnh Proposal tiếng Anh tại [PROPOSAL.md](./PROPOSAL.md) & form nháp tại [submissions/checkpoint-1-proposal.md](./submissions/checkpoint-1-proposal.md)
- [ ] Đăng ký tham gia trên [HackQuest](https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon) và vào nhóm [Telegram](https://t.me/+duYu3Ym-dNIwMzFl)
- [ ] Push `PROPOSAL.md` lên GitHub public repo (hoặc Notion/Google Docs) để lấy Doc Link và nộp **Checkpoint #1** qua [Typeform CP#1](https://xsxo494365r.typeform.com/to/xCL8Loac) trước `2026-12-09 22:59 UTC+7`
- [ ] Xin **Testnet TAO** sớm trên Telegram BTC / Bittensor Discord để sẵn sàng đăng ký `NetUID`
- [ ] Xây dựng PoC (`GasOptSynapse`, Foundry Docker sandbox, AST mutator, Pareto anti-copy scorer, miners), deploy Testnet & quay First Draft Video cho **Checkpoint #2** trước `2026-12-22 22:59 UTC+7`
- [ ] Hoàn thiện stress-test chống gaming, Live Telemetry Dashboard, tài liệu, video demo & pitch deck, nộp **Final Submission** kèm `Testnet NetUID` trước `2027-01-12 22:59 UTC+7`
