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
===========================================