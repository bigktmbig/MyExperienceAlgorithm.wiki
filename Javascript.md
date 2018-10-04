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
        var tmpMonth = j + 1;
        if(tmpMonth == 2) {
            if(isLeapYear(i)) {
                tmpEndDate   = '29';
            }else {
                tmpEndDate   = '28';
            }

        }else if ([4,6,9,11].indexOf(tmpMonth) > -1) {
            tmpEndDate   = '30';
        }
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
console.log(dateRange('2016/02/12','2016/11/25'));