* endDate.toLocaleDateString('ja-JP'); //2018/12/15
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
==============================scroll to element
function scrollToDiv(data) {
    $("html, body").delay(300).animate({
        scrollTop: $('.bokrm-wrap-item[data-date="' + data + '"]').offset().top 
    }, 1500);
=================================2018/12/26: create calendar

function createCalendarBookingRoomMobile(paramYear, paramMonth, paramDate, action, table) {
    try {
        //-------------------------------------------------------//
        // SET TABLE => to create 
        var table = typeof table !== "undefined" ? table : 'tbl-bokrm-top';

        //-------------------------------------------------------//
        // GET DATE NOW => check date current
        var date          = new Date();
        var thisYear      = date.getFullYear();
        var thisMonth     = date.getMonth()+1;
        var thisDate      = date.getDate();
        
        //-------------------------------------------------------//
        // GET DATE TO REFER
        var getDateMobile = getDateBookingRoomMobile(paramYear, paramMonth, paramDate, 'td-bokrm', table);
        
        //-------------------------------------------------------//
        // SET DATE STATUS
        var getYear       = getDateMobile.getYear;
        var getMonth      = getDateMobile.getMonth.toString().length == 1 ? '0'+getDateMobile.getMonth.toString() : getDateMobile.getMonth;
        var getDate       = getDateMobile.getDate;
        
        var element = $('#view-mobile .mb-calendar #bokrm_top_calendar .' + table);
        
        // focus date
        var numberRow        = getDateMobile.dataDate.length;
        
        // remove backgound chosen
        element.find('.' + table + ' tbody tr td').removeClass('date-chosen');

        // render
        element.each(function(k, h) {
            var _this        = $(this);
            _this.find('tbody tr').each(function(i, e) {
                if (i < numberRow) {
                    $(e).find('td').each(function(j, td){
                        // set text color for date of other month
                        if(getDateMobile.dataDate[i][j][4]) {
                            $(td).addClass('other-month');
                        }
                        // set disabled for date of other month in the past and less than current date, sunday, saturday
                        if(getDateMobile.dataDate[i][j][5]) {
                            $(td).addClass('disabled-date');
                        }
                        //set date choose for curent date
                        if(getDateMobile.dataDate[i][j][6]) {
                            $(td).addClass('date-choose');
                        }
                        $(td).text(getDateMobile.dataDate[i][j][2]);

                        // add prefix 0 before what the dates less than 10
                        if(getDateMobile.dataDate[i][j][1] < 10) {
                            getDateMobile.dataDate[i][j][1] = '0' + getDateMobile.dataDate[i][j][1];
                        } 
                        if(getDateMobile.dataDate[i][j][2] < 10) {
                            getDateMobile.dataDate[i][j][2] = '0' + getDateMobile.dataDate[i][j][2];
                        }
                        $(td).attr('data-display-date', getDateMobile.dataDate[i][j][0] + '/' + getDateMobile.dataDate[i][j][1] + '/' + getDateMobile.dataDate[i][j][2]);
                    });
                }
            });
        });
        setHeightScreenAgain('mb-calendar');
    } catch(e) {
        console.log('createCalendarBookingRoomMobile: ' + e);
    }
}
 
function createCalendarHtmlBookingRoom(row, nameClass, table) {
    try {
        var html = '';
        var calendarHtml = "<tr>\
                            <td class='"+nameClass+"'></td>\
                            <td class='"+nameClass+"'></td>\
                            <td class='"+nameClass+"'></td>\
                            <td class='"+nameClass+"'></td>\
                            <td class='"+nameClass+"'></td>\
                            <td class='"+nameClass+"'></td>\
                            <td class='"+nameClass+"'></td>\
                        </tr>";
        for (var i = 0; i < row; i++) {
            html += calendarHtml;
        }

        $('.'+table+' tbody').append(html);
    } catch(e) {
        console.log('createCalendarHtmlBookingRoom: ' + e);
    }
}

function getDateBookingRoomMobile(paramYear, paramMonth, paramDate, nameClass, table) {
    try {
        var array1Date         = [];
        var totalDate          = 0;
        var numberRow          = 0;
        var startDate          = 0;
        var array2Date         = [];
        
        var date               = new Date();
            date               = new Date(date.setFullYear(paramYear, paramMonth, paramDate));
        var getYear            = date.getFullYear();
        var getMonth           = date.getMonth();
        var getDate            = date.getDate();
        var getTime            = date.getTime();
        
        var firstDayOfMonth    = date.setDate(1);
        var positionFirstDay   = new Date(firstDayOfMonth).getDay();
        
        var lastDayOfMonth     = new Date(getYear, getMonth + 1, 0).getDate();
        var positionLastDay    = new Date(getYear, getMonth + 1, 0).getDay();
        
        var newFirstDayOfMonth = new Date(firstDayOfMonth);
        
        basicStartDate         = newFirstDayOfMonth.setDate(newFirstDayOfMonth.getDate() - newFirstDayOfMonth.getDay());
        
        totalDate              = positionFirstDay + lastDayOfMonth + (6 - positionLastDay);
        numberRow              = totalDate/7;

        // create html
        $('.'+table+' tbody').empty();
        createCalendarHtmlBookingRoom(numberRow, nameClass, table);

        for(var i = 0; i < totalDate; i++) {
            newStartDate = new Date(basicStartDate).setDate(new Date(basicStartDate).getDate() + i);

            var tmpNewStartDate = new Date(newStartDate);

            array1Date.push([   
                                tmpNewStartDate.getFullYear(),
                                tmpNewStartDate.getMonth() + 1,
                                tmpNewStartDate.getDate(),
                                tmpNewStartDate.getDay(),
                                tmpNewStartDate.getMonth() != getMonth ? 1 : 0,
                                (tmpNewStartDate.getTime() < getTime) ? 1 : 0,
                                (getDate == tmpNewStartDate.getDate() && tmpNewStartDate.getMonth() == getMonth) ? 1 : 0,
                            ]);
        }

        for(var j = 0; j < numberRow; j++) {
            array2Date.push(array1Date.slice(j*7, j*7 + 7));
        }

        return {
                dataDate: array2Date,
                getYear: getYear,
                getMonth: getMonth+1,
                getDate: getDate
            };
    } catch(e) {
        console.log('getDateBookingRoomMobile: ' + e);
    }
}

==========================================2018/12/26 set height for slick slide
/**
 * set height for slide
 *
 * @author      :   
 * @author      :
 * @param       :   {string}    
 * @return      :   null
 * @access      :   public
 * @see         :   init
 */
function setHeightScreenAgain(screen = '') {
    try {
        var heightScreen    = $(window).outerHeight();
        var heightSlide     = $('.slick-current .' + screen).outerHeight(true) + 90;
        
        if (heightScreen < heightSlide) {
            $(document).find('.slick-list.draggable').height(heightSlide - 90);
        } else {
            if (heightScreen > (heightSlide + 30 + 60)) {//30: margin-bottom of #mb-slide, 60: menu bottom
                $(document).find('.slick-list.draggable').height(heightScreen - 90 - 30 - 60);// 90: header, 30: margin-bottom of #mb-slide, 60: menu bottom
            } else {
                $(document).find('.slick-list.draggable').height(heightScreen - 90 + 30);// 90: header, 30: disparity of margin bottom and menu bottom (60 - 30)
            }
            
        }
    } catch(e) {
        alert('setHeightScreenAgain: ' + e);
    }
}
================================================2018/01/03 weekrange
function weekRange(start, end, firstDayName, lastDayName) {
    try {
        var results    = [];
        var days       = {sun:0,mon:1,tue:2,wed:3,thu:4,fri:5,sat:6};
        var firstDay   = days[firstDayName.toLowerCase().substr(0,3)];
        var lastDay    = days[lastDayName.toLowerCase().substr(0,3)];
        // Copy start date
        var endDate    = new Date(end);
        var fromDay    = new Date(start);
        var toDay      = new Date(start);
        var dayOfStart = fromDay.getDay();
        var isStart    = (dayOfStart == 0 || dayOfStart == 6) ? false : true;
        // Shift to next of required days
        if(isStart) {
            fromDay.setDate(fromDay.getDate() + (firstDay - fromDay.getDay() - 7) % 7);
        }else {
            fromDay.setDate(fromDay.getDate() + (firstDay - fromDay.getDay() + 7) % 7);
        }
        toDay.setDate(toDay.getDate() + (lastDay - toDay.getDay() + 7) % 7);
        // While less than end date, add dates to result array
        do {
            var tmpDate = {};
            if(isStart) {
                tmpDate.date_from = start;
                isStart = false;
            }else {
                tmpDate.date_from = fromDay.toLocaleDateString('ja-JP');
            }
            if(toDay >= endDate) {
                tmpDate.date_to = end;
            }else {
                tmpDate.date_to = toDay.toLocaleDateString('ja-JP');
            }
            //Add dates to date list
            results.push(tmpDate);
            //increasing date up to a week
            fromDay.setDate(fromDay.getDate() + 7);
            toDay.setDate(toDay.getDate() + 7);
        }while (fromDay <= endDate)
        return results;
    } catch (e) {
        console.log('weekRange: ' + e.message);
    }
} 
=======================================0219/01/05 replace
var arrb = ['12', '13', '14', '15'];
var str = "@!@ fsd@!@ sdf@!@df sds";
var res = str;
arrb.forEach(function (item) {
    res = res.replace(/@!@/, item.toString());
    console.log(res);
});
setTimeout(function() {
    console.log(res);
}, 2000);