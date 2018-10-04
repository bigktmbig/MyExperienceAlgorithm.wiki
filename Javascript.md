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







