DROP TABLE [dbo].[Example]
GO
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

SET ANSI_PADDING ON
GO

CREATE TABLE [dbo].[Example](
    [example_id] [int] NOT NULL,
    [example_nm] [nvarchar](50) NOT NULL,
    [position_id] [int] NOT NULL,
    [description] [nvarchar](200) NULL,
    [color] [nvarchar](50) NULL,
    [created_at] [datetime2](7) NULL,
    [created_by] [nvarchar](10) NULL,
    [updated_at] [datetime2](7) NULL,
    [updated_by] [nvarchar](10) NULL,
    [deleted_at] [datetime2](7) NULL,
    [deleted_by] [nvarchar](10) NULL,
    [deleted_flag] [bit] NOT NULL,
 CONSTRAINT [PK_Example] PRIMARY KEY CLUSTERED 
(
    [example_id] ASC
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
=========================================================Đệ Quy
* CREATE TABLE #TREE_DATA
    (   
        parent_task_id          INT 
    ,   task_id                 INT
    ,   project_id              NVARCHAR(10)
    )
    BEGIN
        -- Check whether data level 1 exist or not

        IF EXISTS ( SELECT  1
                    FROM    Task WITH (NOLOCK)
                    WHERE   
                        Task.task_id = @P_task_id
                    AND ISNULL(deleted_flag, 0)     =   0
                    )
        BEGIN

            WITH TASK_CTE(
                parent_task_id
            ,   task_id
            ,   project_id
            )
            AS
            ( 
                -- Task level 1

                SELECT
                    ISNULL(Task.parent_task_id,0)   AS  parent_task_id
                ,   ISNULL(Task.task_id,0)          AS  task_id
                ,   Task.project_id                 AS  project_id
                FROM Task WITH (NOLOCK)

                WHERE 
                    (   @P_project_id               =   ''
                    OR  (   @P_project_id           <>  '' 
                        AND Task.project_id         =   @P_project_id 
                        )
                    )

                AND Task.task_id     =   @P_task_id 
                AND ISNULL(Task.deleted_flag, 0)            =   0
                UNION ALL
                -- Task level 2 and below

                SELECT 
                    ISNULL(Task.parent_task_id,0)   AS  parent_task_id
                ,   ISNULL(Task.task_id,0)          AS  task_id
                ,   Task.project_id                 AS  project_id
                FROM Task  WITH (NOLOCK)

                INNER JOIN TASK_CTE
                ON (    Task.project_id     =   TASK_CTE.project_id
                    AND Task.task_id =   TASK_CTE.parent_task_id)

                WHERE 
                    (   @P_project_id               =   ''
                    OR  (   @P_project_id           <> '' 
                        AND Task.project_id         =   @P_project_id 
                        )
                    )
                AND (   Task.deleted_flag IS NULL
                    OR  Task.deleted_flag = 0
                    )
            
                )
                INSERT INTO #TREE_DATA
                SELECT
                    TASK_CTE.parent_task_id
                ,   TASK_CTE.task_id
                ,   TASK_CTE.project_id
                FROM TASK_CTE WITH (NOLOCK)
                OPTION (MAXRECURSION 3)
            END
       END
       SELECT * FROM #TREE_DATA