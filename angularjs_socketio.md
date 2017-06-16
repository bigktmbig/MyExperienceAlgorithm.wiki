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

