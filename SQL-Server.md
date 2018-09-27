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