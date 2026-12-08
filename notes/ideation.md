# Track Selection & Ideation

## 1. So sánh nhanh 3 Track

| Track | Quỹ giải | Trọng tâm chấm điểm lớn nhất | Ghi chú chiến lược (Solo + Versatile Techstack) |
|---|---|---|---|
| **Track 1: Build a Subnet** *(ĐÃ CHỌN)* | **$11,000** (`$7k / $2k / $1k` + 10x `$100` + Bitstarter slot) | Incentive mechanism design (**30%**) + Technical execution trên testnet (**25%**) | EV cao nhất (**3.7×** quỹ Track 2/3, 13 suất giải). Chọn bài toán **CPU-deterministic** (không cần GPU) + kèm Web Dashboard live để tạo lợi thế vượt trội. |
| **Track 2: Developer Tools & Infrastructure** | **$3,000** (`$1.5k / $1k` + 5x `$100`) | Practical utility (**25%**) + Technical execution (**25%**) + DX (**15%**) + Interop (**15%**) | Phương án ít ops nhất nhưng trần giải thấp hơn nhiều (`$1.5k`). |
| **Track 3: Build with Bittensor Subnets** | **$3,000** (`$1.5k / $1k` + 5x `$100`) | Product relevance (**20%**) + Effective subnet use (**20%**) + Bonus đa subnet (**+10 pts**) | Trần giải thấp, đông đối thủ AI wrapper, rủi ro phụ thuộc 4–5 API bên ngoài. |

---

## 2. Quyết định đã chốt

- **Track đã chọn:** **Track 1 — Build a Subnet**
- **Tên dự án:** **GasForge**
- **Định vị:** Decentralized EVM Gas Optimization & Verification Subnet (tối ưu hợp đồng Solidity/EVM để giảm gas thực tế, kiểm chứng tương đương hành vi & đo gas 100% deterministic bằng sandbox Foundry trên CPU).
- **Khác biệt rõ ràng với hệ sinh thái hiện có:**
  - Không trùng với **Bitsec (SN60)** (Bitsec tìm lỗ hổng bảo mật; GasForge tối ưu hiệu năng gas có kiểm chứng tương đương hành vi — hai bài toán bổ trợ trực tiếp cho nhau).
  - Phục vụ trực tiếp cả hệ Ethereum/L2 lẫn **Subtensor EVM** của chính Bittensor.
- **Tài liệu đề xuất chi tiết:** [`PROPOSAL.md`](../PROPOSAL.md)

---

## 3. Rủi ro cần kiểm soát sớm

1. **Testnet TAO & `NetUID`:** Faucet tự động của Bittensor Testnet thường bị tắt → cần vào [Telegram BTC](https://t.me/+duYu3Ym-dNIwMzFl) và Bittensor Discord xin Testnet TAO ngay tuần này, không đợi đến sát deadline.
2. **Chất lượng Incentive Mechanism (30% điểm):** Bắt buộc triển khai thực tế đủ 4 lớp phòng thủ đã thiết kế trong `PROPOSAL.md`:
   - 3-Layer Foundry Gate (ABI lock + Hidden Invariants + Differential Fuzzing)
   - AST Mutation Challenge Generator (chống học tủ/cache)
   - Canonical Bytecode Deduplication + Convex Pareto Score (chống copycat & Sybil)
   - Commit-Reveal Weights CR3 (chống weight-copying)
3. **Điểm cộng demo (Technical Execution 25%):** Ngoài subnet chạy live trên Testnet, xây thêm Web Dashboard live đọc metagraph & gas-reduction logs giúp giám khảo thấy ngay giá trị trong video demo.
