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
var loading = true;
		$(window).scroll(function(){
			if(loading==true){
				if(($(window).scrollTop()+$(window).height())>($('#container_categories').height() + 523)){}
})

** find and set value by class name **
$('#categories_filter_'+categories[i_jc]+' select.prices').on('change', function (evt) {
						$(this).parents('.freshspoke-header-section__filter_select').find('input.filter-pri').val(evt.target.selectedOptions[0].value);
					});