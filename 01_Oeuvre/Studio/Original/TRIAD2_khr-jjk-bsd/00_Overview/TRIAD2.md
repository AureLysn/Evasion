---
id: project.triad2
type: project
scope: project
project: TRIAD2
lane: personal
canon_layer: user_canon
status: idea
origin: original
universes: ["KHR", "JJK", "BSD"]
default_branch: main
inherits: [global]
language:
  ui: vi
  manuscript: vi
aliases: ["TRIAD2", "TRIAD lam lai", "TRIAD làm lại", "TRIAD 09/12"]
related: ["[[_OEUVRE-MOC]]", "[[TRIAD2-MOC]]", "[[story-pipeline]]"]
source:
  type: user_input
  ref: "Aurel 09/12/2026: lam lai TRIAD tu dau de test story-studio 0.21.2; dau vao duy nhat la file thiet lap (kho personal-bulk, fiction-sources/TRIAD2/raw/thiet-lap-20261209.txt) va Database/Fandom KHR, JJK, BSD. Ma TRIAD2 va nhanh docs/triad2-20261209: Aurel chon 09/12/2026."
authority: user
confidence: 1.0
always_load: false
tags: [d/fanfic, k/deliverable, p/personal]
last_updated: 2026-12-10
---

# TRIAD2 — làm lại TRIAD từ đầu (KHR × JJK × BSD)

**Mã:** `TRIAD2` · **Ngôn ngữ:** tiếng Việt · **Loại:** truyện gốc nhiều arc, crossover KHR × JJK × BSD trong một thế giới "chủ thần" (vô hạn lưu).

## Mục tiêu

Lần chạy thử thứ hai của `story-studio` 0.21.2 trên cùng ý tưởng, theo quy trình truyện mới của [[story-pipeline]] §2, bắt đầu từ bước 1.

## Nguyên tắc bất di bất dịch

- **Chỉ hai đầu vào:** thiết lập Aurel gửi 09/12/2026 ([[thiet-lap-20261209-note]]) và `Database/Fandom/` (KHR, JJK, BSD). **Không đọc** project `TRIAD_khr-jjk-bsd` cũ: hai bản phải so được với nhau. Ngoại lệ duy nhất: thiên sư theo thiết lập cũ ([[thien-su-cu-note]], Aurel 09/12/2026).
- Phiên phản biện tự đặt câu hỏi; không ghi sẵn điểm phản biện ([[quyet-dinh-vai-tro-phan-bien]]).
- Mọi quyết định nội dung là của Aurel. Phần AI đề xuất ghi `authority: ai` hoặc để trong `questions/` cho tới khi Aurel chọn.
- Two-Gate: không viết văn chương trước khi Aurel duyệt dàn ý.

## Universe được phép đọc

- [[_KHR-MOC]] · [[_JJK-MOC]] · [[_BSD-MOC]]

## Tiến độ theo [[story-pipeline]] §2

| Bước | Việc | Trạng thái |
|---|---|---|
| 1 | Ý tưởng → `premise` | xong 09/12/2026: [[spark]], [[premise]], [[quyet-dinh-tuoi-mo-dau]], 5 câu hỏi mở trong `05_Management/questions/` |
| 2 | Cốt truyện thô, đích kết | xong 09/12/2026: cốt truyện thô trong [[premise]]; [[ending-target]]: E1, bỏ bốn chỗ bù |
| 3 | Dòng sự kiện | xong 09/12/2026: 36 sự kiện `planned` trong `03_Development/timeline/`, lớp Planning của [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/03_Development/maps/TRIAD2-story-map|story map]]; Aurel đã duyệt |
| 4 | Nhân vật và quan hệ | lô 1 (dàn nhân vật) 09/12/2026: năm hồ sơ, sáu note quan hệ (thêm ba ngày 10/12), [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/03_Development/maps/TRIAD2-character-map|character map]]; Aurel duyệt tạm 10/12/2026. Lô 2–4 soạn trọn 09/12/2026 (4 note luật thế giới, 3 địa điểm, 2 tổ chức, 5 bí mật, 12 móc truyện, xem [[TRIAD2-MOC]]): Aurel duyệt cả ba lô 10/12/2026 (kẻ cướp ba lô không bắt buộc trong liên minh). Phản biện bước 4 xong 10/12/2026: [[phan-bien-buoc-4]]; phiên sửa theo phản biện, Aurel duyệt tạm cùng ngày ("tạm thời chưa thấy vấn đề, sẽ điều chỉnh sau khi thấy vấn đề trong quá trình viết"). Còn 9 câu nhóm 3 chờ Aurel |
| 5 | Khung ba hồi, dàn ý arc | 10/12/2026, Aurel duyệt tạm: [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/03_Development/structure/three-act-outline|three-act-outline]]; dàn ý cấp arc của arc 1 [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/03_Development/arcs/arc-01-sang-loc|arc-01-sang-loc]], dùng lựa chọn tạm cho 3.1, 3.3, 3.4 |
| 6 | Chương 1 | 10/12/2026, bản nháp, chưa chốt: ý chính [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/04_Manuscript/chapters/arc-01/ch01/ch01-y-chinh|ch01-y-chinh]] (Aurel bỏ dàn ý chương); bản tiếng Việt ghép [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/04_Manuscript/chapters/arc-01/ch01/ch01-chapter-ghep|ch01-chapter-ghep]] và năm bản thử tiếng Anh, tiếng Trung, tất cả đã qua phản biện ([[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/05_Management/phan-bien-ch01|phan-bien-ch01]]). Chờ Aurel chọn ngôn ngữ và bản: [[05_Evasion/01_Oeuvre/Studio/Original/TRIAD2_khr-jjk-bsd/05_Management/viec-mo|viec-mo]] TR2-01, TR2-02 |
