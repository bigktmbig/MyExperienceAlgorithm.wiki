* handle singgle or double quote in php to json:
`str_ireplace("'",  "&apos;", $string);` and `str_ireplace("\\", "&bsol;", $string);` and `str_ireplace('"',  "&quot;", $string);`

=====================2018/12/21
* group data by column same value
1. function array_group_by(array $arr, callable $key_selector) {
  $result = array();
  foreach ($arr as $i) {
    $key = call_user_func($key_selector, $i);
    $result[$key][] = $i;
  }  
  return $result;
}
$grouped = array_group_by($data, function($i){  return $i[0]; });
2.$group = array();

foreach ( $array as $value ) {
    $group[$value['id']][] = $value;
}
===========================================2018/12/21
1. return current date to end date of month
public function getListDays($sStartDate, $sEndDate){ 
        $sStartDate   = date("Y/m/d", strtotime($sStartDate));  
        $sEndDate     = date("Y/m/d", strtotime($sEndDate));  
        
        $aDays[]      = $sStartDate;  
        $sCurrentDate = $sStartDate;  

        // While the current date is less than the end date  
        while($sCurrentDate < $sEndDate){  
            // Add a day to the current date  
            $sCurrentDate = date("Y/m/d", strtotime("+1 day", strtotime($sCurrentDate)));  

            // Add this new day to the aDays array  
            $aDays[] = $sCurrentDate;  
        }  

        return $aDays;  
   }  

=============================================2018/12/26 strtotime
$tmpDate = str_replace('/', '-', $datetime);
        $delta   = strtotime('now') - strtotime($tmpDate);
======================================================2019/01/18 check user agent
$iPad    = stripos($_SERVER['HTTP_USER_AGENT'],"iPad");