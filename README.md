# MuseTalk Singer Studio V5

Studio tiếng Việt để chuẩn bị video ca sĩ nhép miệng bằng [MuseTalk 1.5](https://github.com/TMElyralab/MuseTalk): chọn ảnh/video nhân vật, chọn nhạc, chỉnh thông số, rồi chạy thật trên GPU của Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/0398835428/musetalk-singer-studio-v5/blob/main/MuseTalk-Singer-Studio-V5.ipynb)

## Cách dùng nhanh

1. Mở `index.html` (hoặc GitHub Pages nếu đã bật) để xem trước nhân vật/nhạc và chỉnh thông số.
2. Bấm **Xuất notebook Colab** để tải `MuseTalk-Singer-Studio-V5.ipynb` đã chèn sẵn cài đặt của bạn.
3. Mở notebook đó trong Google Colab, chọn runtime GPU T4.
4. Chạy 6 bước theo thứ tự trong notebook:
   1. Kết nối GPU và Google Drive
   2. Cài đặt môi trường (Python 3.10 + PyTorch 2.0.1 + MuseTalk)
   3. Tải mô hình AI
   4. Chọn ảnh/video nhân vật và nhạc
   5. Nhép miệng từng đoạn
   6. Ghép MV, camera và tải xuống

Mô hình và kết quả được lưu trong Google Drive tại `MyDrive/MuseTalk-Singer-V2`, nên khi Colab ngắt kết nối bạn chỉ cần chạy lại bước 1–3, bước 4 tắt tải mới và giữ nguyên thông số, rồi chạy bước 5–6. Đoạn đã lưu hoàn chỉnh sẽ được bỏ qua.

## Lưu ý quan trọng

- **MuseTalk không đọc prompt chữ.** Nó chỉ vẽ lại miệng theo tiếng hát. Ô Prompt chuyển động và Negative trong bản V5 được lưu kèm hồ sơ dự án; thứ thật sự giữ khuôn mặt là `vung_mieng = "jaw"`, `le_vung_mieng = 10` và camera **Cố định**.
- Mặc định video dài **30 giây**, khung **16:9** (1280×720, 25fps). Có thể đổi sang **9:16** (720×1280).
- Nếu hết bộ nhớ GPU, giảm độ dài đoạn xuống 5 giây và batch xuống 1.
- Chất lượng 1080p là upscale từ bản dựng 720p.
- Trang `index.html` chỉ chuẩn bị dự án và xuất notebook; việc nhép miệng AI chạy trên Colab GPU, không chạy trong trình duyệt.

## Cấu trúc repo

| File | Mô tả |
| --- | --- |
| `MuseTalk-Singer-Studio-V5.ipynb` | Notebook Colab 6 bước (bản gốc V5) |
| `index.html` | Giao diện studio tĩnh: xem trước, chỉnh thông số, xuất notebook/cấu hình JSON |
| `README.md` | Tài liệu này |

## Nguồn

- MuseTalk: <https://github.com/TMElyralab/MuseTalk> (TMElyralab) — vui lòng tuân thủ giấy phép của dự án gốc và của các mô hình được tải trong notebook.
