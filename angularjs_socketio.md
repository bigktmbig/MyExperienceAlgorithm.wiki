`function get_data () {`
`http.get(api_url, function (data) {`
`$timeout(function (){`
`$rootScope.$broadcast('get_data', data);`
`});`
`})`
`}`

`var destroy_data = $scope.$on('get_data', function () {`
`//do something`
`});`
`$scope.$on('$destroy', destroy_data);`

** EXPORT PDF **
$scope.exportData = function(){

            const PAGE_HEIGHT = 787;                                                                                                                                                            
            const PAGE_WIDTH = 500;
            // const PAGE_HEIGHT = 700;
            // const PAGE_WIDTH = 500;
            const content = [];
            const splitImage = function(img, content, callback) {
                return function () {
                    const canvas = document.createElement('canvas');
                    const ctx    = canvas.getContext('2d');
                    const printHeight = img.height * PAGE_WIDTH / img.width;

                    canvas.width = PAGE_WIDTH;

                    for (let pages = 0; printHeight > pages * PAGE_HEIGHT; pages++) {
                        canvas.height = Math.min(PAGE_HEIGHT, printHeight - pages * PAGE_HEIGHT);
                        ctx.drawImage(img, 0, -pages * PAGE_HEIGHT, canvas.width, printHeight);
                        content.push({ image: canvas.toDataURL(), margin: [0, 5], width: PAGE_WIDTH });
                    }

                    callback();
                }
            };

            html2canvas(document.getElementById('extable')).then(function(canvas) {
                var data = canvas.toDataURL();
                var width = canvas.width;
                var height = canvas.height;
                var image = data;
                var printHeight = height * PAGE_WIDTH / width;

                console.log(PAGE_WIDTH);
                console.log(PAGE_HEIGHT);
                console.log(printHeight);
                if (printHeight > PAGE_HEIGHT) {
                    var img = new Image();
                    img.onload = splitImage(img, content, function () {
                        var docDefinition = {                          
                            content: content
                        };
                        pdfMake.createPdf(docDefinition).download("barcode.pdf");
                    });
                    img.src = image;
                    return;
                }

                content.push({ image, margin: [0, 5], width: PAGE_WIDTH });
                var docDefinition = {                          
                    content: content
                };
                pdfMake.createPdf(docDefinition).download("barcode.pdf");
            });
        }

* export custom size: 
$scope.exportData = function(){

            const PAGE_HEIGHT = $scope.barcode_size?(1*$scope.barcode_size.height/0.264583):(22/0.264583);                                                                                                                                                            
            const PAGE_WIDTH = $scope.barcode_size?(1*$scope.barcode_type*$scope.barcode_size.width/0.264583):(35/0.264583);;
            const content = [];
            const splitImage = function(img, content, callback) {
                return function () {
                    const canvas = document.createElement('canvas');
                    const ctx    = canvas.getContext('2d');

                    for (let pages = 0; img.height > pages * PAGE_HEIGHT; pages++) {
                        canvas.height = Math.min(PAGE_HEIGHT, img.height - pages * PAGE_HEIGHT);
                        ctx.drawImage(img, 0, -pages * PAGE_HEIGHT, canvas.width, img.height);
                        content.push({ image: canvas.toDataURL(), margin: [0, 0], width: PAGE_WIDTH, height: PAGE_HEIGHT });
                    }
                    callback();
                }
            };

            html2canvas(document.getElementById('export_barcode')).then(function(canvas) {
                var data = canvas.toDataURL();
                var width = canvas.width;
                var height = canvas.height;
                var image = data;
                if (height > PAGE_HEIGHT) {
                    var img = new Image();
                    img.onload = splitImage(img, content, function () {
                        var docDefinition = {                          
                            content: content,
                            pageSize: {
                                width: PAGE_WIDTH,
                                height: PAGE_HEIGHT
                            },
                            pageMargins: [0,0,0,0]
                        };

                        pdfMake.createPdf(docDefinition).download("barcode.pdf");
                    });
                    img.src = image;
                    return;
                }

                content.push({ image, margin: [0, 5], width: PAGE_WIDTH });
                var docDefinition = {                          
                    content: content
                };
                pdfMake.createPdf(docDefinition).download("barcode.pdf");
            });
        }
