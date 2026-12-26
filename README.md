# No Mending & Infinity (Fabric 1.20.1)

Mini-mod Fabric thuần Mixin (không cần Fabric API) chặn `minecraft:mending` và `minecraft:infinity`:
- Không roll ra ở bàn phù phép, câu cá, rương loot và dân làng `ArcherVillagers.sellEnchanted`.
- Không xuất hiện trong giao dịch sách của thủ thư (Librarian).
- Không ép được qua đe (`isAcceptableItem`) hoặc qua `EnchantmentHelper.set`, `ItemStack.addEnchantment`, `EnchantedBookItem.addEnchantment`.

## Cách build trực tiếp trên GitHub Actions
1. Tạo một repository mới trên GitHub (ví dụ `no-mending-infinity`).
2. Giải nén file zip này và đưa toàn bộ file/thư mục (bao gồm cả `.github/workflows/build.yml`) lên **thư mục gốc** của repo.
   - Nếu upload qua giao diện web GitHub: nhớ bật hiện file ẩn (hoặc dùng **Add file → Create new file**, đặt tên `.github/workflows/build.yml` rồi dán nội dung file đó vào).
   - Nếu dùng git CLI:
     ```bash
     git init
     git add .
     git commit -m "Initial commit"
     git branch -M main
     git remote add origin <URL_REPO_CUA_BAN>
     git push -u origin main
     ```
3. Mở tab **Actions** trên GitHub → chọn workflow **Build Fabric Mod** (nếu chưa tự chạy thì bấm **Run workflow**).
4. Sau khi build xong (dấu tích xanh), bấm vào lần chạy đó → mục **Artifacts** → tải **`no-mending-infinity-1.20.1`** về giải nén lấy file `no-mending-infinity-1.0.0.jar`.

## Bước cấu hình đi kèm
1. Bỏ `no-mending-infinity-1.0.0.jar` vào thư mục `mods/` của server (khuyến nghị cài cả trên client để hiển thị UI đe khớp).
2. Xóa `Bountiful-6.0.4+1.20.1-fabric.jar` khỏi `mods/` (và xóa `config/bountiful/` nếu có).
3. Trong `config/archers/tweaks.json`, đổi `"enable_infinity_for_crossbows": true` thành `false`.
4. Mod chặn sinh/ép mới; giao dịch hoặc đồ cũ đã lưu trong NBT của map trước khi cài mod sẽ không tự mất.
