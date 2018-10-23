* new Date for timestamp: `new Date(+Milliseconds);` or `new Date(parseInt(Milliseconds,10));`
* new Date([number time]*1).toISOString()
* get array unique element from a given array:
`function getUniqueElements(array) {`
`var counter = {};`
  `for (var i = 0; i < array.length; ++i) {`
    `var key = array[i];`
    `counter[key] = 1;`
  `}`
  `return Object.keys(counter);`
`}`

`var unique = getUniqueElements(['cat', 'dog', 'cat']);`

`console.log(unique);`

* Get difference value of arr1 with arr2:
`Array.prototype.difference = function(e) {`
    `return this.filter(function(i) {`
      `return e.indexOf(i) < 0;`
    `});`
`};`

* clossure: A Closure is a function defined within another scope that has access to all the variables within the outer scope. A Closure allows us a free environment for the outer function to access the inner functions and inner variables without any scope restrictions.
function dateRange(startDate, endDate) {
  var start      = startDate.split('/');
  var end        = endDate.split('/');
  var startYear  = parseInt(start[0]);
  var endYear    = parseInt(end[0]);
  var startDate  = parseInt(start[2]);
  var endDate    = parseInt(end[2]);
  var dates      = [];

  for(var i = startYear; i <= endYear; i++) {
    var endMonth = i != endYear ? 11 : parseInt(end[1]) - 1;
    var startMon = i === startYear ? parseInt(start[1])-1 : 0;
    for(var j = startMon; j <= endMonth; j = j > 12 ? j % 12 || 11 : j+1) {
        var tmpStartDate = '01';
        var tmpEndDate   = '31';
        if(i == startYear && j == startMon) {
            tmpStartDate = startDate;
        }else if(i == endYear && j == endMonth ) {
            tmpEndDate = endDate;
        }
        var month = j + 1;
        var displayMonth = month < 10 ? '0'+month : month;
        dates.push({from: [i, displayMonth, tmpStartDate].join('/'), to: [i, displayMonth, tmpEndDate].join('/')});
    }
  }
  return dates;
}
console.log(dateRange('2018/09/12','2018/11/12'));


=====================================
function getPeriodTimes() {
    try {
        var numberOfDay = parseInt($('#number_of_day').val());
        var fromDate    = new Date(Date.parse($('#assessment_date_from').val()));
        var toDate      = new Date(Date.parse($('#assessment_date_to').val()));
        var monthsList  = [];
        var weeksList   = [];
        var daysList    = [];
        console.log(numberOfDay);
        if(numberOfDay == 1) {
            //date range
            console.log(dateRange(fromDate, toDate));
        }else if(numberOfDay == 2){
            //week range
            console.log(weekRange(fromDate, toDate));
        }else if(numberOfDay == 3) {
            //month range
            console.log(monthRange(fromDate, toDate));
        }else {
            return null;
        }
    } catch (e) {
        alert('getPeriodTimes: ' + e.message);
    }
} 
/**
* Return leap year
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - year          - pass 2016
* @return      :   {boolean}                    - true
* @access      :   public
* @see         :   
*/
function isLeapYear(year) {
    //return true if february is greater than 28 days
    return new Date(year, 2, 0).getDate() > 28;
}
/**
* is Weekend
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - year          - 2018/09/12
* @return      :   {boolean}                    - true
* @access      :   public
* @see         :   
*/
function isWeekend(date) {
    var weekendDay = (new Date(Date.parse(date))).getDay();
    if (weekendDay != 0 && weekendDay != 6) {
        return true;
    }
    return false;
}
/**
* get month range
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - startDate     - 2018/09/12
* @param       :   {string}     - endDate       - 2018/10/12
* @return      :   {array}                      - [{from: 2018/09/12, to: 2018/09/30},{from: 2018/10/01, to: 2018/10/12}]
* @access      :   public
* @see         :   
*/
function monthRange(fromDate, toDate) {
    try {
        //get year
        var startYear  = parseInt(fromDate.getFullYear());
        var endYear    = parseInt(toDate.getFullYear());
        //get date
        var startDate  = parseInt(fromDate.getDate());
        var endDate    = parseInt(toDate.getDate());
        var dates      = [];

        for(var i = startYear; i <= endYear; i++) {
        //get end month if current year is end year so set end month in month of endDate (param)
        var endMonth = i != endYear ? 11 : parseInt(toDate.getMonth());
        //get start month if current year is start year so set start month in month of startDate (param)
        var startMon = i === startYear ? parseInt(fromDate.getMonth()) : 0;
        //set date and push date to dates list follow month
        for(var j = startMon; j <= endMonth; j = j > 12 ? j % 12 || 11 : j+1) {
            //set default date 
            var tmpStartDate = '01';
            var tmpEndDate   = '31';
            var tmpMonth     = j + 1;
            //set end date for the february
            if(tmpMonth == 2) {
                //check leap year
                if(isLeapYear(i)) {
                    tmpEndDate   = '29';
                }else {
                    tmpEndDate   = '28';
                }
                //set end date is 30 for april, june, september, november
            }else if ([4,6,9,11].indexOf(tmpMonth) > -1) {
                tmpEndDate   = '30';
            }
                //set start date and end date(dates of pass param)
                if(i == startYear && j == startMon) {
                    tmpStartDate = startDate;
                }
                if(i == endYear && j == endMonth ) {
                    tmpEndDate = endDate;
                }
                var displayMonth = tmpMonth < 10 ? '0'+tmpMonth : tmpMonth;
                //push to dates list
                dates.push({from: [i, displayMonth, tmpStartDate].join('/'), to: [i, displayMonth, tmpEndDate].join('/')});
            }
        }
        return dates;
    } catch (e) {
        alert('monthRange: ' + e.message);
    }
}
function weekRange(fromDate, toDate) {  
    var weeksList  = [];
    var countDay   = 0;
    var countWeek  = 0;
    //get year
    var startYear  = parseInt(fromDate.getFullYear());
    var endYear    = parseInt(toDate.getFullYear());
    //get month
    var startMonth = parseInt(fromDate.getMonth());
    var endMonth   = parseInt(toDate.getMonth());
    //get date
    var startDate  = parseInt(fromDate.getDate());
    var endDate    = parseInt(toDate.getDate());

    //add first item
    var displayStartMonth     = (startMonth < 10) ? ('0' + startMonth) : startMonth;
    var displayEndMonth       = (endMonth < 10) ? ('0' + endMonth) : endMonth;
    var displayStartDate      = (startDate < 10) ? ('0' + startDate) : startDate;
    var displayEndDate        = (endDate < 10) ? ('0' + endDate) : endDate;
    var tmpDate               = fromDate.setDate(7 - weekDay);
    var weekDay               = fromDate.getDay();
    weeksList[countWeek].from = [startYear, displayStartMonth, displayStartDate].join('/');
    while (tmpDate <= toDate)  
    {
        if(tmpDate >= toDate) {
            weeksList[countWeek].from = [startYear, displayEndMonth, displayEndDate].join('/');
        }else {
            var displayTmpMonth     = (tmpDate.getMonth() < 10) ? ('0' + tmpDate.getMonth()) : tmpDate.getMonth();
            var displayTmpDate      = (tmpDate.getDate() < 10) ? ('0' + tmpDate.getDate()) : tmpDate.getDate();
            weeksList[countWeek].to = [tmpDate.getFullYear(), displayTmpMonth, displayTmpDate].join('/');
        }
        if( weekDay != 0 && weekDay != 6) {
            
        }else if(weekDay == 0) {
            countWeek++;
        }else if(weekDay == 6) {
            countWeek++;
        }
    }    
    return availabledays; 
}
/**
* get date range
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - startDate     - 2018/09/12
* @param       :   {string}     - endDate       - 2018/10/14
* @return      :   {array}                      - [{from: 2018/09/12, to: 2018/09/13},{from: 2018/09/13, to: 2018/09/14}]
* @access      :   public
* @see         :   
*/
function dateRange(fromDate, toDate) {
    try {
        //get year
        var startYear  = parseInt(fromDate.getFullYear());
        var endYear    = parseInt(toDate.getFullYear());
        //get date
        var startDate  = parseInt(fromDate.getDate());
        var endDate    = parseInt(toDate.getDate());
        var dates      = [];

        for(var i = startYear; i <= endYear; i++) {
            //get end month if current year is end year so set end month in month of endDate (param)
            var endMonth = i != endYear ? 11 : parseInt(toDate.getMonth());
            //get start month if current year is start year so set start month in month of startDate (param)
            var startMon = i === startYear ? parseInt(fromDate.getMonth()) : 0;
            //set date and push date to dates list follow month
            for(var j = startMon; j <= endMonth; j = j > 12 ? j % 12 || 11 : j + 1) {
                //set default date 
                var tmpStartDate = 1;
                var tmpEndDate   = 31;
                var tmpMonth     = j + 1;
                //set end date for the february
                if(tmpMonth == 2) {
                    //check leap year
                    if(isLeapYear(i)) {
                        tmpEndDate   = 29;
                    }else {
                        tmpEndDate   = 28;
                    }
                }else if ([4,6,9,11].indexOf(tmpMonth) > -1) {
                    //set end date is 30 for april, june, september, november
                    tmpEndDate   = 30;
                }
                //set start date and end date(dates of pass param)
                if(i == startYear && j == startMon) {
                    tmpStartDate = startDate;
                }
                if(i == endYear && j == endMonth ) {
                    tmpEndDate = endDate;
                }
                var displayMonth = tmpMonth < 10 ? '0'+tmpMonth : tmpMonth;
                //push to date list
                for (var k = tmpStartDate; k <= tmpEndDate; k++) {
                        //set display for date
                        var displayDate = (k < 10) ? ('0' + k) : k;
                        var pushDate    = [i, displayMonth, displayDate].join('/');
                        if(isWeekend(pushDate)) {
                            dates.push({
                                from    : pushDate,
                                to      : pushDate
                            });
                        }
                    }
                }
            }
            return dates;
    } catch (e) {
        alert('dateRange: ' + e.message);
    }
}

=============================================to14u
/**
* ****************************************************************************
* INTERNAL SYSTEM
* Assessment User Management
*
* 処理概要             :   Assessment User
* 作成日              :   2018/09/24
* 作成者              :   Trivh - ANS848 – trivh@ans-asia.com
*
* 更新日              :
* 更新者              :
* 更新内容             :
*
* @package           :   Handle
* @Copyright         :   Copyright (c) ANS-ASIA
* @version           :   1.0.0
* ****************************************************************************
*/
var _disabledUsersList  = [];
var _objAssessmentBatch = {
    'search_batch'              : {'type':'text',       'attr':{'maxlength':'200',                              'tabindex':'1'}},
    'search_from'               : {'type':'text',       'attr':{'maxlength':'10',                               'tabindex':'2'}},
    'search_to'                 : {'type':'text',       'attr':{'maxlength':'10',                               'tabindex':'3'}},
    'batch_name'                : {'type':'text' ,      'attr':{'maxlength':'200',  'class':'required',         'tabindex':'6'}},
    'batch_position'            : {'type':'select',     'attr':{                    'class':'select-search',    'tabindex':'7'}},
    'batch_unit'                : {'type':'select',     'attr':{                    'class':'select-search',    'tabindex':'8'}},
    'batch_from'                : {'type':'text',       'attr':{'maxlength':'10',   'class':'required',         'tabindex':'9'}},
    'batch_to'                  : {'type':'text',       'attr':{'maxlength':'10',   'class':'required',         'tabindex':'10'}},
};

$(document).ready(function() {
    initialize();
    initEvent();
});

/**
* initialize
*
* @author      :   ANS848 - 2018/09/24- create
* @param       :
* @return      :   null
* @access      :   public
* @see         :   init
*/
function initialize() {
    try {
        initItem(_objAssessmentBatch);
        //load assessment batch list
        getAssessmentBatchesList();
        //set tab index for row, button in table and button in menu bar(save, add new, ...)
        setTabIndex(12);
        datepicker.setTabindex();
        //init tooltip
        $('[data-toggle="tooltip"]').tooltip();
        //Initial custom dataTable search
        $.fn.dataTable.ext.search.push(function (settings, data, dataIndex) {
            var min       = (new Date($('#search_from').val())).getTime();;
            var max       = (new Date($('#search_to').val())).getTime();
            var startDate = (new Date(data[1])).getTime();
            var endDate   = (new Date(data[2])).getTime();
            //both they are null
            if ( !min && !max ) { return true; }
            if ( !min && startDate <= max) { return true; }
            if ( !max && endDate >= min ) { return true; }
            if (startDate < min && endDate >= min && endDate <= max) { return true; }
            if (startDate >= min && startDate <= max && endDate > max) { return true;}
            if (min <= startDate && endDate <= max) { return true; }
            if (startDate < min && endDate > max) { return true; }
            return false;
        });
        selectComponent.selectSearch();
        selectComponent.select();
    } catch (e) {
        console.log('initialize : ' + e.message);
    }
} 
/**
* initEvent
*
* @author      :   ANS848 - 2018/09/24- create
* @param       :
* @return      :   null
* @access      :   public
* @see         :   init
*/
function initEvent() {
    try {
        //click button save
        $(document).on('click','#btn_save',function(){
            try {
                var fromDate          = $.mbTrim($("#batch_from").val());
                var toDate            = $.mbTrim($("#batch_to").val());
                //date to is greater than date from
                var check             = checkDate('batch');
                var isPosition        = validateCustomComponent($('#batch_position'), CONSTANTS.msgRequired);
                var isBatchUnit       = validateCustomComponent($('#batch_unit'), CONSTANTS.msgRequired);
                //check required selected user in member, reviewer table
                var isRequiredInTable = checkRequiredInTable();
                if( validateModule.validate(_objAssessmentBatch) 
                    && checkDate 
                    && isPosition 
                    && isBatchUnit 
                    && isRequiredInTable 
                    ){
                    jMessage(1,function(r){
                        if (r) {
                            saveAssessmentBatch();
                        }
                    });
                }else{
                    validateModule.focusFirstError();
                }
            } catch (e) {
                alert('btn_save:' + e.message);
            }
        });
        //click button add new
        $(document).on('click','#btn_add_new',function (){
            cleanData();
        });
        //click btn_delete
        $(document).on('click','#btn_delete',function (){
            var batch_id = parseInt($.mbTrim($('#batch_id').val()));
            if (batch_id != 0) {
                jMessage(2, function(r){
                    if (r) {
                        deleteAssessmentBatch(batch_id);
                    }
                });
            }else {
                jMessage(9);
            }
        });
        //back to homepage
        $(document).on('click', '#btn_back', function(e) {
            backToHome();
        });
        //click button search
        $(document).on('click','#btn_search',function(){
            try {
                fillterDataBatchList();
            } catch (e) {
                alert('Search assessment batch:' + e.message);
            }
        });
        //check from to when batch date change
        $(document).on('change','#search_from,#search_to',function(){
            try {
                checkDate('search');
            } catch (e) {
                alert('Seach date change:' + e.message);
            }
        });
        //click any row in batch table
        $(document).on('click','#table_batch_list tbody tr.tr-table',function(){
            referAssessmentBatch(this);
            $(this).addClass('row-selected').siblings().removeClass('row-selected');
        });
        //add row in table member
        $(document).on('click','#add_row_tbl_member',function(){
            addRowTableMember();
        });
        //remove row in table member
        $(document).on('click','.btn-remove-row-member',function (){
            $(this).closest('tr').remove();
            if($('#table_member_list tbody tr').length == 0){
                addRowTableMember();
            }
            //remove disabled attribute in all select tag of user in this element
            disableSelectedUsers();
        });
        //add row in table reviewer
        $(document).on('click','#add_row_tbl_reviewer',function(){
            addRowTableReviewer();
        });
        //remove row in table reviewer
        $(document).on('click','.btn-remove-row-reviewer',function (){
            $(this).closest('tr').remove();
            console.log($('#table_reviewer_list tbody tr'));
            if($('#table_reviewer_list tbody tr').length == 0){
                addRowTableReviewer();
            }
            //remove and then disabled attribute in all select tag
            disableSelectedUsers();
        });
        // Event listener to the two range filtering inputs to redraw on input
        $(document).on('change','.select-user',function (){
            disableSelectedUsers();
            //find user_id of selected user
            var user_id       = $.mbTrim($(this).find('option:selected').val());
            //find input hidden in member or reviewer table and update value 
            var tblReviewerId = $(this).parents('tr').find('.tbl-reviewer-id');
            var tblMemberId   = $(this).parents('tr').find('.tbl-member-id');
            if(tblMemberId.val()!= 'undefined') {
                tblMemberId.val(user_id);
            }
            if(tblReviewerId.val()!= 'undefined') {
                tblReviewerId.val(user_id);
            }

        });
        //check from to when batch date change
        $(document).on('change','#batch_from,#batch_to',function(){
            try {
                checkDate('batch');
            } catch (e) {
                alert('Batch date change:' + e.message);
            }
        });
    } catch (e) {
        console.log('initEvent : ' + e.message);
    }
} 
/**
* disable selected users in member and reviewer table
*
* @author      :   ANS848 - 2018/10/15- create
* @param       :
* @return      :   null
* @access      :   public
* @see         :   init
*/
function disableSelectedUsers() {
    try {
        _disabledUsersList = [];
        $(".select-user option:disabled").removeAttr('disabled');
        //find and disable selected users
        $('.select-user option:selected').each(function(evt) {
            var user_id = parseInt($.mbTrim($(this).val()));
            if(user_id != 0 && user_id != -1) {
                _disabledUsersList.push(user_id);
            }
        });
        _disabledUsersList.forEach(function (user_id) {
            $(".select-user>option[value='" + user_id + "']").attr('disabled','disabled');
        });
        // call again init select component
        selectComponent.selectSearch();
        selectComponent.select();
    } catch(e){
        console.log('disableSelectedUsers: ' + e);
    }
}
/**
* get Assessment Batch list
*
* @author      :   Trivh - ANS848 - 2018/10/12 - create
* @param       :   null
* @return      :   null
* @access      :   public
* @see         :   
*/
function getAssessmentBatchesList(){
    try{
        $.ajax({
            type        :   'POST',
            url         :   '/handle/assessment-user/batch',
            dataType    :   'html',
            success: function(data) {
                var htmlBatchTable = $.parseJSON(data).htmlBatchTable;
                var status         = $.parseJSON(data).status;
                //load batch list to table
                $('#batch_wrap').empty();
                $('#batch_wrap').append(htmlBatchTable);
                $('#search_batch').focus();
                //check exist data to init datatable again
                if(status) {
                    initItem(_objAssessmentBatch);
                    initDatatable('table_batch_list');
                    //set tabindex when reload table
                    setTabIndexForTable(10);
                    selectComponent.selectSearch();
                    selectComponent.select();
                }
            }
        });
    } catch(e){
        console.log('getAssessmentBatchesList: ' + e);
    }
} 
/**
* refer Assessment Batch
*
* @author      :   Trivh - ANS848 - 2018/10/12 - create
* @param       :   obj    {object}    - this object is selected to edit
* @return      :   null
* @access      :   public
* @see         :   
*/
function referAssessmentBatch(obj) {
    try {
        cleanData();
        var batch_id = $.mbTrim($(obj).closest('.tr-table').find('.tbl-batch-id').val());
        batch_id     = parseInt(batch_id);
        $.ajax({
            type        : 'POST',
            dataType    : 'json',
            url         : '/handle/assessment-user/refer',
            data        : {
                batch_id     : batch_id
            },
            success: function(res){
                var batchInformations      = res['data']['batchInformations'];
                var status                 = res['status'];
                var htmlbatchMembersList   = res['data']['htmlbatchMembersList'];
                var htmlbatchReviewersList = res['data']['htmlbatchReviewersList'];
                _disabledUsersList         = [];
                if(status == true){
                    //set batch_id for input hiden to get when save it
                    $('#batch_id').val(batchInformations['batch_id']);
                    //load return data to right form
                    $('#batch_name').val(batchInformations['batch_nm']);
                    $('#batch_position').val(batchInformations['batch_position']);
                    $('#batch_unit').val(batchInformations['batch_unit']);
                    $('#batch_from').val(batchInformations['batch_from']);
                    $('#batch_to').val(batchInformations['batch_to']);
                    $('#assessment_position').val(batchInformations['batch_positions']);
                    //display member table and reviewer table
                    $('#right_content_member').empty();
                    $('#right_content_member').append(htmlbatchMembersList);
                    $('#right_content_reviewer').empty();
                    $('#right_content_reviewer').append(htmlbatchReviewersList);
                    //find and disable selected users
                    $('#table_member_list').find('.tbl-member-id').each(function(evt) {
                        var user_id = parseInt($.mbTrim($(this).val()));
                        if(user_id != 0 && user_id != -1) {
                            _disabledUsersList.push(user_id);
                        }
                    });
                    $('#table_reviewer_list').find('.tbl-reviewer-id').each(function(evt) {
                        var user_id = parseInt($.mbTrim($(this).val()));
                        if(user_id != 0 && user_id != -1) {
                            _disabledUsersList.push(user_id);
                        }
                    });
                    _disabledUsersList.forEach(function (user_id) {
                        $(".select-user>option[value='" + user_id + "']").attr('disabled','disabled');
                    });
                    setTabIndexForTable(10);
                    // call again init select component
                    selectComponent.selectSearch();
                    selectComponent.select();
                }
            }
        });
    } catch(e){
        alert('referAssessmentBatch: ' + e.message);
    }
} 
/**
* Save data
*
* @author      :   Trivh    - 2018/10/04 - create
* @author      :
* @return      :   null
* @access      :   public
* @see         :
*/
function saveAssessmentBatch(){
    try{
        var batch_id          = $.mbTrim($('#batch_id').val());
        var batch_name        = $.mbTrim($('#batch_name').val());
        var batch_unit        = $.mbTrim($('#batch_unit').val());
        var batch_position_id = $.mbTrim($("#batch_position").val());
        var batch_from        = $.mbTrim($("#batch_from").val());
        var batch_to          = $.mbTrim($("#batch_to").val());
        var  members_list     = [];
        var  reviewers_list   = [];
        var  dates_list       = [];
        // get members list
        $('.select-member option:selected').each(function() {
            var user_id = $.mbTrim($(this).val());
            if(user_id != -1) {
                members_list.push({member_id: parseInt(user_id)});
            }
        });
        // get reviewers list
        $('.select-reviewer option:selected').each(function() {
            var user_id = $.mbTrim($(this).val());
            if(user_id != -1) {
                reviewers_list.push({reviewer_id: parseInt(user_id)});
            }
        });
        // get dates list
        dates_list = getPeriodTimes();
        console.log(dates_list); return;
        // call  ajax
        $.ajax({
            type        :   'POST',
            url         :   '/handle/assessment-user/save',
            dataType    :   'json',
            data        :   {
                batch_id            : batch_id,
                batch_name          : batch_name,
                batch_unit          : batch_unit,
                batch_position_id   : batch_position_id,
                batch_from          : batch_from,
                batch_to            : batch_to,
                members_list        : members_list,
                reviewers_list      : reviewers_list,
                dates_list          : dates_list
            },
            success: function(res) {
                if (typeof (res) != 'undefined') {
                    if (res['status'] == true) {
                        jMessage(4, function(e){
                            if(e){
                                cleanData();
                                getAssessmentBatchesList();
                            }
                        });
                    } else {
                        jMessage(5);
                    }
                }                
            },
        });
    } catch(e){
        closeWaiting();
        jMessage(5);
        console.log('saveAssessmentBatch: ' + e.message);
    }
} 
/**
* delete assessmentBatch
*
* @author      :   Trivh - ANS848 - 2018/10/15 - create
* @param       :   batch_id    integer   this batch id is selected to remove
* @return      :   null
* @access      :   public
* @see         :   
*/
function deleteAssessmentBatch(batch_id) {
    try {
        $.ajax({
            type: 'POST',
            dataType: 'json',
            url: '/handle/assessment-user/delete',
            data: {
                batch_id: batch_id
            },
            success: function(res){
                if(res.status == true){
                    jMessage(6,function(e){
                        if(e){
                            cleanData();
                            getAssessmentBatchesList();
                        }
                    });
                } else {
                    jMessage(7);
                }
            }
        });
    } catch(e){
        alert('delete Project' + e.message);
    }
} 
/**
* init for data table
*
* @author      :   ANS848 - 2018/09/24 - create
* @author      :
* @param       :   {string}     table_id - id of table init
* @return      :   null
 @access       :   public
* @see         :   init
*/
function initDatatable(table_id = ''){
    try {
        //Create datatable
        var columns    = [];
        var columnDefs = [];
        if(table_id == '' || table_id == 'table_batch_list') {
            // set options for table batch list
            columns  = [
            { 
                'data'          : 'batch_nm',
                'className'     : 'batch_nm col-batch_nm',
            },
            { 
                'data'          : 'batch_from',
                'className'     : 'batch_from col-batch_from',
            },
            { 
                'data'          : 'batch_to',
                'className'     : 'batch_to col-batch_to',
            }];
            columnDefs = [
            {
                "targets"       : [ 0 ],
                "orderable"     : true,
            },
            {
                "targets"       : [ 1,2 ],
                "orderable"     : false,
            }];
        }else {
            // set options for table reviewer list
            columns = [
            { 
                'data'          : 'name',
                'className'     : 'name col-name',
            },
            { 
                'data'          : 'max_point',
                'className'     : 'max_point col-max-point',
            }];
            columnDefs = [
            {
                "targets"       : [ 0,1 ],
                "orderable"     : true,
            },
            {
                "targets"       : [ 2 ],
                "orderable"     : false,
            }];
        }
        var table = $('#' + table_id).DataTable( {
            "olanguage": {
                "sZeroRecords"  : "",
                "sEmptyTable"    : "The corresponding data does not exist.",
                "sSearch"       : "",
            },
            "destroy"           : true,
            "searching"         : true,
            "paging"            : false,
            "bInfo"             : false,
            "bFilter"           : true,
            "bSort"             : true,
            "scrollY"           : '500px',
            "scrollCollapse"    : true,
            "order"             : [],
            "columns"           : columns,
            "columnDefs"        : columnDefs,
            "autoWidth"         : true,
        });
    } catch (e) {
        alert('initDatatable' + e.message);
    }
} 
/**
* set tab index
*
* @author      :   ANS848 - 2018/10/03 - create
* @param       :
* @return      :   null
* @access      :   public
* @see         :   init
*/
function setTabIndex(index_start){
    try{
        //set index for btn search
        $('#btn_search').attr('tabindex',4);
        //set other index for all button in menu bar
        index_start += 1;
        $('#btn_save').attr('tabindex',index_start);
        $('#btn_add_new').attr('tabindex',index_start);
        $('#btn_delete').attr('tabindex',index_start);
        $('#btn_back').attr('tabindex',index_start);
    } catch (e) {
        alert('setTabIndex: ' + e.message);
    }
} 
/**
* set tab index for tables
*
* @author      :   ANS848 - 2018/10/16 - create
* @param       :
* @return      :   null
* @access      :   public
* @see         :   init
*/
function setTabIndexForTable(index_start){
    try{
        //set other index for all tr in user table
        $('#table_batch_list .tr-table').attr('tabindex','5');
        //set other index for all element in member table
        index_start += 1;
        $('#add_row_tbl_member').attr('tabindex',index_start);
        $('.select-member').attr('tabindex',index_start);
        $('.btn-remove-row-member').attr('tabindex',index_start);
        //set other index for all element in reviewer table
        index_start += 1;
        $('#add_row_tbl_reviewer').attr('tabindex',index_start);
        $('.select-reviewer').attr('tabindex',index_start);
        $('.btn-remove-row-reviewer').attr('tabindex',index_start);
    } catch (e) {
        alert('setTabIndexForTable: ' + e.message);
    }
} 
/**
* check empty batch unit
*
* @author : Trivh - ANS848 - 2018/10/04 - create
* @param  : null
* @return : null
* @access : public
* @see :
*/
function checkBatchUnit(){
    try {
        var isCheck = true;
        validateModule.clearErrorItem($('#batch_unit').parent(), CONSTANTS.msgRequired);
        if(($('#batch_unit').val() == null || $('#batch_unit').val() == '')){
            if(!validateCustomComponent($('#batch_unit'), CONSTANTS.msgRequired)){
                isCheck = false;
            }
        }
        return isCheck;
    } catch (e) {
        alert('checkBatchUnit:' + e.message);
    }
}
/**
* add new row in reviewer table
*
* @author      :   Trivh - ANS848 - 2018/09/24 - create
* @param       :   
* @return      :   null
* @access      :   public
* @see         :   
*/
function addRowTableReviewer() {
    $('#table_reviewer_list').find('tr.empty-row').remove();
    $('#table_reviewer_hidden').find('.select-reviewer').addClass('select-search');
    var tr_html = $('#table_reviewer_hidden').find('tbody').html();
    //add new row to table
    $('#table_reviewer_list').find('tbody').append(tr_html);
    $('#table_reviewer_list tbody tr:last').closest('table').parents('tr');
    $('#table_reviewer_hidden').find('.select-reviewer').removeClass('select-search');
    //init combobox when add row
    selectComponent.selectSearch();
    selectComponent.select();
    //focus first item in the last tr of table
    $('#table_reviewer_list tbody tr:last').find('span[role=combobox]:first').focus();
} 
/**
* add new row in member table
*
* @author      :   Trivh - ANS848 - 2018/10/09 - create
* @param       :   
* @return      :   null
* @access      :   public
* @see         :   
*/
function addRowTableMember() {
    $('#table_member_list').find('tr.empty-row').remove();
    $('#table_member_hidden').find('.select-member').addClass('select-search');
    var tr_html = $('#table_member_hidden').find('tbody').html();
    //add new row to table
    $('#table_member_list').find('tbody').append(tr_html);
    $('#table_member_list tbody tr:last').closest('table').parents('tr');
    $('#table_member_hidden').find('.select-member').removeClass('select-search');
    //init combobox when add row
    selectComponent.selectSearch();
    selectComponent.select();
    //focus first item in the last tr of table
    $('#table_member_list tbody tr:last').find('span[role=combobox]:first').focus();
} 
/**
* get period time for every number of day
*
* @author      :   Trivh        - ANS848        - 2018/10/03 - create
* @param       :   
* @return      :   {array}      - periodList    - [{from: 2018/09/12, to: 2018/09/31},{from: 2018/10/01, to: 2018/10/12}]
* @access      :   public
* @see         :   
*/
function getPeriodTimes() {
    try {
        var batchUnit  = parseInt($('#batch_unit').val());
        var batch_from = $('#batch_from').val();
        var batch_to   = $('#batch_to').val();
        var fromDate   = new Date(Date.parse(batch_from));
        var toDate     = new Date(Date.parse(batch_to));
        var allPeriod  = [{
            date_from   : batch_from, 
            date_to     : batch_to
        }];
        if(batchUnit == 1) {
            //date range
            return dateRange(batch_from, batch_to);
        }else if(batchUnit == 2){
            //week range
            return weekRange(batch_from, batch_to, 'Mon', 'Fri');
        }else if(batchUnit == 3) {
            //month range
            return monthRange(batch_from, batch_to);
        }else {
            return allPeriod;
        }
    } catch (e) {
        alert('getPeriodTimes: ' + e.message);
    }
} 
/**
* Return leap year
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - year          - pass 2016
* @return      :   {boolean}                    - true
* @access      :   public
* @see         :   
*/
function isLeapYear(year) {
    //return true if february is greater than 28 days
    return new Date(year, 2, 0).getDate() > 28;
}
/**
* is Weekend
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - year          - 2018/09/12
* @return      :   {boolean}                    - true
* @access      :   public
* @see         :   
*/
function isWeekend(date) {
    var weekendDay = (new Date(Date.parse(date))).getDay();
    if (weekendDay == 0 && weekendDay == 6) {
        return true;
    }
    return false;
} 
/**
* get month range
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - startDate     - 2018/09/12
* @param       :   {string}     - endDate       - 2018/10/12
* @return      :   {array}                      - [{date_from: 2018/09/12, date_to: 2018/09/30},{date_from: 2018/10/01, date_to: 2018/10/12}]
* @access      :   public
* @see         :   
*/
// function monthRange(fromDate, toDate) {
//     try {
//         //get year
//         var startYear  = parseInt(fromDate.getFullYear());
//         var endYear    = parseInt(toDate.getFullYear());
//         //get date
//         var startDate  = parseInt(fromDate.getDate());
//         var endDate    = parseInt(toDate.getDate());
//         var dates      = [];

//         for(var i = startYear; i <= endYear; i++) {
//         //get end month if current year is end year so set end month in month of endDate (param)
//         var endMonth = i != endYear ? 11 : parseInt(toDate.getMonth());
//         //get start month if current year is start year so set start month in month of startDate (param)
//         var startMon = i === startYear ? parseInt(fromDate.getMonth()) : 0;
//         //set date and push date to dates list follow month
//         for(var j = startMon; j <= endMonth; j = j > 12 ? j % 12 || 11 : j+1) {
//             //set default date 
//             var tmpStartDate = '01';
//             var tmpEndDate   = '31';
//             var tmpMonth     = j + 1;
//             //set end date for the february
//             if(tmpMonth == 2) {
//                 //check leap year
//                 if(isLeapYear(i)) {
//                     tmpEndDate   = '29';
//                 }else {
//                     tmpEndDate   = '28';
//                 }
//                 //set end date is 30 for april, june, september, november
//             }else if ([4,6,9,11].indexOf(tmpMonth) > -1) {
//                 tmpEndDate   = '30';
//             }
//                 //set start date and end date(dates of pass param)
//                 if(i == startYear && j == startMon) {
//                     tmpStartDate = startDate;
//                 }
//                 if(i == endYear && j == endMonth ) {
//                     tmpEndDate = endDate;
//                 }
//                 var displayMonth = tmpMonth < 10 ? '0'+tmpMonth : tmpMonth;
//                 //push to dates list
//                 dates.push({date_from: [i, displayMonth, tmpStartDate].join('/'), date_to: [i, displayMonth, tmpEndDate].join('/')});
//             }
//         }
//         return dates;
//     } catch (e) {
//         alert('monthRange: ' + e.message);
//     }
// } 
function monthRange(start, end) {
    try {
        var results   = [];
        // Copy start date
        var startDate = new Date(start);
        var endDate   = new Date(end);
        var fromDay   = new Date(start);
        var toDay     = new Date(start);
        var firstDay  = startDate.getDate();
        var lastDay   = endDate.getDate();
        var isStart   = true;
        // While less than end date, add dates to result array
        do {
            var tmpDate = {};
            if(isStart) {
                tmpDate.date_from = start;
                isStart = false;
            }else {
                tmpDate.date_from = fromDay.toLocaleDateString();
            }
            if(toDay >= endDate) {
                tmpDate.date_to = end;
            }else {
                tmpDate.date_to = toDay.toLocaleDateString();
            }
            //Add dates to date list
            results.push(tmpDate);
            //increasing date up to a week
            fromDay.setMonth(fromDay.getMonth() + 1);
            toDay.setMonth(toDay.getMonth() + 1);
            console.log(toDay);
            console.log(fromDay);
        }while (fromDay <= endDate)
        return results;
    } catch (e) {
        alert('monthRange: ' + e.message);
    }
} 
/**
* get week range
*
* @author      :   Trivh        - ANS848        - 2018/10/09 - create
* @param       :   {string}     - startDate     - 2018/09/12
* @param       :   {string}     - endDate       - 2018/10/12
* @return      :   {array}                      - [{date_from: 2018/09/12, date_to: 2018/09/30},{date_from: 2018/10/01, date_to: 2018/10/12}]
* @access      :   public
* @see         :   
*/
function weekRange(start, end, firstDayName, lastDayName) {
    try {
        var results   = [];
        var days      = {sun:0,mon:1,tue:2,wed:3,thu:4,fri:5,sat:6};
        var firstDay  = days[firstDayName.toLowerCase().substr(0,3)];
        var lastDay   = days[lastDayName.toLowerCase().substr(0,3)];
        // Copy start date
        var startDate = new Date(start);
        var endDate   = new Date(end);
        var fromDay   = new Date(start);
        var toDay     = new Date(start);
        var isStart   = true;
        // Shift to next of required days
        fromDay.setDate(fromDay.getDate() + (firstDay - fromDay.getDay() - 7) % 7);
        toDay.setDate(toDay.getDate() + (lastDay - toDay.getDay() + 7) % 7);
        // While less than end date, add dates to result array
        do {
            var tmpDate = {};
            if(isStart) {
                tmpDate.date_from = start;
                isStart = false;
            }else {
                tmpDate.date_from = fromDay.toLocaleDateString();
            }
            if(toDay >= endDate) {
                tmpDate.date_to = end;
            }else {
                tmpDate.date_to = toDay.toLocaleDateString();
            }
            //Add dates to date list
            results.push(tmpDate);
            //increasing date up to a week
            fromDay.setDate(fromDay.getDate() + 7);
            toDay.setDate(toDay.getDate() + 7);
        }while (fromDay < endDate)
        return results;
    } catch (e) {
        alert('weekRange: ' + e.message);
    }
} 
// function weekRange(start, end, firstDayName, lastDayName) {
//     try {
//         var results   = [];
//         var days      = {sun:0,mon:1,tue:2,wed:3,thu:4,fri:5,sat:6};
//         var firstDay  = days[firstDayName.toLowerCase().substr(0,3)];
//         var lastDay   = days[lastDayName.toLowerCase().substr(0,3)];
//         // Copy start date
//         var startDate = new Date(start);
//         var endDate   = new Date(end);
//         var fromDay   = new Date(start);
//         var toDay     = new Date(start);
//         var isStart   = true;
//         // Shift to next of required days
//         fromDay.setDate(fromDay.getDate() + (firstDay - fromDay.getDay() - 7) % 7);
//         toDay.setDate(toDay.getDate() + (lastDay - toDay.getDay() + 7) % 7);
//         // While less than end date, add dates to result array
//         do {
//             var fromYear         = parseInt(fromDay.getFullYear());
//             var fromMonth        = parseInt(fromDay.getMonth() + 1);
//             var fromDate         = parseInt(fromDay.getDate());
//             var displayFromDate  = fromDate < 10 ? '0' + fromDate : fromDate;
//             var displayFromMonth = fromMonth < 10 ? '0' + fromMonth : fromMonth;

//             var toYear           = parseInt(toDay.getFullYear());
//             var toMonth          = parseInt(toDay.getMonth() + 1);
//             var toDate           = parseInt(toDay.getDate());
//             var displayToDate    = toDate < 10 ? '0' + toDate : toDate;
//             var displayToMonth   = toMonth < 10 ? '0' + toMonth : toMonth;

//             var tmpDate = {};
//             if(isStart) {
//                 tmpDate.date_from = start;
//                 isStart = false;
//             }else {
//                 tmpDate.date_from = [fromYear, displayFromMonth, displayFromDate].join('/');
//             }
//             if(toDay >= endDate) {
//                 tmpDate.date_to = end;
//             }else {
//                 tmpDate.date_to = [toYear, toMonth, displayToDate].join('/');
//             }
//             results.push(tmpDate);
//             fromDay.setDate(fromDay.getDate() + 7);
//             toDay.setDate(toDay.getDate() + 7);
//         }while (fromDay < endDate)
//         return results;
//     } catch (e) {
//         alert('weekRange: ' + e.message);
//     }
// } 
/**
* get date range
*
* @author      :   Trivh        - ANS848        - 2018/10/04 - create
* @param       :   {string}     - startDate     - 2018/09/12
* @param       :   {string}     - endDate       - 2018/10/14
* @return      :   {array}                      - [{date_from: 2018/09/12, date_to: 2018/09/30},{date_from: 2018/10/01, date_to: 2018/10/12}]
* @access      :   public
* @see         :   
*/
// function dateRange(fromDate, toDate) {
//     try {
//         //get year
//         var startYear  = parseInt(fromDate.getFullYear());
//         var endYear    = parseInt(toDate.getFullYear());
//         //get date
//         var startDate  = parseInt(fromDate.getDate());
//         var endDate    = parseInt(toDate.getDate());
//         var dates      = [];

//         for(var i = startYear; i <= endYear; i++) {
//             //get end month if current year is end year so set end month in month of endDate (param)
//             var endMonth = i != endYear ? 11 : parseInt(toDate.getMonth());
//             //get start month if current year is start year so set start month in month of startDate (param)
//             var startMon = i === startYear ? parseInt(fromDate.getMonth()) : 0;
//             //set date and push date to dates list follow month
//             for(var j = startMon; j <= endMonth; j = j > 12 ? j % 12 || 11 : j + 1) {
//                 //set default date 
//                 var tmpStartDate = 1;
//                 var tmpEndDate   = 31;
//                 var tmpMonth     = j + 1;
//                 //set end date for the february
//                 if(tmpMonth == 2) {
//                     //check leap year
//                     if(isLeapYear(i)) {
//                         tmpEndDate   = 29;
//                     }else {
//                         tmpEndDate   = 28;
//                     }
//                 }else if ([4,6,9,11].indexOf(tmpMonth) > -1) {
//                     //set end date is 30 for april, june, september, november
//                     tmpEndDate   = 30;
//                 }
//                 //set start date and end date(dates of pass param)
//                 if(i == startYear && j == startMon) {
//                     tmpStartDate = startDate;
//                 }
//                 if(i == endYear && j == endMonth ) {
//                     tmpEndDate = endDate;
//                 }
//                 var displayMonth = tmpMonth < 10 ? '0'+tmpMonth : tmpMonth;
//                 //push to date list
//                 for (var k = tmpStartDate; k <= tmpEndDate; k++) {
//                     //set display for date
//                     var displayDate = (k < 10) ? ('0' + k) : k;
//                     var pushDate    = [i, displayMonth, displayDate].join('/');
//                     if(!isWeekend(pushDate)) {
//                         dates.push({
//                             date_from    : pushDate,
//                             date_to      : pushDate
//                         });
//                     }
//                 }
//             }
//         }
//         return dates;
//     } catch (e) {
//         alert('dateRange: ' + e.message);
//     }
// } 
function dateRange(start, end) {
    try {
        var results   = [];
        // Copy start date
        var startDate = new Date(start);
        var endDate   = new Date(end);
        var fromDay   = new Date(start);
        var toDay     = new Date(start);
        var firstDay  = startDate.getDate();
        var lastDay   = endDate.getDate();
        var isStart   = true;
        // While less than end date, add dates to result array
        do {
            var tmpDate = {};
            if(isStart) {
                tmpDate.date_from = start;
                isStart = false;
            }else {
                tmpDate.date_from = fromDay.toLocaleDateString();
            }
            if(toDay >= endDate) {
                tmpDate.date_to = end;
            }else {
                tmpDate.date_to = toDay.toLocaleDateString();
            }
            //Add dates to date list
            results.push(tmpDate);
            //increasing date up to a week
            fromDay.setDate(fromDay.getDate() + 1);
            toDay.setDate(toDay.getDate() + 1);
        }while (fromDay <= endDate)
        return results;
    } catch (e) {
        alert('dateRange: ' + e.message);
    }
} 
/**
* clean data on screen
*
* @author      :   Trivh - ANS848 - 2018/10/04 - create
* @param       :   
* @return      :   null
* @access      :   public
* @see         :   
*/
function cleanData() {
    try{
        $('#batch_id').val(0);
        $('#batch_name').val('');
        $('#batch_position').val(0);
        $('#batch_unit').val(0);
        $('#batch_from').val('');
        $('#batch_to').val('');
        $('#search_from').val('');
        $('#search_to').val('');
        //remove all tr but not first and add new row
        $('#table_member_list tbody').empty();
        $('#table_reviewer_list tbody').empty();
        addRowTableMember();
        addRowTableReviewer();
        //Delete button remove
        $('#table_member_list tbody tr td:last-child').empty();
        $('#table_reviewer_list tbody td:last-child').empty();
        //refresh user list in select tag
        disableSelectedUsers();
        //focus to batch name input
        $('#batch_name').focus();
        //clean all message error in all element
        validateModule.clearAllError(_objAssessmentBatch);
        validateModule.clearErrorItem($('#batch_position').parent(), CONSTANTS.msgRequired);
        validateModule.clearErrorItem($('#batch_unit').parent(), CONSTANTS.msgRequired);
        //clean row selected in batch table
        $('#table_batch_list').find('.row-selected').removeClass('row-selected');
        ////set up select pluggin on select element
        selectComponent.selectSearch();
        selectComponent.select();
    } catch (e) {
        alert('cleanData: ' + e.message);
    }
} 
/**
* filter data batch list
*
* @author      :   Trivh - ANS848 - 2018/10/12 - create
* @param       :   
* @return      :   null
* @access      :   public
* @see         :   
*/
function fillterDataBatchList() {
    try {
        var check = checkDate('search');
        if(check) {
            var searchKey = $('#search_batch').val();
            //init datatable when enter search key
            $('#table_batch_list').DataTable().search(searchKey).draw();
            //set tabindex again for table
            setTabIndexForTable(10);
        }else {

        }
    } catch (e) {
        alert('fillterDataBatchList: ' + e.message);
    }
} 
/**
* check required in Table
*
* @author      :   ANS848 - 2018/10/15 - create
* @param       :
* @return      :   null
* @access      :   public
* @see         :   init
*/
function checkRequiredInTable(){
    try {
        var flag        = true;
        if($('#table_member_list tbody tr.tr-table').length > 0){
            $('#table_member_list tbody tr').each(function () {
                validateModule.clearErrorItem($(this).find('.select-member').parent(), CONSTANTS.msgRequired);
                var user_id = parseInt($.mbTrim($(this).find('option:selected').val()));
                if(user_id == -1 || user_id == 0){
                    flag = validateCustomComponent($(this).find('.select-member'), CONSTANTS.msgRequired);
                }
            });
        }
        if($('#table_reviewer_list tbody tr.tr-table').length > 0){
            $('#table_reviewer_list tbody tr').each(function () {
                validateModule.clearErrorItem($(this).find('.select-reviewer').parent(), CONSTANTS.msgRequired);
                var user_id = parseInt($.mbTrim($(this).find('option:selected').val()));
                if(user_id == -1 || user_id == 0){
                    flag = validateCustomComponent($(this).find('.select-reviewer'), CONSTANTS.msgRequired);
                }
            });
        }
        return flag;
    } catch (e) {
        alert('checkRequiredInTable: ' + e.message);
    }
} 
/**
 * check date
 *
 * @author      :   ANS848 - 2018/10/15 - create
 * @param       :
 * @return      :   null
 * @access      :   public
 * @see         :   init
 */
function checkDate(type='') {
    try {
        var flag     = true;
        var msg      = _text[15];
        var fromDate = $.mbTrim($("#" + type + "_from").val());
        var toDate   = $.mbTrim($("#" + type + "_to").val());
        //check if false so display message error into date to element
        if (!dateModule.checkFromTo(fromDate,toDate)) {
            $("#" + type + "_to").errorStyle(msg);
            flag = false;
        }else {
            //clear message error in date to element
            validateModule.clearErrorItem($("#" + type + "_to"), msg);
        }
        return flag;
    } catch (e) {
        alert('checkDate: ' + e.message);
    }
} 








