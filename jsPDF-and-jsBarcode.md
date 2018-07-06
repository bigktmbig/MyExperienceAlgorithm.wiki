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
<div class="renderMe" style="width:300px;">
  <p>Test</p>
  1 2 3 4 5
  <br />
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
  <br />
</div>
<div class="renderMe" style="width:300px;">
  <p>Test</p>
  1 2 3 4 5
  <br />
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
  <br />
</div>
<div class="renderMe" style="width:300px;">
  <p>Test</p>
  1 2 3 4 5
  <br />
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
  <br />
</div>
<div class="renderMe" style="width:300px;">
  <p>Test</p>
  1 2 3 4 5
  <br />
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
  <br />
</div>
<div class="renderMe" style="width:300px;">
  <p>Test</p>
  1 2 3 4 5
  <br />
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
  <br />
</div>
<div class="renderMe" style="width:300px;">
  <p>Test</p>
  1 2 3 4 5
  <br />
  <img src="http://i.imgur.com/phhLOjM.jpg" alt="" width="175">
  <br />
</div> 
<button type="button" id="pdfDownloader">jsPDF</button>


