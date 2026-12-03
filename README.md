Hãy tạo bộ mã dựng hành lang có mái che cho đồ án Thanh Đa. Dùng đơn vị mm. Sàn dài 12.000, rộng 3.000, dày 150. Lấy góc trái đầu hành lang làm gốc, trục X theo chiều dài, Y theo chiều rộng, mặt trên sàn ở Z = 0.  

Bố trí 3 cột tròn Ø160 dọc tim hành lang, tại X = 1.000, 6.000 và 11.000, cùng Y = 1.500. Cao độ đáy mái +3.200. Mái phẳng dày 120, vươn 400 ra cả bốn phía so với mép sàn.  

Tạo design.json chứa các kích thước và tọa độ. Viết draw_plan.py dùng ezdxf để xuất hanh_lang.dxf, có layer riêng cho sàn, cột, đường bao mái và kích thước. Thể hiện đường bao mái phía trên bằng nét đứt. Viết build_model.rb để chạy trong SketchUp Desktop, tạo các group có tên cho sàn, từng cột và mái. Cả hai script phải đọc cùng file design.json trong thư mục chứa script. Ghi cách chạy trên Windows vào README.md.
