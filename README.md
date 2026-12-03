# Hành lang Thanh Đa · CAD 2D và SketchUp 3D

## Mở ngay bản vẽ 2D

Giải nén toàn bộ ZIP vào cùng thư mục, ví dụ C:\DoAn\ThanhDa. Trong AutoCAD, mở hanh_lang.dxf, chọn tab Model. Nếu cần, gõ Z, Enter, E, Enter để xem toàn bộ. Bản vẽ theo mm, tỷ lệ hình học 1:1. Dùng Save As nếu cần DWG. Các layer gồm SAN, COT, MAI (nét đứt 120 mm, khoảng trống 60 mm) và KICH_THUOC.

## Xuất lại DXF sau khi sửa kích thước

Cài Python 3.10 trở lên trên Windows với Python Launcher. Trong File Explorer, mở thư mục chứa design.json, gõ cmd vào thanh địa chỉ và nhấn Enter. Chạy lần lượt:

```bat
py -m pip install ezdxf==1.4.5
py draw_plan.py
```

File hanh_lang.dxf được ghi lại cạnh script. Lưu bản sao riêng trước nếu đã chỉnh tay trong AutoCAD.

## Dựng mô hình SketchUp

1. Mở SketchUp Desktop, tạo model trống và chọn mẫu dùng millimeter.
2. Mở Extensions → Developer → Ruby Console. Dán lệnh sau và nhấn Enter, thay đường dẫn bằng thư mục đã giải nén nếu cần.

```ruby
load 'C:/DoAn/ThanhDa/build_model.rb'
```

3. Trong Outliner, mở group “Hành lang Thanh Đa” để chọn Sàn, Cột 01, Cột 02, Cột 03 hoặc Mái. Chọn File → Save As để lưu .skp.
4. Mỗi lần chạy sẽ thêm một group mới tại gốc mô hình. Khi thử phương án khác, hãy dùng model mới hoặc Undo lần dựng trước.

## Chỉnh phương án

Cả hai script đọc design.json cạnh chính script. Mọi kích thước dùng mm. Gốc (0,0,0) ở góc sàn trên mặt hoàn thiện. X theo chiều dài, Y theo chiều rộng, Z hướng lên.

- slab gồm chiều dài, rộng, dày và cao độ mặt trên. Sàn mẫu trải từ Z = −150 đến 0.
- columns.x lưu các tọa độ X. Tọa độ Y bằng chiều rộng sàn nhân centerline_y_fraction, mặc định 3.000 × 0,5 = 1.500 mm. Đường kính 160 mm.
- roof.bottom_z là cao độ tuyệt đối của đáy mái. Mái mẫu từ Z = 3.200 đến 3.320, vươn 400 mỗi bên.
- Kiểm tra bằng DIST trong AutoCAD hoặc Tape Measure trong SketchUp. Sàn 12.000 × 3.000, mái 12.800 × 3.800, hai nhịp tim cột đều 5.000 mm.
