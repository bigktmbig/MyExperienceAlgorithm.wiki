================================================================
* get element: var trElm      = $(this).closest('tr');
* Get data: var rowData       = _t008_objTableDailyReport.table.row(trElm).data();
            rowData.status    = status;
            rowData.name      = name      ;
            rowData.address   = address;
            rowData.email     = email;
* remove row: _t008_objTableDailyReport.table.row(trElm).remove().draw();
* update data: _t008_objTableDailyReport.table.row(trElm).data(rowData).draw();