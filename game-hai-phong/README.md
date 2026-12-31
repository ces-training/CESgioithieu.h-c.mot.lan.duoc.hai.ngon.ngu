# Game hai phòng (bản chơi thử)

Game cho ba mẹ của CES: Phòng 1 nhận ra khí chất của con (9 món đồ, tuổi 3–7; tuổi 8–10 và 11–15 có 12 khoảnh khắc riêng, tranh ở `tranh/lon/`), Phòng 2 thử lại 4 câu chuyện, mỗi chuyện 3 cảnh. Chơi 1 đến 4 lượt.

- Chơi: https://ces-training.github.io/CESgioithieu.h-c.mot.lan.duoc.hai.ngon.ngu/game-hai-phong/
- Bản cho người thử, có nút "Đi nhanh": thêm `#thu` vào cuối đường dẫn.
- Toàn bộ game nằm trong `index.html`; tranh ở `tranh/`, sao chép từ kho nhân vật và cảnh của CES. Nhạc và tiếng động do mã tạo ra. Câu mở đầu và lời giới thiệu ở `tieng/`, đọc bằng giọng máy VieNeu-TTS (giấy phép Apache 2.0).
- Lời thoại Phòng 2 ở biến `STO`, câu hỏi Phòng 1 ở biến `Q`.
- Tên bé, câu trả lời về con và tiến độ chỉ lưu trên máy người chơi (localStorage), không gửi đi đâu.
- Game đếm ẩn danh nhóm tuổi đã chọn, các màn đã mở và hai câu góp ý (hàm `ev`), để biết chỗ nào khó chơi. Người chơi tắt được ở màn bìa. Mở với `#thu` thì không đếm.
- Bảo mật: thẻ Content-Security-Policy ở đầu trang chỉ cho đúng đoạn mã của game chạy (dấu sha256) và chỉ cho gửi về kho đếm ẩn danh. Sửa mã trong `index.html` bằng tay thì phải tính lại dấu, nếu không game không chạy.
- `goi-hoc/`: trang gói học. Game chỉ mời sang đây khi mở bằng `#khach` (đóng vai khách) hoặc `#thu` (người thử, có nút "Đi nhanh"), cho tới khi có tài khoản nhận tiền thật.
- Màn cuối `tiep()` mời ba mẹ vào nhóm Mẹ nhàn, con giỏi và đọc thử một trang tài liệu tư vấn đúng tuổi con (`trang()`, lời lấy từ ba bản Hiểu con, ở bên con). Nút cuối nhắn page, game không thu tiền.
- Không thêm ô hỏi số điện thoại, email vào game. Ba mẹ muốn liên hệ thì nhắn page.
- `phien-ban.txt` phải trùng với `VER` trong `index.html`; đổi cả hai mỗi lần sửa thì máy người chơi tự tải bản mới.
- Kết quả khí chất là gợi ý tự soạn, chưa kiểm định, không phải chẩn đoán.
- Trang đang đặt `noindex` để chưa hiện trên Google trong lúc chơi thử.
- `hieu-con-3-phut/`: trang hỏi nhanh cho ba mẹ có con 4–10 tuổi (không phải game), dùng để gửi mời ba mẹ. Trang không lưu, không tự gửi câu trả lời; ba mẹ tự bấm gửi tấm thẻ qua Messenger. Ảnh `chia-se.jpg` là ảnh hiện khi dán link lên Facebook, Zalo.
- `khi-chat-cua-con/`: bài hỏi khoảng 1 phút, ba trang (hai trang hỏi, trang ba là bản đồ khí chất và ô xin sách PDF). Chỉ khi ba mẹ đánh dấu đồng ý và bấm nhận sách thì trang mới gửi tên, Zalo, nhóm tuổi, điều đang vướng, kết quả các nét về kho `game_hp.xin_sach`. Thêm `?k=a1` vào link để biết khách từ nhóm nào.
