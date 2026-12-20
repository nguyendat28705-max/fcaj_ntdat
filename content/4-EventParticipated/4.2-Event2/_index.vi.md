---
title: "From Coding Agents towards the Software Factory"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### 1. Thông tin chung

* **Sự kiện:** Workshop kỹ thuật — *From Coding Agents towards the Software Factory* (DurrowJones × AWS FCAJ)
* **Thời gian:** Thứ Bảy, 19/12/2026
* **Địa điểm:** Văn phòng AWS Vietnam, Tòa nhà Bitexco Financial Tower, Quận 1, TP. Hồ Chí Minh
* **Vai trò:** Người tham dự (Attendee)

---

### 2. Ghi chép chuyên môn từ các phiên chia sẻ

#### Phần 1 — Loop Engineering, Context Engineering & Outer Harness
Buổi workshop mở đầu bằng sự khác biệt giữa cách dùng AI kiểu hỏi-đáp thủ công (*"chính bạn là vòng lặp"*) và **Loop Engineering** — nơi agent tự chạy vòng lặp `Goal → Act (sửa code) → Observe (chạy test) → Adjust (lập phương án sửa) → Stop (đạt mục tiêu)`. Điểm mấu chốt là mục tiêu phải đo lường được để agent biết lúc nào dừng (thay vì *"Làm checkout tốt hơn"*, hãy đặt *"Dừng khi toàn bộ unit test của checkout pass"*).

Bên trong vòng lặp đó, **Context Engineering** quan trọng hơn việc nhồi thật nhiều thông tin (*"Nhiều ngữ cảnh chưa chắc đã tốt; đúng ngữ cảnh vào đúng thời điểm mới là điều quan trọng"*):
* **Skill** nạp kiến thức chuyên biệt đúng lúc cần, còn **Compact** rút gọn lịch sử cũ để tránh tràn bộ nhớ ngữ cảnh.
* **Timer / Event** kích hoạt vòng lặp, **MCP & APIs** cung cấp công cụ thao tác, và **Subagent** có thể đóng vai trò kiểm tra chéo độc lập, lưu quyết định xuống file `.md`.

Ở cấp độ dự án, đội ngũ xây dựng lớp **Outer Harness** quanh agent với 4 điểm mở rộng và lớp quản trị doanh nghiệp:
1. **`CLAUDE.md`:** Quy ước code, luật kiến trúc và mẫu kiểm thử đặt tại gốc repo, agent đọc ngay khi khởi chạy.
2. **`Skills`:** Các playbook tái sử dụng cho quy trình nhiều bước (deploy checklist, PR review, migration script).
3. **`MCP Integrations`:** Kết nối trực tiếp Jira/Linear, Slack, cơ sở dữ liệu và API nội bộ.
4. **`Hooks`:** Script chạy trước/sau mỗi lệnh gọi công cụ (`pre-bash guard`, `post-write lint`, `audit log`) — tương tự git hooks nhưng áp dụng cho mọi hành động của agent.
* **Lớp Governance:** Danh sách công cụ được phép, chế độ phân quyền, giới hạn chi phí token/model, audit trail (SOC2/GDPR) và giới hạn phạm vi repo/nhánh.

---

#### Phần 2 — Ba bài toán đánh đổi thảo luận nhóm
Xen kẽ các phần trình bày là các phiên thảo luận 5 phút xoay quanh 3 đánh đổi rất thực tế:

* **Generation vs. Verification:** Sinh code giờ rất nhanh và rẻ, nhưng kiểm chứng vẫn chậm và đắt. Khi cùng một AI làm trọn chuỗi `Plan → Code → Test → Review`, một lỗi nhỏ từ đầu dễ phình to thành lỗi lớn. Theo **khảo sát Qodo 2026 trên 500 lập trình viên Mỹ**, có **36%** cho biết review code AI tốn thời gian tương đương trước đây nhưng *tốn nhiều sức tập trung hơn*.
* **Power vs. Safety:** Giữa *Fixed tools* (an toàn nhưng hạn chế) và *chạy code không sandbox* (mạnh nhưng rủi ro), điểm cân bằng là **chạy code trong Sandbox**. Case study của **PostHog (2026)** cho thấy thay vì tự bảo trì **44 công cụ riêng lẻ**, họ chuyển sang để agent tự viết và chạy code trong một sandbox cô lập.
* **Productivity vs. Learning:** Kỹ sư trưởng thành qua các bậc `Viết code → Sửa bug → Thấy hệ quả → Hình thành phán đoán tốt`. Nếu AI làm hết phần việc cơ bản, sinh viên mới ra trường cần chủ động rèn tư duy hệ thống và tự tay debug để đủ năng lực nhận ra khi nào AI làm sai.

---

#### Phần 3 — Kiến trúc Software Factory: StrongDM vs. DurrowJones
Khi chạy coding agent trên máy cá nhân, ngoại trừ việc gõ code do AI làm, 4 bước còn lại vẫn là con người (`Chọn task → Theo dõi → Đọc diff → Merge`), khiến **sự chú ý của bạn trở thành nút thắt**. **Software Factory** đưa các bước thủ công lên hạ tầng tự động dựa trên 3 trụ cột:
1. **Công việc đến từ hàng đợi (Queue)** (Issues, Alerts, Slack) — không cần ai gõ prompt thủ công.
2. **Môi trường cô lập, dùng xong hủy (Disposable workspaces)** giúp nhiều agent chạy song song không xung đột.
3. **Kiểm chứng tự động trước khi người review:** Ví dụ 100 thay đổi từ AI chạy đồng thời — lớp auto-verification đẩy 40 bản lỗi quay lại cho AI tự sửa, con người chỉ cần review 60 bản đã vượt qua kiểm tra.

Diễn giả so sánh hai hướng triển khai thực tế:
* **StrongDM (Non-interactive development):** Con người chỉ viết *Specs* và *Scenarios*; agent tự lặp đến khi pass test harness (theo hai nguyên tắc cực đoan: con người không viết code và không review code).
* **DurrowJones (5 cổng phê duyệt G1–G5 đã triển khai cho khách hàng châu Âu):** Agent thực thi chuỗi `Interview → Triage → Plan → Tests Driven → Build → Review → UAT → Production`, nhưng **con người giữ quyền quyết định tại đủ 5 cổng trách nhiệm**: Product Owner (`G1`), Architect (`G2`), Developer (`G3`), Product Owner UAT (`G4`) và Release Manager (`G5`).

---

#### Phần 4 — Mô hình Knowledge Hub, C4 Model & Năng lực cốt lõi của kỹ sư
Để cả kỹ sư lẫn AI agent cùng làm việc trên một **Context Graph** thống nhất, DurrowJones tổ chức **Knowledge Hub** trong một kho Git chung:

```text
knowledge-hub/
├── CLAUDE.md          # quy tắc vận hành cho agent
├── .claude/           # skills và commands dùng chung
├── 00-Overview/       # bảng thuật ngữ, nhật ký quyết định
├── 01-Analysis/       # feature intakes, tiêu chí nghiệm thu (ACs)
├── 02-Design/         # ADRs & sơ đồ kiến trúc C4
├── 03-Code/           # tiêu chuẩn code
├── 04-Test/           # bộ test cases & báo cáo kiểm định
└── 05-Deployment/     # runbooks vận hành
```

Đi theo một tính năng **Hoàn tiền (Refund)** qua 5 bước (`Feature Intake → ADR → Agent Build → Validation Report → As-built + Runbook`) cho thấy **4/5 bước là công việc kỹ thuật phần mềm; chỉ duy nhất 1 bước là sinh code**. Hai bài tập tại chỗ minh họa rất rõ điều này:
* **Systems Thinking & thực hành viết ADR (3 phút):** Khi cổng thanh toán không hỗ trợ hoàn một phần giao dịch `$60` cho món hàng trả lại trị giá `$20`, mỗi cặp thảo luận chọn 1 phương án (hoàn `$60` rồi thu lại `$40`, hoàn `$20` dạng store credit, hoặc không cho hoàn một phần) và viết lý do thành 1 câu ADR — kèm nguyên tắc kế toán *"Hoàn tiền là một bản ghi sổ cái mới, tuyệt đối không sửa đè bản ghi cũ"*.
* **Engineering Judgement:** Agent trả về `Code + 12 tests — All green ✓`, nhưng báo cáo kiểm định vẫn **BLOCKED** (chỉ chứng minh được 2/4 AC): đơn hàng có mã giảm giá 10% (`khách trả $54`) chỉ được hoàn `$18` nhưng code lại hoàn `$20`, vi phạm `AC-04` (*tiền hoàn phải khớp số tiền khách thực trả*).

Cuối buổi, diễn giả giới thiệu cách trực quan hóa kiến trúc bằng **C4 Model** (`Context → Containers → Components → Code`) và nhịp làm việc 8 bước hằng ngày của nhóm AI-native (*Đồng bộ hub → Đặc tả → Agent triển khai → Review → Yêu cầu sửa → PR + CI → Merge & deploy → Ghi lại quyết định về hub*). Buổi chia sẻ khép lại bằng một câu khá đắt giá: *"Code do agent tạo ra, còn tri thức hệ thống là do con người kiến tạo."*

---

### 3. Hình ảnh tham dự

![Hình ảnh tham dự Workshop Software Factory](/images/4-EventParticipated/4.2-Event2/event2_checkin.jpg)

---

### 4. Bài học rút ra cho bản thân

* Sau bài tập tại chỗ, mình càng thấy rõ rằng bộ unit test xanh hết vẫn chưa đảm bảo nghiệp vụ đúng — phần việc quan trọng nhất của người làm kỹ thuật vẫn là đối chiếu kỹ với **Acceptance Criteria (ACs)** và các trường hợp biên.
* Việc đầu tư sớm cho ngữ cảnh dự án (`CLAUDE.md`, ADRs, data contracts, sơ đồ C4 và runbook) vừa giúp các thành viên trong nhóm mình hiểu thống nhất với nhau, vừa giúp AI coding agent làm việc chính xác và ít lệch hướng hơn.
