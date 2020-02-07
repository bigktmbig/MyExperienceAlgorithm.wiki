================================================================
* get element: var trElm      = $(this).closest('tr');
* Get data: var rowData       = _t008_objTableDailyReport.table.row(trElm).data();
            rowData.status    = status;
            rowData.name      = name      ;
            rowData.address   = address;
            rowData.email     = email;
* remove row: _t008_objTableDailyReport.table.row(trElm).remove().draw();
* update data: _t008_objTableDailyReport.table.row(trElm).data(rowData).draw();
=====================================================================resetting datatable option(fixedColumns)
var fixedColumns = new $.fn.dataTable.FixedColumns(table, {
                    iLeftColumns: 2
                });
                fixedColumns.s.iLeftColumns = 2;
                fixedColumns.fnRedrawLayout();