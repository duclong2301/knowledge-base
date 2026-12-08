# Unity Project Structure

> Cấu trúc thư mục chuẩn cho project Unity mobile, theo [Production Asset Standard (ZPAS v3.0)](asset-standard.md).

## Vì sao phải "đóng băng" cấu trúc

Với project Unity mobile, cấu trúc thư mục không chỉ để gọn mắt. Nó quyết định:

- **Addressables / AssetBundle groups**: chia nhóm theo vùng hoặc theo loại diễn ra gần như tự động.
- **Version control**: ít conflict hơn khi nhiều người cùng làm một module.
- **Thời gian compile**: tách `Scripts/` để chia Assembly Definition (`.asmdef`).

Cấu trúc dưới đây là cố định; chỉ thêm category/module mới bên trong, không đổi các nhánh gốc.

## Cây thư mục tổng thể

```
Assets/
├── _Production/                 # Vùng sản xuất chính (ZPAS core)
│   ├── Arts/                    # Đồ họa, chia theo thực thể cha (Parent)
│   │   ├── Vehicles/            # Category: xe
│   │   ├── Characters/          # Category: nhân vật
│   │   ├── Environments/        # Category: môi trường
│   │   ├── Buildings/           # Category: công trình
│   │   ├── Props/               # Category: đồ vật nhỏ
│   │   └── Commons/             # Nguyên liệu dùng chung
│   │       ├── Materials/       # Material cơ bản (shadow, placeholder)
│   │       ├── Textures/        # Noise, gradient, brush
│   │       ├── Shaders/         # Toàn bộ shader của project
│   │       └── Animations/      # Rig và animation dùng chung
│   │
│   ├── Fonts/                   # Font của game (tối đa 2 loại)
│   │
│   ├── UI/                      # Giao diện, chia theo module chức năng
│   │   ├── Main/                # Sảnh
│   │   ├── Shop/                # Cửa hàng
│   │   ├── Gameplay/            # HUD, chỉ số trong trận
│   │   └── Commons/             # Icon, button dùng cho toàn bộ UI
│   │
│   ├── Scripts/                 # Code, chia theo kiến trúc logic
│   │   ├── Core/                # Base class, interface, handler gốc
│   │   │   ├── VehicleBase.cs
│   │   │   ├── IVehicle.cs
│   │   │   └── SensorHandler.cs
│   │   ├── Managers/            # Hệ thống toàn cục
│   │   │   ├── DataManager/
│   │   │   └── VehicleManager/
│   │   ├── Controllers/         # Điều khiển thực thể / tính năng
│   │   │   ├── Vehicle/
│   │   │   │   ├── VehicleController.cs
│   │   │   │   └── VehicleDamageController.cs
│   │   │   └── Character/
│   │   ├── UI/                  # Hành vi giao diện (UIPopupShop.cs…)
│   │   └── Data/                # ScriptableObject, DTO
│   │
│   ├── Audio/                   # Âm thanh, chia theo mục đích
│   │   ├── BGM/
│   │   ├── SFX/
│   │   └── Voice/               # Lồng tiếng (sẵn sàng localization)
│   │
│   ├── Localization/            # loc_text_*.csv, loc_voice_*
│   ├── VFX/                     # Prefab hiệu ứng dùng chung toàn game
│   └── Scenes/
│       ├── Production/          # Chỉ scene đưa vào build
│       └── Development/         # Sandbox, mỗi người một thư mục Dev_<Tên>/
│
├── Plugins/                     # Thư viện bên thứ 3 (không sửa)
│
├── Resources/                   # Chỉ khi thật sự dùng Resources.Load()
│   ├── Vehicles/
│   │   └── Vehicle_Lamborghini_Huracan/
│   │       ├── Vehicle_Lamborghini_Huracan.prefab
│   │       ├── vehicle_lamborghini_huracan_body_mat_clean.mat
│   │       └── vehicle_lamborghini_huracan_body_tex_albedo.png
│   ├── Characters/
│   │   └── Hero_Archer/
│   │       └── Hero_Archer.prefab
│   └── UI/
│       ├── Shop/
│       │   ├── UIPopupShop.prefab
│       │   └── ui_shop_btn_buy_spr_normal.png
│       └── Main/
│           └── UIMain.prefab
│
└── Settings/                    # URP, Addressables, Input Actions
```

## Quy tắc chính

| Quy tắc | Nội dung |
|---|---|
| **One Parent = One Folder** | Mesh, texture, material, animation, VFX, SFX riêng của một thực thể nằm chung một thư mục `Pascal_Snake_Case` mang tên nó |
| **Commons** | Asset bắt đầu được Parent thứ 2 dùng → chuyển vào `Arts/Commons/` và cập nhật tham chiếu |
| **Không tham chiếu chéo** | Parent này không được trỏ vào asset nằm trong thư mục Parent khác |
| **UI theo module** | `UI/Shop/` chứa `UIPopupShop.prefab` và sprite riêng của shop; script khớp tên ở `Scripts/UI/` |
| **Scene an toàn** | `Scenes/Development/` không bao giờ vào build release |
| **Resources** | Tránh nếu dùng được Addressables; nếu dùng thì giữ đúng cấu trúc Parent như trên |

Chi tiết đặt tên từng loại asset: [Production Asset Standard](asset-standard.md).

---

*Last updated: December 2026*
