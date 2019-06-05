
DROP TABLE [dbo].[AssessmentBatch]
GO
/****** Object:  Table [dbo].[AssessmentBatch]    Script Date: 2017/10/08 9:07:06 *****
--*  更新日/create date			:	2018/10/08                  
--*　更新者/creater				:	
*/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

SET ANSI_PADDING ON
GO

CREATE TABLE [dbo].[AssessmentBatch](
	[batch_id] [int] NOT NULL,
	[batch_nm] [nvarchar](200) NOT NULL,
	[batch_from] [date] NOT NULL,
	[batch_to] [date] NOT NULL,
	[batch_unit] [int] NOT NULL,
	[created_at] [datetime2](7) NULL,
	[created_by] [nvarchar](10) NULL,
	[updated_at] [datetime2](7) NULL,
	[updated_by] [nvarchar](10) NULL,
	[deleted_at] [datetime2](7) NULL,
	[deleted_by] [nvarchar](10) NULL,
	[deleted_flag] [bit] NOT NULL,
 CONSTRAINT [PK_Assessment] PRIMARY KEY CLUSTERED 
(
	[batch_id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO

SET ANSI_PADDING OFF
GO


==========================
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
* Can not connect to server: services.msc
    1. start : SQL SERVER
    2. restart : SQL Vss Writter