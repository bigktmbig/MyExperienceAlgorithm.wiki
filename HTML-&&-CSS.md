==================================2018/12/26: telephone and email
1. <a href="tel:035111111"></a>
2. <a href="mailto:123@gmail.com"></a>
================================================================================2019/02/01 remove autocomplete on input
1.PC: <input type="text" name="title" autocomplete="new-title" />
2. mobile: <input type="text" name="title" autocomplete="off" />
=======================================================2020/03/02 checkbox, radio
* HTML:
`<div class="radio">`
    `<label>`
        `<input tabindex="1" type="radio" name="radio" class="styled" />`
    `</label>`
`</div>`
`<div class="radio-horizontal">`
    `<label>`
        `<input tabindex="1" type="radio" name="radio" class="styled" />`
    `</label>`
`</div>`
`<div class="checkbox">`
    `<label>`
        `<input class="styled" type="checkbox" name="checkbox" tabindex="6">`
    `</label>`
`</div>`
`<div class="checkbox-horizontal">`
    `<label>`
        `<input class="styled" type="checkbox" name="checkbox" tabindex="6">`
    `</label>`
`</div>`

* CSS: 
`.checkbox-horizontal, .radio-horizontal {`
    `display: inline-block !important;`
`}`

* USe uniform.js