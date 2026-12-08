# Production Asset Standard (ZPAS v3.0)

> Chuẩn asset cho project Unity mobile: đặt tên, kiến trúc thư mục, pipeline 2D/3D/UI/VFX/Audio và quy tắc automation.

| | |
|---|---|
| **Phiên bản** | 3.0 — Approved / Production-ready |
| **Áp dụng cho** | Unity Mobile: 2D, 3D, UI, VFX, Audio |
| **Người dùng** | Artist, Technical Artist, Developer, QA, Producer, Outsource |
| **Mục tiêu** | Tìm asset nhanh, automation ổn định, giảm technical debt |

> 💡 Trang này là **chuẩn bắt buộc** cho project production. Khi khác với [Naming Conventions](naming-conventions.md) (bộ tham khảo kiểu prefix `T_`, `SM_`, `CHAR_`…), làm theo trang này. Cấu trúc thư mục chi tiết: [Project Structure](project-structure.md).

## Tóm tắt nhanh

Mỗi asset phải trả lời được 3 câu: **thuộc Parent nào**, **là loại kỹ thuật gì**, **có biến thể / thuộc tính gì**.

> Ví dụ: cần model "đường 2 làn đi thẳng có rào chắn" → gõ `road_2_lane_straight_barrier`.

| Dùng cho | Casing | Ví dụ |
|---|---|---|
| Thư mục định danh, scene, entity prefab | `Pascal_Snake_Case` | `Vehicle_Honda_Civic` |
| C# class, prefab gắn 1:1 với code | `PascalCase` | `VehicleController.cs`, `UIPopupShop.prefab` |
| Texture, mesh, material, animation, audio | `lowercase_snake_case` | `vehicle_honda_civic_body_mesh.mesh` |
| Công thức sub-asset | `category_parent_part_type_property_variant_number` | `vehicle_honda_civic_body_tex_albedo_red_01` |
| Asset dùng chung | Chuyển vào `Commons/` khi Parent thứ 2 bắt đầu dùng | `_Production/Arts/Commons/Textures/noise_soft.png` |

---

## Vì sao cần chuẩn này

Khi project vượt khoảng **5.000 asset**, kiểu chia thư mục theo loại file (`Models/`, `Textures/`, `Materials/`) bắt đầu gây hại:

- mất dấu liên kết giữa mesh, texture và material của cùng một đối tượng;
- artist tốn nhiều thời gian chỉ để tìm file;
- developer khó viết tool tự động vì tên file không mang thông tin kỹ thuật.

ZPAS là một **kiến trúc dữ liệu**, không chỉ là bộ quy tắc đặt tên:

- **Ngôn ngữ chung**: artist, developer và QA gọi một asset bằng cùng một tên.
- **Fuzzy search**: gõ một từ khóa là ra toàn bộ "hệ sinh thái" của đối tượng.
- **Sẵn sàng automation**: tên file đủ token để `AssetPostprocessor` tự set import (nén texture, nén mesh, load type audio).
- **Ít nợ kỹ thuật**: chặn asset rác và asset trùng ngay từ lúc sản xuất.

**Parent-centric.** Thực thể cha (Parent) là trung tâm; mesh, texture, material, animation là "vệ tinh" của nó. Một Parent nằm trọn trong **một** thư mục mang tên nó, không tách texture một nơi, mesh một nơi.

> ℹ️ Lợi ích khi đóng gói Addressables / AssetBundles: kéo cả thư mục Parent vào một Group là đủ, mọi tham chiếu đi kèm.

---

## Ba loại casing

Sai casing là vi phạm nặng; linter sẽ từ chối.

| Casing | Dạng | Áp dụng | Lý do |
|---|---|---|---|
| **Pascal_Snake_Case** (identity) | `Word_Word_Word` | Thư mục, scene, entity prefab (có nhiều biến thể) | Nổi bật trong Project window → nhận ra ngay "thực thể" hay "vùng" |
| **PascalCase** (logic) | `WordWordWord` | C# class, file `.cs`, prefab gắn 1:1 với code | Khớp chuẩn C# của Microsoft/Unity, IntelliSense và tìm script mượt |
| **lowercase_snake_case** (material) | `word_word_word` | Mọi sub-asset: texture, mesh, material, animation, audio | "Lùi về nền" cạnh prefab, artist tập trung vào file điều khiển chính |

Ví dụ: `Vehicle_Lamborghini_Huracan`, `Environment_Forest_North` · `VehicleController.cs`, `UIPopupShop.prefab` · `vehicle_lamborghini_huracan_tex_albedo`.

---

## Công thức đặt tên atomic

Mọi sub-asset trong thư mục Parent dùng công thức sau, để tool tách tên thành biến:

```
category_parent_part_type_property_variant_number
```

| Token | Trả lời câu hỏi | Ví dụ |
|---|---|---|
| `category` | Thuộc nhóm nào? | `vehicle`, `building`, `character`, `environment`, `ui` |
| `parent` | Thuộc thực thể nào? Phải khớp tên thư mục Parent (viết thường) | `lamborghini_huracan`, `apartment_a` |
| `part` | Bộ phận nào? | `body`, `wheel`, `door`, `frame` |
| `type` | Loại kỹ thuật (infix — **chìa khóa cho automation**) | xem bảng dưới |
| `property` | Thuộc tính kỹ thuật | `albedo`, `normal`, `orm`, `clean`, `dirty` |
| `variant` | Biến thể | `a`, `b`, `red`, `blue`, `winter`, `gold` |
| `number` | Số thứ tự, luôn 2 chữ số | `01`, `02` |

Bỏ token không cần (ví dụ không có `variant` thì bỏ), nhưng **giữ đúng thứ tự**.

### Type infix

| Infix | Loại |
|---|---|
| `mesh` | Mesh 3D |
| `tex` | Texture |
| `mat` | Material |
| `spr` | Sprite |
| `ani` | Animation clip (`.anim`) |
| `anm` | Animator controller (`.controller`) |
| `vfx` | Hiệu ứng gắn với Parent |
| `sfx` / `bgm` | Âm thanh hiệu ứng / nhạc nền |
| `so` | ScriptableObject data |

### Dấu gạch dưới

`_` là **dấu phân tách dữ liệu**. Không dùng `__` (gạch dưới kép), không để `_` ở đầu hoặc cuối tên file.

---

## 3D: model & mesh

### File nguồn Blender

- Tên file `lowercase_snake_case`: `vehicle_lamborghini_huracan.blend`.
- Dọn hierarchy trước khi save: xóa Empty, Camera, Light thừa.
- Đặt tên mesh object **bên trong** file theo ZPAS — Unity giữ tên này khi import. Không để `Cube.001`, `Cylinder.05`.

### Mesh

Khi extract mesh thành file `.mesh` riêng:

- casing `lowercase_snake_case`;
- hậu tố LOD viết **HOA** `LOD` để tách khỏi phần mô tả.

| | |
|---|---|
| ✅ Đúng | `vehicle_lamborghini_huracan_body_mesh_LOD0.mesh` |
| ❌ Sai | `vehicle_lamborghini_huracan_body_mesh_lod0.mesh` |

### Import tự động (theo token `_mesh`)

- **Mesh Compression**: Medium/High tùy khoảng cách camera dự kiến.
- **Read/Write Enabled**: mặc định **Off** để tiết kiệm RAM; chỉ bật khi cần Mesh Collider hoặc biến dạng mesh bằng code.

---

## Texture & material (PBR)

### Hậu tố kênh texture

| Hậu tố | Nội dung | Import |
|---|---|---|
| `_albedo` | Màu gốc (base color) | sRGB **On** |
| `_normal` | Độ lồi lõm | sRGB **Off**, Texture Type = Normal Map |
| `_orm` | Gộp 3 kênh: **R** = Ambient Occlusion, **G** = Roughness, **B** = Metallic (tối ưu mobile) | sRGB **Off** |

### Nén texture cho mobile

- **Format**: ưu tiên ASTC.
- **Kích thước**: lũy thừa của 2 (512, 1024, 2048).
- **Mipmaps**: mặc định **Off** cho cả 3D và UI; với game 3D chất lượng cao thì test bật cho môi trường.

### Material

- Công thức: `category_parent_part_mat_property` → `vehicle_lamborghini_huracan_body_mat_glossy`.
- Material dùng cho nhiều Parent → chuyển vào `Commons/Materials/`, tên dạng `common_glossy_black_mat`.

---

## 2D & UI

UI có rất nhiều asset nhỏ; không quản lý chặt là loạn ngay.

### Sprite & icon

Asset UI luôn bắt đầu bằng `ui_` để tách khỏi texture 3D khi tìm kiếm.

- Icon: `ui_icon_settings`, `ui_icon_shop_gold_pack`
- Thumbnail: `ui_map_forest_night_thumb`

### Trạng thái nút

Tên sprite chứa state để gắn tự động vào component `Button`:

```
ui_button_settings_normal
ui_button_settings_pressed
ui_button_settings_disabled
ui_button_settings_hover
```

### Bar & toggle

- Bar tách nền và phần chạy: `ui_hud_bar_hp_background`, `ui_hud_bar_hp_fill`.
- Toggle có `on` / `off`: `ui_toggle_settings_on`, `ui_toggle_settings_off`.

### Sprite Atlas

- Đóng sprite vào atlas để giảm draw call.
- Tên: `ui_atlas_[category]_[function].spriteatlas` → `ui_atlas_ingame_hud`, `ui_atlas_ingame_control`.
- UI Manager tìm atlas theo tên để load động.

---

## Animation & VFX

### Animation

| Loại | Công thức | Ví dụ |
|---|---|---|
| Clip (`.anim`) | `category_parent_part_ani_action` | `vehicle_lamborghini_huracan_door_ani_open` |
| Controller (`.controller`) | `category_parent_anm_role` | `vehicle_lamborghini_huracan_anm_main` |

Nhiều Parent dùng chung một rig → animation đặt ở `Commons/Animations/Vehicle_Common/`.

### VFX

| Cấp | Mô tả | Vị trí | Casing | Ví dụ |
|---|---|---|---|---|
| **Internal** | Gắn cố định vào đối tượng (khói ống xả, lửa đèn) | Trong thư mục Parent | `lowercase_snake_case` | `vehicle_lamborghini_huracan_vfx_exhaust_smoke` |
| **Global** | Dùng chung toàn game (nổ, bụi, va chạm) | `_Production/VFX/` | `Pascal_Snake_Case` (prefab độc lập) | `Explosion_Fire_Large`, `Impact_Metal_Sparks` |

---

## Audio & localization

### Audio

| Loại | Infix bắt buộc | Ví dụ | Load Type tự động |
|---|---|---|---|
| SFX | `_sfx_` | `vehicle_lamborghini_huracan_sfx_engine_loop` | Decompress On Load (độ trễ thấp) |
| BGM | `bgm_` / `_bgm_` | `bgm_race_rock_fast_01` | Compressed In Memory hoặc Streaming (tiết kiệm RAM) |

### Localization

Mọi tài nguyên ngôn ngữ (text, voice) đặt ở `_Production/Localization/`.

| Loại | Công thức | Ví dụ |
|---|---|---|
| File text | `loc_text_[language_code].csv` | `loc_text_vi.csv` |
| Voice | `loc_voice_[char]_[line_id]_[language_code]` | `loc_voice_hero_intro_01_vi.wav` |

---

## One Parent = One Folder

Đây là lõi của ZPAS. Ví dụ Parent xe Lamborghini Huracan tại `_Production/Arts/Vehicles/Vehicle_Lamborghini_Huracan/`:

```
Vehicle_Lamborghini_Huracan/
├── Vehicle_Lamborghini_Huracan.prefab               # Entity prefab (Pascal_Snake)
├── vehicle_lamborghini_huracan.blend                # Model nguồn
├── vehicle_lamborghini_huracan_body_mesh_LOD0.mesh  # Mesh extract
├── vehicle_lamborghini_huracan_body_mesh_LOD1.mesh  # Mesh theo LOD
├── vehicle_lamborghini_huracan_body_tex_albedo.png  # Màu
├── vehicle_lamborghini_huracan_body_tex_normal.png  # Normal
├── vehicle_lamborghini_huracan_body_tex_orm.png     # AO/Roughness/Metallic
├── vehicle_lamborghini_huracan_body_mat_clean.mat   # Material sạch
├── vehicle_lamborghini_huracan_body_mat_dirty.mat   # Material bẩn
├── vehicle_lamborghini_huracan_anm_main.controller  # Animator
├── vehicle_lamborghini_huracan_door_ani_open.anim   # Mở cửa
└── vehicle_lamborghini_huracan_sfx_engine_low.wav   # Âm thanh riêng
```

### UI: chia theo module, không theo Parent

UI chia theo module chức năng, nhưng prefab ↔ code vẫn khớp 1:1. Ví dụ module Shop:

- Thư mục: `_Production/UI/Shop/`
- Prefab: `UIPopupShop.prefab` (PascalCase, gắn code)
- Script: `_Production/Scripts/UI/UIPopupShop.cs`
- Sprite chỉ dùng cho shop (`ui_shop_btn_buy_spr_normal.png`) nằm ngay trong `UI/Shop/`.

### Commons: ngoại lệ có kiểm soát

Khi một asset (ví dụ `noise_soft_tex_01.png`) bắt đầu được Parent thứ 2 dùng, Lead Artist chuyển nó ngay vào `_Production/Arts/Commons/Textures/` và cập nhật tham chiếu.

> ⚠️ **Cấm tham chiếu chéo giữa các thư mục Parent.** Xe Ferrari không được dùng texture nằm trong thư mục xe Lamborghini — xóa thư mục Lamborghini là Ferrari bị "Missing Texture".

### Scenes

- `Scenes/Production/`: chỉ scene được đưa vào build.
- `Scenes/Development/`: mỗi người một thư mục con (`Dev_<Tên>/`) để test thoải mái. Thư mục này không bao giờ vào build release.

---

## Kiến trúc code: Manager / Controller / Handler

| Lớp | Vai trò | Ví dụ |
|---|---|---|
| **Manager** | Hệ thống toàn cục, sống suốt phiên chơi (thường là singleton) | `GameManager` (vòng đời Init/Play/End), `UIManager` (stack màn hình & popup), `AdsManager` (cổng duy nhất tới SDK quảng cáo), `DataManager` (save/load, sync cloud) |
| **Controller** | Logic của một thực thể hoặc một tính năng | Entity: `VehicleController`, `PlayerController` · Feature: `ShopController`, `InventoryController`, `DailyRewardController` |
| **Handler** | Hành vi con tách ra khi Controller quá lớn | `VehicleController` sở hữu `VehiclePhysicsHandler`, `VehicleAudioHandler`, `VehicleVFXHandler` |

---

## Mirror mapping: asset ↔ code

| Kiểu | Dùng cho | Asset | Code | Quy tắc |
|---|---|---|---|---|
| **Logic-linked (1:1)** | UI, ad controller, hệ thống đặc thù | `UIPopupShop.prefab` | `UIPopupShop.cs` | Tên khớp 100% (trừ đuôi). Gõ `UIPopupShop` ra cả prefab lẫn script |
| **Identity-logic (nhiều:1)** | Gameplay: nhân vật, xe | `Vehicle_Lamborghini_Huracan.prefab` | `VehicleController.cs` | Prefab mang danh tính, code mang vai trò |

---

## Ví dụ theo thể loại game

### Racing

```
Arts/Vehicles/Vehicle_Lamborghini_Huracan_2026/
├── Vehicle_Lamborghini_Huracan_2026.prefab
├── vehicle_lamborghini_huracan_2026_body_mesh_LOD0.mesh
├── vehicle_lamborghini_huracan_2026_body_mat_clean.mat
├── vehicle_lamborghini_huracan_2026_body_tex_albedo.png
└── vehicle_lamborghini_huracan_2026_sfx_engine_loop.wav
```

- Mọi xe (Lamborghini, Ferrari, Porsche…) dùng chung `VehicleController.cs`.
- Hiệu ứng nitro `vehicle_lamborghini_huracan_2026_vfx_nitro` được `VehicleVFXHandler.cs` load động theo tên Parent.
- Gõ `vehicle` ra toàn bộ xe; gõ `lamborghini` ra riêng asset của xe đó.

### Simulation (xây dựng modular)

- Thư mục: `Arts/Buildings/Building_Apartment_A/`
- Data: `building_apartment_a_stats_so.asset`
- `BuildingController.cs` nhận `BuildingStatsSO` để hiện giá xây và dân số.
- Tên `.asset` khớp thư mục → artist tạo tòa nhà mới chỉ bằng cách nhân bản thư mục và đổi tên.

### Puzzle (match-3, block)

- Tên: `block_gem_blue_spr_icon`, `block_gem_red_spr_icon`.
- `GridManager.cs` giữ ma trận dữ liệu; `BlockController.cs` lo hiệu ứng nổ và rơi.
- Gõ `block gem` ra toàn bộ màu viên ngọc → dễ kiểm soát bảng màu.

---

## QC, automation & tài liệu

### Từ bị cấm

> ⚠️ Không dùng trong tên asset production (file nháp cá nhân thì được):
> `final`, `new`, `temp`, `test`, `demo`, `abc`, `fix`, `backup`, `old`, `copy`, `latest`, `fix_final`

Những từ này không mô tả gì về kỹ thuật và mất nghĩa rất nhanh. Scene test đặt trong `Scenes/Development/` thay vì đặt tên `test`.

### Linter & postprocessor

- **Naming linter**: quét project mỗi lần commit. Sai casing ở prefab, có `_` trong tên class, có từ cấm hoặc sai folder mapping → CI báo lỗi và **chặn merge**.
- **Texture postprocessor**: tự ép ASTC và tắt sRGB cho file có hậu tố `_normal` / `_orm`.

### Đặt tên tài liệu

```
PROJECT_DocType_Topic_vVersion_Language
```

Ví dụ: `ZPAS_Manual_v3.0_VN.pdf`. Project kéo dài nhiều năm, người mới vẫn tìm được bản tài liệu mới nhất.

---

## Checklist áp dụng

| Hạng mục | Kiểm tra | Đạt khi |
|---|---|---|
| Naming | Không có từ cấm | `final`, `temp`, `old`, `copy`, `fix_final`… không có trong asset production |
| Casing | Đúng casing theo vai trò | Folder/entity = `Pascal_Snake_Case`, code = `PascalCase`, sub-asset = `lowercase_snake_case` |
| Parent folder | Không tham chiếu chéo giữa các Parent | Asset dùng chung đã nằm trong `Commons/` |
| Texture | Hậu tố đúng kênh | `_albedo` sRGB On; `_normal` / `_orm` sRGB Off |
| Mesh | LOD đúng quy ước | `LOD0`, `LOD1` viết hoa |
| UI | Sprite có module và state | `ui_button_shop_buy_pressed.png` |
| Audio | Có infix mục đích | `_sfx_` hoặc `bgm_` |
| Automation | Tên đủ token cho postprocessor | `_tex_normal`, `_tex_orm`, `_sfx_`, `bgm_` |

> 💡 **CI gate khuyến nghị**: chạy naming linter trước khi merge. Lỗi casing, từ cấm hoặc folder mapping thì CI chặn merge, không để lọt vào production.

---

*Nguồn: Zendios Production Asset Standard (ZPAS) v3.0, 2026 — viết lại và bổ sung cho knowledge base.*
*Last updated: December 2026*
