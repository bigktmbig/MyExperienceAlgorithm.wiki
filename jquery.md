**add custom method validation**
`$(document).ready(function () {`
    `$.validator.addMethod("regex", function(value, element, regexpr) {          `
     `return regexpr.test(value);`
   `}, "Please enter a valid email.");`

    `$("#register_form").validate({`
      `// debug: true,`
      `rules: {`
        `"user[first_name]": {required: true},`
        `"user[last_name]": {required: true},`
        `"user[email]": {required: true, regex: /^([\w-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([\w-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$/ },`
        `"user[password]": {required: true, minlength: 8, maxlength: 20},`
        `"user[password_confirmation]": {required: true, equalTo: "#password"}`
      `}`
    `});`
  `});`


**hide modal**
$(document).on('hidden.bs.modal', function () {
		$('#image-gallery-image').attr('src', "");
	});

** scroll call ajax **
`$(window).scroll(function(){`
        `if($(window).scrollTop() + $(window).height() > $(document).height() - 100) {`
            `$('.s3cc-fixed').css('position','static');`
        `}else{`
            `$('.s3cc-fixed').css('position','fixed');`
        `}`
    `});`

or
`$(window).on("scroll", function() {`
	`var scrollHeight = $(document).height();`
	`var scrollPosition = $(window).height() + $(window).scrollTop();`
	`if ((scrollHeight - scrollPosition) / scrollHeight === 0) {`
	    `// when scroll to bottom of the page`
	`}`
`});`