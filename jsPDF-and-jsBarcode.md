* js
$(document).ready(function() {
  $("#pdfDownloader").click(function() {

    var pdf = new jsPDF('p', 'pt', 'a4');
    pdf.deletePage(1);

    var pdfName = 'test.pdf';

        var options = {split: false};

        var $divs = $('.renderMe'); 
        var numRecursionsNeeded = $divs.length - 1;
        var currentRecursion=0;

        function recursiveAddHtmlAndSave(currentRecursion, totalRecursions){
            if(currentRecursion==totalRecursions){
                pdf.save(pdfName);
            }else{
                currentRecursion++;
                pdf.addPage(250,350);
                pdf.fromHTML($('.renderMe')[currentRecursion], 15, 20, options, function(){
                    console.log(currentRecursion);
                    recursiveAddHtmlAndSave(currentRecursion, totalRecursions)
                });
            }
        }

            recursiveAddHtmlAndSave(currentRecursion, numRecursionsNeeded);
  });
})

*html
<div class="renderMe">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
</div>
<div class="renderMe">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
</div>
<div class="renderMe">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
</div>
<div class="renderMe">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
</div>
<div class="renderMe">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
</div>
<div class="renderMe">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
</div> 
<button type="button" id="pdfDownloader">jsPDF</button>



* resolve 2:
*html
<div class="renderMe" style="width:70mm;height:22mm;">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="70" height="22">
</div>
<div class="renderMe" style="width:70mm;height:22mm;">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="70" height="22">
</div>
<div class="renderMe" style="width:264.566929px;height:83.149606px;">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="100%" height="100%">
</div>
<div class="renderMe" style="width:264.566929px;height:83.149606px;">
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="100%" height="100%">
</div>
<button type="button" id="pdfDownloader">jsPDF</button>

* js
$(document).ready(function() { $("#pdfDownloader").click(function() {

var pdf = new jsPDF('p', 'mm', 'a4');
pdf.deletePage(1);

var pdfName = 'test.pdf';

  var options = {split: false};

  var $divs = $('.renderMe'); 
  var numRecursionsNeeded = $divs.length - 1;
  var currentRecursion=0;

  function recursiveAddHtmlAndSave(currentRecursion, totalRecursions){
      if(currentRecursion==totalRecursions){
          pdf.save(pdfName);
      }else{
          currentRecursion++;
          pdf.addPage(70,22);
          pdf.fromHTML($('.renderMe')[currentRecursion], 0, 0, options, function(){
              console.log(currentRecursion);
              recursiveAddHtmlAndSave(currentRecursion, totalRecursions)
          });
      }
  }

      recursiveAddHtmlAndSave(currentRecursion, numRecursionsNeeded);
}); })


