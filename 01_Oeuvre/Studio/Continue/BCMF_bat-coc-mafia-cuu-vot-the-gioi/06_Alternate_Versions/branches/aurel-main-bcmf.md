---
id: branch.BCMF.aurel-main-bcmf
type: branch
scope: branch
lane: personal
project: BCMF
branch: aurel-main
canon_layer: branch_locked
status: active
inherits:
  from_project: BCMF
  up_to_chapter: "ch24"
preserve: [characterization, giong-van-tac-gia, phan-biet-cung-ten, thu-tu-su-kien-ch1-24, thu-tu-hai-phan-conan-truoc-bsd-sau, khung-xem-anh, hop-dong-crossover]
allowed_expansion: [new_arc, new_chapter, tra-phuc-but-tac-gia-da-neu, mo-rong-canon-o-cho-van-ban-im-lang]
forbid: [overwrite_original_chapters, contradict_fic_explicit, contradict_author_confirmed, gia-loi-cuoi-chuong-cua-tac-gia, dung-ban-convert-lam-chuan-giong-van]
aliases: ["hop dong nhanh BCMF", "nhanh chinh BCMF", "branch contract BCMF", "aurel-main BCMF"]
related: ["[[BCMF]]", "[[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/00_Overview/drop-point|drop-point-bcmf]]", "[[crossover-bcmf]]", "[[watch-frame-bcmf]]", "[[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/02_Story_Bible/style/hard-rules|hard-rules]]", "[[phan-biet-cung-ten-bcmf]]", "[[h-tien-conan-hau-bsd-bcmf]]", "[[qd-viet-tieng-trung-bcmf]]"]
source:
  type: user_input
  ref: "Aurel duyệt 28/09/2026 qua AskUserQuestion theo khuôn nhánh aurel-main; duyệt nguyên văn"
authority: user
confidence: 1.0
always_load: true
tags: [d/fanfic, k/rule, p/personal]
last_updated: 2026-12-07
---

# Hợp đồng nhánh: aurel-main

> ✅ **Aurel duyệt nguyên 28/09/2026.**
> Writer và Planner **phải** nhận file này trong mọi tác vụ thuộc nhánh. `forbid` là ràng buộc cứng.

## Nhánh này để làm gì

Nhánh chính: viết tiếp 《绑架一个黑手党来拯救世界》 **bằng tiếng Trung** ([[qd-viet-tieng-trung-bcmf]]) từ điểm dừng ch24,
trung thành với ý đồ tác giả ningshijiu như văn bản và văn án thể hiện.

## Giữ nguyên

- Tính cách nhân vật như ch1–24.
- Giọng văn tác giả — [[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/02_Story_Bible/style/hard-rules|hard-rules]], [[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/02_Story_Bible/style/targets|targets]], [[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/02_Story_Bible/style/signature|signature]].
- Phân biệt thực thể cùng tên — [[phan-biet-cung-ten-bcmf]].
- Thứ tự sự kiện ch1–24 — [[master-bcmf]].
- **Thứ tự hai phần tác giả hứa: 柯南篇 trước, 文野篇 sau** — [[h-tien-conan-hau-bsd-bcmf]].
- Hai hợp đồng — [[crossover-bcmf]], [[watch-frame-bcmf]].

## Được mở rộng

- Arc, chương mới.
- Trả các phục bút tác giả **đã tự nêu** — [[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/00_Overview/drop-point|drop-point-bcmf]] §5.
- Lấp chỗ canon mà văn bản **im lặng**, theo `Database/Fandom/`. Chỗ văn bản đã nói thì văn bản thắng.

## Cấm

- Sửa bất cứ gì trong `sources/`.
- Mâu thuẫn fact `fic_explicit` hoặc `author_confirmed`.
- **Giả làm lời cuối chương của tác giả** (`————————` + lời tác giả) — [[05_Evasion/01_Oeuvre/Studio/Continue/BCMF_bat-coc-mafia-cuu-vot-the-gioi/02_Story_Bible/style/signature|signature]] §8.
- **Dùng bản convert làm chuẩn giọng văn** — chỉ nguyên văn.

## Chỗ cần Aurel xem kỹ

- **Lệch canon:** hợp đồng này **không cấm** lệch canon. Theo precedence, `fic_explicit` thắng `official_canon`;
  tác giả đã lệch nhiều lần ([[20260928-crosscheck-canon-bcmf]]). Muốn bám canon ở chỗ văn bản im lặng thì thêm vào `preserve`.
- **Thứ tự hai phần** đang nằm trong `preserve`. Nếu muốn xen BSD sớm, phải gỡ khỏi đây.

## Kế thừa chi tiết

Trường `inherits` đổi sang dạng map ngày 2026-12-07 (rà cấu trúc lô 2, [[04-lanes]] §2.3). Mốc `up_to_chapter` lấy từ chương nguồn cuối trong drop-point. Danh sách cũ, giữ nguyên văn:

- original-fic
