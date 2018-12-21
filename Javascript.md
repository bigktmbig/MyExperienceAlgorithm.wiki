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
    $("html, body").delay(1000).animate({
        scrollTop: $('.bokrm-wrap-item[data-date="' + data + '"]').offset().top 
    }, 2000);
}
