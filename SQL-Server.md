** Lưu ý: mọi thao tác phải xử lý dưới DB và Client rồi mới đến Controller(giảm tải cho server).
* Dùng "Group by" thay thế "Distinct"
* Dùng ">< =" thay thế "between, and"
* Dùng IsNull để check các giá trị có thể null(join bảng lấy chính xác các record)
* Update/Delete: 2 bảng có quan hệ với nhau(cha - con)
    1. Update: Tb_cha trước, Tb_con sau
    2. Delete: Tb_con trước, Tb_cha sau
* Update: tạo View hoặc bảng tạm lưu dữ liệu đầu vào cho bảng con (parent - child), Join bảng parent - child - #tmp:
    1. Delete: những record có dưới bảng con nhưng ko có trong bảng #tmp
    2. Update: những record có trong bảng con và trên bảng #tmp
    3. Insert: những bảng ghi ko có dưới bảng con nhưng lại có trong bảng #tmp
* 2 cách để sắp xếp và lấy ra danh sách cây thư mục (parent - child):
    1. Insert 2 bảng tạm #TMP_PARENT và #TMP_CHILD(item_id, parent_id)
       1. #TMP_PARENT: gán item_id cho parent_id, set column isParent = 1
       2. #TMP_CHILD: set column isParent = 0
       3. Join 2 bảng lại với nhau và sort, ta insert vào bảng tạm #TMP_DATA
    2. Xử lý trên controller
* Tránh convert ngầm (implicit) where item.id = '1' trong khi item.id kiểu integer mà so sánh với string.
    1. dùng hàm chuyển đổi như: CAST, CONVERT.
* Lệnh Delete và Truncate:
    1. Delete xóa theo điều kiện
    2. Truncate xóa toàn bộ record
* Default value: string-> space(0), int->0, date-> SYSDATETIME().