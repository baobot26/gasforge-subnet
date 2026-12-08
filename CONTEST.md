# 2026 Bittensor Global Hackathon — Thể lệ & Thông tin chi tiết

> Dữ liệu trích xuất trực tiếp từ trang chính thức: https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon (cập nhật `2026-12-08`, ghi nhận `255` người tham gia / `41` dự án tại thời điểm tạo).

---

## 1. Thông tin chung & Quy định tham gia

- **Host:** Federation (sáng kiến thuộc Opentensor Foundation)
- **Thời gian:** `2026-11-27` – `2027-01-12` (múi giờ gốc BTC: **UTC+8 / Asia/Shanghai**)
- **Hình thức:** Online toàn cầu (`MODE: ONLINE`), nộp video demo + repo (async)
- **Điều kiện tham gia:** Cá nhân hoặc nhóm **1–5 thành viên**, từ **18 tuổi** trở lên (tuân thủ luật địa phương và danh sách cấm vận). Mỗi người chỉ được tham gia **1 đội** và nộp **1 dự án**. Danh sách đội khóa tại thời điểm đóng nộp bài (`2027-01-12 23:59 UTC+8` / `22:59 UTC+7`).
- **Dự án có sẵn (Pre-Existing Projects):** Được phép **nếu khai báo rõ ràng** trong `README.md` và form nộp bài. Ban giám khảo chỉ chấm phần code, tính năng, hoặc triển khai subnet/testnet mới làm trong thời gian hackathon. Dự án từng đoạt giải hackathon trước đó không hợp lệ trừ khi có phát triển mới đáng kể.
- **Trả thưởng:** Chuyển **USDC on-chain** trong vòng **30 ngày** sau khi công bố kết quả, yêu cầu hoàn tất xác minh KYC/sanctions tiêu chuẩn. Người nhận tự chịu trách nhiệm cung cấp địa chỉ ví hợp lệ.

---

## 2. Lịch trình chi tiết

| Giai đoạn / Sự kiện | Giờ Việt Nam (UTC+7) | Giờ gốc BTC (UTC+8) | Ghi chú |
|---|---|---|---|
| **Phase 1 – Registrations Open** | `2026-11-26 23:00` → `2026-11-27 22:59` | `2026-11-27 00:00` → `2026-11-27 23:59` | Mở đăng ký (đăng ký vẫn mở đến `2027-01-12 22:59 UTC+7`) |
| **Phase 2 – Ideation & Technical Exploration** | `2026-11-29 23:00` → `2026-12-04 22:59` | `2026-11-30 00:00` → `2026-12-04 23:59` | Workshop kiến trúc & tooling, tìm hiểu API subnet, Q&A mentor |
| **Checkpoint #1: Project Proposal** | `2026-11-30 23:00` → **`2026-12-09 22:59`** | `2026-12-01 00:00` → `2026-12-09 23:59` | Nộp qua [Typeform CP#1](https://xsxo494365r.typeform.com/to/xCL8Loac) |
| **Phase 3 – Core Building Sprint** | `2026-12-06 23:00` → `2026-12-18 22:59` | `2026-12-07 00:00` → `2026-12-18 23:59` | Phát triển cốt lõi, tích hợp subnet/SDK, nhận feedback mentor |
| **Checkpoint #2: Working Prototype** | `2026-12-13 23:00` → **`2026-12-22 22:59`** | `2026-12-14 00:00` → `2026-12-22 23:59` | Nộp qua [Typeform CP#2](https://xsxo494365r.typeform.com/to/tUCKuQgw) |
| **Holiday Break** | `2026-12-22 23:00` → `2027-01-03 22:59` | `2026-12-23 00:00` → `2027-01-03 23:59` | Không có buổi họp hay deliverable bắt buộc |
| **Phase 4 – Testing, Iteration & Finalization** | `2027-01-03 23:00` → `2027-01-11 22:59` | `2027-01-04 00:00` → `2027-01-11 23:59` | Debug, tối ưu hiệu năng, review kiến trúc, hoàn thiện UX |
| **Final Submission** | `2027-01-10 23:00` → **`2027-01-12 22:59`** | `2027-01-11 00:00` → `2027-01-12 23:59` | Nộp trên HackQuest (working project, video demo, full docs) |
| **Reward Time / Công bố giải** | `2027-01-16 22:59` | `2027-01-16 23:59` | Công bố người chiến thắng |

---

## 3. Các Track & Cơ cấu giải thưởng ($17,000 USD)

### Track 1: Build a Subnet — **$11,000 USD**
- **Giải thưởng:**
  - **1st Place:** `$7,000 USD` + **Bitstarter Incubation Slot** *(hỗ trợ phát triển subnet và lộ trình lên mainnet theo điều khoản & thẩm định của Bitstarter; không đảm bảo chắc chắn mainnet launch)*
  - **2nd Place:** `$2,000 USD`
  - **3rd Place:** `$1,000 USD`
  - **Community Prizes (10 giải):** `$100 USD` / giải (`$1,000 USD` tổng, chấm qua bình chọn cộng đồng trên HackQuest)
- **Yêu cầu riêng:** Bắt buộc deploy subnet thật lên **Bittensor Testnet** và cung cấp **Testnet NetUID**.
- **Gợi ý chủ đề:**
  - Novel ML models & training (điều phối training/inference phân tán, chống gian lận chất lượng thấp)
  - Decentralized storage & compute (xác minh tính sẵn sàng và toàn vẹn thực thi không cần bên tin cậy trung tâm)
  - Data collection & validation (khuyến khích xây dựng dataset chất lượng cao, lọc dữ liệu trùng lặp/nhiễm độc)
  - Consensus & economic design (cơ chế thưởng/chấm điểm chống thông đồng, Sybil attack, weight-copying)
  - Cross-chain interoperability (kết nối subnet với blockchain ngoài không có bottleneck tập trung)
  - Privacy & zero-knowledge (confidential inference hoặc workload mã hóa không lộ input/weights)
  - Real-world intelligence & predictions (tổng hợp tín hiệu thực tế và chấm dự báo với ground truth có độ trễ)

### Track 2: Bittensor Developer Tools & Infrastructure — **$3,000 USD**
- **Giải thưởng:**
  - **1st Place:** `$1,500 USD`
  - **2nd Place:** `$1,000 USD`
  - **Community Prizes (5 giải):** `$100 USD` / giải (`$500 USD` tổng, bình chọn cộng đồng)
- **Gợi ý chủ đề:**
  - Subnet SDKs & kits (template mô-đun cho protocol, registration, incentive)
  - Testing frameworks (giả lập mạng cục bộ để stress-test miner, validator, edge cases)
  - Monitoring & analytics dashboards (theo dõi sức khỏe subnet, emission, ranking, bất thường đồng thuận)
  - Testnet explorers & debugging tools (gỡ lỗi transaction, network calls, weight updates)
  - Deployment automation (tự động hóa provisioning, failover, quản lý key & mở rộng node)
  - Docs & AI coding assistants (hướng dẫn tương tác hoặc trợ lý lập trình chuyên cho Bittensor)
  - Performance evaluation (benchmark độ trễ, độ chính xác, throughput và chi phí giữa các miner/subnet)

### Track 3: Build with Bittensor Subnets — **$3,000 USD**
- **Giải thưởng:**
  - **1st Place:** `$1,500 USD`
  - **2nd Place:** `$1,000 USD`
  - **Community Prizes (5 giải):** `$100 USD` / giải (`$500 USD` tổng, bình chọn cộng đồng)
- **Gợi ý chủ đề:**
  - Inference-powered apps (thay thế API AI tập trung bằng inference phi tập trung mà vẫn mượt UX)
  - Multi-subnet products (điều phối nhiều subnet trong cùng một workflow có routing tin cậy)
  - Bittensor AI agents (agent tự chủ lập kế hoạch & thực thi bằng trí tuệ từ các subnet)
  - Generative media tools (ảnh, âm thanh, video chạy trên generative subnets)
  - Voice & multimodal apps (vượt rào cản độ trễ cho trải nghiệm voice/video thời gian thực)
  - Research & knowledge tools (biến output subnet thành sản phẩm search, tổng hợp, tri thức có thể kiểm chứng)
  - Financial & analytics products (chuyển hóa tín hiệu & dự báo phi tập trung thành công cụ giao dịch/quản trị rủi ro)

---

## 4. Tiêu chí chấm điểm chi tiết theo từng Track

### Rubric Track 1: Build a Subnet (100 điểm)
| Tiêu chí | Trọng số | Mô tả |
|---|---|---|
| **Incentive mechanism design** | **30%** | Tính chặt chẽ, hiệu quả kinh tế và khả năng chống gaming, collusion, hành vi đối nghịch |
| **Technical execution** | **25%** | Chất lượng, mức độ hoàn thiện của bản triển khai chạy trên testnet và sự khớp nhau giữa cơ chế thiết kế với prototype |
| **Market relevance and commercial potential** | **15%** | Giá trị của commodity mà subnet tạo ra, nhu cầu thị trường, quy mô thị trường và điểm khác biệt |
| **Suitability for Bittensor** | **10%** | Lý do thuyết phục vì sao dùng Bittensor (cạnh tranh phân tán & incentive tạo commodity tốt/rẻ hơn) |
| **Scalability and economic sustainability** | **10%** | Khả năng mở rộng sản xuất, giữ chân miner cạnh tranh và mô hình kinh tế bền vững vượt ngoài emission |
| **Go-to-market strategy** | **10%** | Chiến lược thương mại hóa, khách hàng mục tiêu, kênh tiếp cận, mô hình doanh thu và lộ trình mainnet |

### Rubric Track 2: Developer Tools & Infrastructure (100 điểm)
| Tiêu chí | Trọng số | Mô tả |
|---|---|---|
| **Practical utility and impact** | **25%** | Cải thiện rõ rệt năng suất dev, khả năng tiếp cận, hiệu quả vận hành, độ tin cậy khi build trên Bittensor |
| **Technical execution and reliability** | **25%** | Chất lượng code, tính đầy đủ, độ ổn định, có testing, bảo mật và xử lý lỗi tốt |
| **Developer experience and ease of adoption** | **15%** | Trực quan, tài liệu tốt, cài đặt & tích hợp dễ dàng, đường cong học tập thấp |
| **Interoperability and extensibility** | **15%** | Tương thích hạ tầng/công cụ Bittensor hiện có, tái sử dụng, mô-đun hóa, dễ bảo trì lâu dài |
| **Problem relevance and significance** | **10%** | Giải quyết đúng pain point / khoảng trống thật trong hệ sinh thái dev Bittensor |
| **Originality and differentiation** | **10%** | Tính mới và cải tiến thực chất so với công cụ/workflow hiện tại |

### Rubric Track 3: Build with Bittensor Subnets (tối đa **110 điểm**)
| Tiêu chí | Trọng số | Mô tả |
|---|---|---|
| **Product relevance and utility** | **20%** | Giải quyết nhu cầu người dùng / cơ hội thị trường thực sự với tệp khách hàng rõ ràng |
| **Effective use of Bittensor subnets** | **20%** | Độ sâu, chất lượng và vai trò cốt lõi của tích hợp subnet đối với sản phẩm |
| **Creativity and innovation** | **15%** | Ý tưởng độc đáo, ứng dụng sáng tạo năng lực subnet, khác biệt giải pháp cũ |
| **Technical execution and reliability** | **15%** | Sản phẩm chạy ổn định, hoàn chỉnh, kể cả hiệu năng & độ tin cậy kết nối subnet |
| **Product design and user experience** | **10%** | Giao diện trực quan, dễ dùng, chất lượng trải nghiệm người dùng cuối |
| **Competitive advantage** | **10%** | Chứng minh lợi thế thực về chi phí, hiệu năng, chất lượng hoặc tính năng so với giải pháp truyền thống |
| **Growth and commercialization potential** | **10%** | Khả năng mở rộng, tăng trưởng người dùng thực và hướng thương mại hóa |

**Điểm thưởng Track 3 — Tích hợp nhiều Subnet khác nhau (tối đa +10 điểm, tổng max 110 điểm):**

| Số Subnet khác nhau được tích hợp | Điểm thưởng |
|---|---|
| 1 subnet | `0` |
| 2 subnets | `+3` |
| 3 subnets | `+6` |
| 4 subnets | `+8` |
| ≥ 5 subnets | `+10` |

> *Điều kiện nhận điểm thưởng:* Mỗi tích hợp phải hoạt động thật, demo được và đóng góp thực chất vào tính năng/giá trị sản phẩm (không tích hợp cho có/trùng lặp). Nhiều model hoặc endpoint từ **cùng 1 subnet** chỉ tính là **1 subnet**.

---

## 5. Yêu cầu nộp bài (Deliverables)

1. **Project Overview & Track Selection:** Tên dự án, mô tả ngắn gọn (tối đa 300 ký tự trên form HackQuest), chọn 1 Track.
2. **GitHub Repository & Working Prototype:** Repo mã nguồn mở có hướng dẫn cài đặt rõ ràng, tài liệu kỹ thuật và prototype/PoC chạy được.
3. **Demo Video:** Video demo hoặc walkthrough sản phẩm trình diễn các tính năng cốt lõi.
4. **Testnet Deployment *(chỉ bắt buộc cho Track 1)*:** Deploy subnet live trên Bittensor Testnet và nộp **Testnet NetUID**.
5. **Short Pitch:** Pitch deck ngắn hoặc văn bản tóm tắt chiến lược go-to-market (GTM).

---

## 6. Tài nguyên chính thức

- **Trang cuộc thi HackQuest:** https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon
- **Nhóm Telegram chính thức:** https://t.me/+duYu3Ym-dNIwMzFl
- **Checkpoint #1 Typeform:** https://xsxo494365r.typeform.com/to/xCL8Loac
- **Checkpoint #2 Typeform:** https://xsxo494365r.typeform.com/to/tUCKuQgw
- **Official Bittensor Documentation:** https://docs.learnbittensor.org/
- **Bittensor Website:** https://bittensor.com/
- **Bittensor GitHub:** https://github.com/raofoundation
- **Creating a Subnet:** https://docs.learnbittensor.org/subnets/create-a-subnet
- **Mining in Bittensor:** https://docs.learnbittensor.org/miners
- **Validating in Bittensor:** https://docs.learnbittensor.org/validators
- **Staking and Delegation:** https://docs.learnbittensor.org/staking-and-delegation/delegation
- **Intro Video (Jacob Robert Steeves):** https://www.youtube.com/watch?v=XRhTE9MtJpA
