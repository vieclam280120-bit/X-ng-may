# Xưởng May – Tổ hợp may mặc

Game quản lý xưởng may chạy ngay trên trình duyệt, không cần cài đặt. Bạn bắt đầu bằng một **tiệm may gia đình** tự tay làm mọi việc, rồi mở rộng thành xưởng, thuê công nhân, chia ca, bán hàng, xuất khẩu và xây dựng **tập đoàn quốc tế**.

> Bản thử nghiệm: các con số cân bằng (tiền, giá, xác suất) là ước lượng và sẽ còn được chỉnh. Mọi góp ý đều hữu ích.

## Chơi thế nào

- **Di chuyển:** phím mũi tên hoặc `WASD`, hoặc bấm/chạm vào sàn để nhân vật tự đi. Giữ `Shift` hoặc bấm đúp để chạy. Lăn chuột hoặc nút ＋ / － để phóng to, thu nhỏ.
- **Làm việc bằng tay:** đứng sát bàn hoặc máy (chấm đỏ chuyển xanh) để vận hành. `E` ngồi vào bàn quản lý. `Phím cách` tạm dừng.
- **Bảng điều khiển:** nút **☰ Bảng điều khiển** ở góc trên trái, bấm để xổ ra các mục: Vận hành, Tài chính, Con người, Thị trường, Tập đoàn, Công nghệ.
- **Thanh công cụ phía dưới:** tạm dừng, tốc độ (x1 đến x8), ngồi bàn, mái nhà, toàn màn hình, đặt lại dữ liệu.

## Cơ chế chính

- Một ngày trong game dài **24 giờ (06:00 → 06:00)**, chia **2 ca**: Ca 1 từ 06:00 (không tăng ca đến 14:00, tăng ca đến 18:00), Ca 2 từ 22:00 đến 06:00 (tăng ca từ 18:00). Công nhân ngoài giờ làm sẽ ra về.
- Giai đoạn đầu bạn tự cắt, may, đóng gói, xuất kho và bán hàng. Sau đó mua máy, thuê công nhân, mở thêm xưởng.
- Về sau: đơn hàng và hợp đồng, logistics, chuỗi cung ứng và giá nguyên liệu biến động, xuất khẩu, thương hiệu, đối thủ cạnh tranh, khu công nghiệp vệ tinh, công ty con, M&A, smart factory và chi nhánh quốc tế.
- Dữ liệu được lưu trong **trình duyệt của mỗi người chơi** (localStorage). Muốn chơi lại từ đầu, bấm nút **🗑 Đặt lại dữ liệu** (bấm hai lần).

## Đưa game lên mạng để bạn bè chơi (GitHub Pages)

1. Tải toàn bộ các file trong thư mục này lên repository (nhánh `main`).
2. Vào **Settings → Pages**. Ở **Build and deployment**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi **Save**.
3. Đợi khoảng 1 đến 2 phút. Link chơi sẽ có dạng `https://<tên-tài-khoản>.github.io/<tên-repo>/`.
4. Gửi link đó cho bạn bè. Repository cần ở chế độ **Public** thì Pages mới miễn phí cho mọi người truy cập.

## Cập nhật game

Mỗi lần có bản mới, chỉ cần thay file `index.html` trong repository (kéo thả file mới lên GitHub rồi **Commit changes**, hoặc dùng git):

```bash
git clone https://github.com/vieclam280-bit/X-ng-may.git
cd X-ng-may
# chép index.html mới vào thư mục này
git add .
git commit -m "Cập nhật game"
git push
```

GitHub Pages sẽ tự cập nhật sau vài phút.

## Cấu trúc

- `index.html`: toàn bộ game (HTML, CSS, JavaScript trong một file).
- `README.md`: tài liệu này.
- `CHANGELOG.md`: các thay đổi chính.
- `.nojekyll`: để GitHub Pages phục vụ file nguyên bản.
