---
id: decision.TRIAD.quy-trinh-phan-bien
type: decision
scope: project
lane: personal
project: TRIAD
canon_layer: project_locked
status: locked
decided_at: 2026-12-08
aliases: ["quy trinh phan bien TRIAD", "phien phan bien", "dieu phoi lam viec phan bien", "gioi han vong phan bien", "antigravity viet phan bien"]
related: ["[[TRIAD]]", "[[quyet-dinh-08-12]]", "[[05_Evasion/01_Oeuvre/Database/Fandom/KHR/_KHR-MOC|_KHR-MOC]]", "[[active-cli-tools]]", "[[13-agent-routing]]"]
source:
  type: user_input
  ref: "Aurel, tin nhan Claude Code 2026-12-08 (phien dieu phoi, phien phan bien, phien tim kiem; chay lan luot; dat gioi han vong) va hop thoai cau hoi cung ngay (model, effort, toi da 3 vong)."
authority: user
confidence: 0.9
always_load: false
tags: [d/fanfic, p/personal]
last_updated: 2026-12-08
---

# Quy trình phản biện — điều phối, làm việc, phản biện, tìm kiếm

> **[A]** Aurel chốt 08/12/2026: có một phiên điều phối chuyển việc giữa phiên làm việc và phiên phản biện; các phiên
> chạy **lần lượt, không song song**; việc tra cứu giao cho một phiên chỉ tìm kiếm, kết quả ghi vào database và lập
> chỉ mục; có giới hạn để không lặp vô tận: **tối đa 3 vòng** cho mỗi sản phẩm.
> Phiên phản biện: Opus 5.5, effort high. Phiên tìm kiếm: Sonnet 5.5, effort medium.
> **[T]** Các luật chi tiết ở §2–§5 là đề xuất của Claude để thực thi quyết định đó; Aurel sửa được bất kỳ lúc nào.

## 1. Vai trò

| Phiên | Làm gì | Không làm gì |
|---|---|---|
| **Điều phối** | Giao việc, chuyển báo cáo giữa các phiên, giữ sổ vòng (§5), đưa câu còn tranh cãi cho Aurel | Không tự phán xét thay phiên phản biện |
| **Làm việc** | Viết và sửa sản phẩm (dàn ý, chương, note). Hiện phiên điều phối kiêm vai này | Không tự chấm sản phẩm của mình là đạt |
| **Phản biện** | Đối chiếu canon và quyết định, xét logic và động cơ, đặt câu hỏi phản biện, chấm sản phẩm. Ghi báo cáo vòng ra thư mục scratch ngoài vault (`_scratch-triad-test/phan-bien/`) | Không sửa file nào trong vault; không tự tra web (gửi câu hỏi tra cứu về điều phối) |
| **Tìm kiếm** | Trả lời đúng các câu tra cứu được giao, ghi kết quả vào `05_Evasion/01_Oeuvre/Database/Fandom/<UNIVERSE>/`, dựng lại chỉ mục | Không sửa note của project TRIAD; không kết luận về truyện |

## 2. Thứ tự (lần lượt)

**Cấp độ trước, chương sau** [A] (Aurel, 08/12/2026): tổng quan cả truyện theo arc trước; rồi từng arc được dựng
theo một cấu trúc kể chuyện (thường là ba hồi, có điểm xoay) và mới từ đó chia chương. Dàn ý chi tiết của một
chương (thẻ cảnh) chỉ làm khi sắp hoàn thiện nội dung chương đó. Cấp chương không quan trọng bằng cấp arc. Phản
biện đi theo cùng thứ tự: (a) tổng quan mười arc và ending, (b) cấu trúc ba hồi của arc đang làm, (c) danh sách
chương của arc, (d) dàn ý chương khi sắp viết.

Trong một cấp:

1. Làm việc xong một sản phẩm, commit.
2. Phản biện vòng N đọc sản phẩm, trả báo cáo. Câu nào cần bằng chứng ngoài vault thì ghi vào mục "Cần tra cứu".
3. Nếu có câu cần tra cứu: điều phối giao cho phiên tìm kiếm, chờ xong, rồi gửi kết quả lại cho phản biện để
   kết luận các câu đó. Lượt tra cứu này **không tính là một vòng**.
4. Điều phối chuyển các phát hiện đã kết luận cho phiên làm việc sửa, rồi mở vòng N+1.

Không bao giờ có hai phiên cùng chạy trên một sản phẩm.

## 3. Luật dừng (chống lặp vô tận)

1. **Tối đa 3 vòng** phản biện cho mỗi sản phẩm. Hết vòng 3, mọi điểm còn mở chuyển cho Aurel quyết.
2. **Vòng 1** soi toàn bộ. **Vòng 2–3** chỉ soi chỗ đã sửa và các phát hiện mức `chặn` hoặc `cao` còn mở. Phát hiện
   mới ở vòng 2–3 chỉ được nêu nếu ở mức `chặn` hoặc `cao`, hoặc do chính một chỗ sửa gây ra.
3. Mỗi phát hiện có **mức** (`chặn` / `cao` / `vừa` / `thấp`) và **trích dẫn** sản phẩm, kèm vế đối chiếu khi có.
   Khối JSON của báo cáo phải qua `finding_check.py`; phát hiện không chứng minh được thì bỏ.
4. Mỗi câu hỏi phản biện phải nói **bằng chứng nào sẽ trả lời nó** (một chương canon, một quyết định, một quy tắc).
   Câu chỉ là khẩu vị, không bằng chứng nào giải được, thì ghi là câu cho Aurel, không đem ra vòng sau.
5. Không tranh cãi lại điểm đã có nhãn **[A]** hay quyết định `locked`. Nếu thấy chúng mâu thuẫn nhau, nêu một lần,
   chuyển cho Aurel.
6. Phiên làm việc được **từ chối** một phát hiện nếu ghi lý do. Phản biện vẫn không đồng ý ở vòng sau thì điểm đó
   chuyển cho Aurel, không thành một vòng nữa. Một phát hiện lặp lại y nguyên lần thứ hai cũng chuyển cho Aurel.
7. **Đạt** khi không còn phát hiện `chặn` hay `cao` nào mở. `vừa` và `thấp` còn lại được liệt kê, không chặn.
8. Mỗi câu tra cứu chỉ được tra **một lượt**. Không tìm ra thì ghi "chưa xác minh", không tra tiếp.

## 4. Luật tìm kiếm

- Thang nguồn: chương manga hoặc tập anime gốc > databook, phỏng vấn tác giả > wiki có dẫn chương > nguồn fan.
  Mỗi dữ kiện ghi nguồn và độ tin (theo ký hiệu 🟢🟡🔴 sẵn có trong `Database/Fandom/KHR`).
- Ghi vào note có sẵn trước (ví dụ `characters/Sawada-Tsunayoshi.md`), giữ `aliases` và frontmatter; chỉ tạo note mới
  khi không note nào phù hợp. Không chép nguyên văn dài từ tác phẩm có bản quyền vào repo công khai: tóm tắt và
  dẫn số chương.
- Xong thì chạy `vault_doctor.py --include-fiction` và dựng lại chỉ mục, báo lại file nào đã đổi.

## 5. Sổ vòng

Mỗi sản phẩm có một mục "Phản biện" trong chính note của nó (dàn ý: cuối `chNN-plan.md`): vòng, ngày, kết luận,
số phát hiện theo mức, điểm chuyển cho Aurel. Báo cáo đầy đủ của từng vòng ở thư mục scratch nêu ở §1.

## 6. Khi Antigravity viết văn xuôi

> **[A]** Aurel, 08/12/2026: khi để Antigravity viết thì làm tương tự (làm việc và phản biện lần lượt, có giới hạn),
> nhưng **số vòng cao hơn**, vì vấn đề khác nhau: cách kể chuyện, câu chữ dùng trong truyện. **Claude chỉ nhận bản
> đã qua vòng phản biện của Antigravity.**
> **[A]** Aurel, 08/12/2026 (sau): **chốt 5 vòng cho lần test này**, chờ kết quả rồi chỉnh tiếp; phản biện **làm
> tổng quát** mỗi vòng, không chia mỗi vòng một mặt.
> **[T]** Các điểm còn lại dưới đây là đề xuất của Claude.

1. **Hai vai bên Antigravity**, cùng chạy qua CLI `agy` do phiên điều phối lái theo [[13-agent-routing]] §5 (chỉ
   trong worktree, `--sandbox`, Antigravity không commit, không push; model và effort do Aurel chọn): **viết** và
   **phản biện văn**. Lần lượt, không song song.
2. **Giới hạn: tối đa 5 vòng** [A] mỗi chương, cho lần test này. **Mỗi vòng soát tổng quát** [A] mọi mặt cùng lúc:
   nội dung bám dàn ý đã duyệt (beat, nhân quả, ai biết gì), cách kể (POV, nhịp, cảnh và lời kể, mở và kết cảnh),
   câu chữ (giọng văn theo `02_Story_Bible/style/`, dấu hiệu văn AI, dấu câu cấm, xưng hô).
   Luật dừng §3 áp nguyên, trừ con số vòng và phạm vi soát; để không lặp vô tận, từ vòng 2 phát hiện **mới** chỉ
   được nêu nếu ở mức `chặn` / `cao` hoặc do chính một chỗ sửa gây ra [T]. Sau lần test, Aurel xem kết quả rồi
   chỉnh lại số vòng và luật này.
3. **Giao bản cho Claude** (hợp đồng nhận): bản nháp kèm **sổ phản biện của Antigravity** gồm các vòng đã chạy, kết
   luận từng vòng, điểm đã sửa, điểm từ chối kèm lý do, điểm còn mở. Claude **không nhận** bản thiếu sổ, hoặc còn
   phát hiện `chặn` / `cao` mở: trả lại phía Antigravity nếu còn vòng; hết vòng thì chuyển Aurel. Claude không đọc
   các bản nháp trung gian.
4. **Sau khi nhận**, phía Claude chạy cổng (`chapter_gate`, check-continuity, check-style) và phản biện theo §3 (tối
   đa 3 vòng), tập trung vào thứ Antigravity khó thấy: canon, bí mật và POV, mạch truyện giữa các chương. Sửa chữ
   nhỏ thì Claude sửa thẳng; sửa lớn thì trả về phía Antigravity như một vòng mới, vẫn tính vào giới hạn §6.2.
5. Liên quan: thử nghiệm người viết `HT-062` (Claude và Gemini cùng viết một dàn ý) vẫn đang mở ở cấp hệ thống;
   quy trình này là cách TRIAD dùng Antigravity khi Aurel giao cho nó viết, không thay kết luận của thử nghiệm đó.
