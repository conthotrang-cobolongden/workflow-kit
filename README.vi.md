# Workflow Kit

[English](README.md) · [Tiếng Việt](README.vi.md)

### Cho AI một kế hoạch. Cho project một bộ nhớ.

Workflow Kit là bộ skill giúp AI agent chuyển một ý tưởng thành kế hoạch đã được thẩm định, triển khai trong phạm vi rõ ràng và lưu lại ngữ cảnh ngay trong project. Với những thay đổi nhỏ, bạn có thể đi theo đường gọn hơn mà vẫn ghi nhận công việc đã làm.

**Bốn bước rõ ràng. Mỗi công việc một thư mục. Ngữ cảnh không bị bỏ lại trong cuộc chat.**

```text
  Ý TƯỞNG          THẨM ĐỊNH          KẾ HOẠCH         TRIỂN KHAI
      │                 │                  │                  │
      ▼                 ▼                  ▼                  ▼
  Hiểu vấn đề  ───►  Đánh giá  ───►  Chuẩn bị  ───►  Thực hiện và
                     và hoàn thiện    bàn giao         ghi nhận
                         ▲
                         └── sửa và thẩm định lại khi cần

  THAY ĐỔI NHANH  ────────────────────────────────►  Ghi nhận & tiếp tục
```

> Workflow Kit cung cấp hướng dẫn và tài liệu trong project, không phải một workflow engine. Cách agent hoạt động, tìm skill, quyền truy cập và công cụ sử dụng phụ thuộc vào môi trường và cấu hình project.

## Vì sao dùng Workflow Kit?

Làm việc với AI có thể rất nhanh, nhưng những thông tin quan trọng dễ bị chôn trong lịch sử chat: vì sao chọn một giải pháp, kế hoạch nào đã được duyệt, đã sửa gì và phần nào còn chưa được kiểm chứng. Workflow Kit lưu những thông tin đó cạnh source code để phiên làm việc sau hoặc agent khác có thể tiếp tục.

- **Có kế hoạch trước khi triển khai.** Tách phân tích, thẩm định, lập kế hoạch và thực hiện khi công việc cần sự rõ ràng.
- **Giảm vòng lặp thủ công.** Step 2 có thể tự sửa và thẩm định lại những vấn đề đủ thông tin để xử lý, không cần yêu cầu chạy lại step 1 mỗi lần.
- **Có không gian sáng tạo.** Khám phá các hướng sản phẩm hoặc thiết kế khi phù hợp, rồi đưa ý đồ đã chọn vào plan.
- **Sửa nhanh vẫn có lịch sử.** Bỏ qua bốn step theo yêu cầu nhưng vẫn ghi nhận thay đổi gọn gàng.
- **Dễ bàn giao.** Agent khác có thể đọc plan cùng các quyết định, giới hạn, nguồn tham chiếu và tiêu chí chấp nhận để tiếp tục.
- **Bạn giữ quyền quyết định.** Các step vẫn được yêu cầu rõ ràng, mặc định làm tuần tự và subagent ở step 4 chỉ được dùng sau khi bạn đồng ý.

## Bắt đầu nhanh

Mở project muốn áp dụng workflow và yêu cầu agent:

```text
Đọc workflow-setup/SKILL.md trong repository này và setup Workflow Kit
cho project hiện tại:

https://github.com/conthotrang-cobolongden/workflow-kit
```

Agent cần truy cập được repository, bao gồm các tài nguyên và skill đi kèm setup skill. Nếu không đọc được URL, hãy đặt repository ở nơi agent có thể truy cập và trỏ tới [`workflow-setup/SKILL.md`](workflow-setup/SKILL.md). Tùy môi trường, bạn cũng có thể cài `workflow-setup` bằng cơ chế cài skill của môi trường đó rồi yêu cầu agent sử dụng.

Setup kiểm tra project, các instruction và skill đã có, sau đó điều chỉnh rule và guide cho project. Mặc định, nó cài bốn skill đi kèm vào `.agents/skills/` của project nếu chúng chưa tồn tại. Nội dung và skill đã có được giữ lại; xung đột được báo ra thay vì âm thầm ghi đè. Setup không tự bắt đầu làm chức năng.

Sau khi setup, yêu cầu step đầu tiên cho một công việc cụ thể:

```text
Chạy step 1 cho coffee-storefront:
Tạo website quán cà phê để khách xem sản phẩm và thêm vào giỏ hàng.
```

Sau đó, yêu cầu từng step tiếp theo khi bạn sẵn sàng:

```text
Chạy step 2 cho coffee-storefront, review revision BA hiện tại.
Chạy step 3 cho coffee-storefront, dựa trên review PASS hiện tại.
Chạy step 4 cho coffee-storefront theo plan revision 1.
```

Đây là ví dụ prompt, không phải lệnh terminal. Hãy dùng revision thực tế được tạo ở step trước. Cách cài và tìm skill phụ thuộc vào môi trường; có thể cần mở phiên mới sau khi cài.

## Bốn step hoạt động thế nào?

| Step | Mục đích | Kết quả |
| --- | --- | --- |
| **1 · Hiểu vấn đề** | Xác định bài toán, phạm vi, quyết định liên quan và tiêu chí chấp nhận. Khám phá hướng sản phẩm hoặc thiết kế khi cần. | `01-ba.md` |
| **2 · Thẩm định** | Review bản phân tích dựa trên bằng chứng, ràng buộc và kiến trúc hiện tại. Trả về `PASS` hoặc `NEEDS_REVISION`. | `02-review.md` |
| **3 · Lập kế hoạch** | Chuyển yêu cầu đã được review thành plan triển khai, gồm trách nhiệm, task, cách kiểm tra và ngữ cảnh để agent khác tiếp nhận. | `03-plan.md` |
| **4 · Triển khai** | Thực hiện revision plan được yêu cầu và bàn giao những gì đã sửa, đã kiểm tra và còn tồn đọng. | `04-handoff.md` |

Mỗi step cần được yêu cầu rõ ràng, với một ngoại lệ: **step 2 có vòng sửa và thẩm định lại**. Nếu có thể xử lý phát hiện từ yêu cầu và bằng chứng hiện có, agent được sửa BA rồi review lại, tối đa hai vòng cho mỗi yêu cầu step 2. Agent giữ lại verdict trước đó, dừng khi thiếu quyết định hoặc bằng chứng quan trọng, và chờ yêu cầu step 3 sau khi `PASS`.

`PASS` chỉ áp dụng cho revision BA được ghi nhận và không có nghĩa là chức năng đã được kiểm chứng khi chạy. Nếu đầu vào thay đổi đáng kể, output phụ thuộc có thể bị đánh dấu cũ; bằng chứng trước đó vẫn được giữ lại.

## Project có bộ nhớ riêng

Mặc định, mỗi công việc có một thư mục:

```text
.workflow/
└── coffee-storefront/
    ├── 00-status.md      # Quyền hiện tại, revision, bước tiếp theo, blocker
    ├── 01-ba.md          # Bài toán, yêu cầu, quyết định, tiêu chí chấp nhận
    ├── 02-review.md      # Phát hiện và verdict cho một revision BA cụ thể
    ├── 03-plan.md        # Plan triển khai và hướng dẫn bắt đầu cho agent khác
    ├── 04-handoff.md     # Công việc thực tế, bằng chứng, kiểm tra, rủi ro
    └── quick-changes.md  # Ghi nhận ngắn cho thay đổi ngoài bốn step
```

File được tạo khi cần, không tạo sẵn toàn bộ. `00-status.md` là checkpoint hiện tại duy nhất; file hỗ trợ có thể lưu thêm lịch sử hoặc bằng chứng. Nếu cần, một index có thể liên kết tới các work item mà không lặp lại trạng thái của chúng.

### Thay đổi nhanh

Với một yêu cầu nhỏ, rõ ràng, bạn có thể chủ động bỏ qua bốn step:

```text
Trong coffee-storefront, chỉnh khoảng cách của nút trên product card.
Bỏ qua workflow bốn step nhưng vẫn ghi nhận thay đổi.
```

Agent thực hiện thay đổi được yêu cầu và ghi lại yêu cầu, file đã sửa, kết quả kiểm tra và rủi ro còn lại vào `quick-changes.md`. Status được cập nhật, còn các output bị ảnh hưởng đáng kể sẽ được đánh dấu cũ. Một thay đổi riêng có thể có work item riêng; nếu chưa rõ nên gắn với work item nào, agent sẽ hỏi. Bạn cũng có thể yêu cầu rõ là không cần record cho thay đổi nhanh.

### Tiếp tục công việc đang dở

```text
Tiếp tục step 4 của coffee-storefront từ status.
```

Agent đối chiếu checkpoint với workspace thực tế và chỉ tiếp tục trong phạm vi đã được cho phép. Phần **start-here** trong plan giúp agent khác nắm mục tiêu, quyết định, nguồn tham chiếu, baseline, task, tiêu chí chấp nhận và giới hạn kiểm chứng. Đây là tài liệu bàn giao, không thể thay thế quyền truy cập workspace, công cụ hoặc nội dung chat bị thiếu.

## Subagent, kiểm chứng và giới hạn

Workflow Kit mặc định **làm việc tuần tự**. Ở step 4, agent có thể đề xuất subagent cho một phần việc độc lập, đồng thời nêu lợi ích, chi phí token và phối hợp dự kiến, số lượng agent và quyền của chúng. Agent chờ bạn đồng ý trước khi giao việc; nếu bạn từ chối, nó tiếp tục làm tuần tự. Các instruction có độ ưu tiên cao hơn của môi trường vẫn được áp dụng.

Thiết lập mặc định chỉ cho phép **review source và diff**. Các bước kiểm tra bổ sung cần bạn cho phép rõ ràng và phải tuân theo rule của project và môi trường. Agent báo chính xác những gì đã kiểm tra và phân biệt phần đã triển khai với phần đã được kiểm chứng.

Kit không tự cho phép stage, commit, push, deploy, publish hoặc gửi tin nhắn ra bên ngoài. Nó không mặc định coi `.workflow/` là riêng tư và không tự sửa ignore rule. Hãy chủ động chọn cách lưu, chia sẻ task artifact và không đưa secret vào đó.

## Tùy chỉnh và cập nhật

Khi setup, bạn có thể chọn skill khác cho từng step, đổi nơi lưu work item và đặt chính sách kiểm chứng phù hợp với project và môi trường. Setup đối chiếu skill được chọn với workflow và báo xung đột thay vì tự cho rằng có thể ghi đè instruction.

Mỗi project có rule riêng và mặc định có bản sao của các skill đi kèm. **Cập nhật repository này không tự cập nhật các project đã setup.** Chạy lại setup để kiểm tra bản cài hoặc đổi mapping: các bản skill và lịch sử work item được giữ lại, khác biệt được báo ra và thay đổi không tương thích cần được quyết định. Đừng mặc định việc chạy lại setup sẽ tự nâng cấp skill đã có.

## Bên trong kit

```text
workflow-kit/
├── AGENTS.md                       # Rule khi làm việc trên repository này
└── workflow-setup/
    ├── SKILL.md                    # Hướng dẫn setup và migration
    ├── assets/
    │   ├── project-rules.md        # Template routing cho project
    │   ├── workflow-guide.md       # Template hướng dẫn dùng và bàn giao
    │   └── status-template.md      # Template checkpoint hiện tại
    ├── workflow-ba/                # Step 1: phân tích và khám phá
    ├── workflow-validate/          # Step 2: thẩm định và vòng sửa
    ├── workflow-plan/              # Step 3: lập kế hoạch triển khai
    └── workflow-implement/         # Step 4: triển khai và bàn giao
```

Bắt đầu với [setup skill](workflow-setup/SKILL.md), xem [template workflow guide](workflow-setup/assets/workflow-guide.md) hoặc đọc instruction của từng skill.

---

**Dành cho công việc cần vừa giữ nhịp triển khai, vừa có lịch sử rõ ràng.**
