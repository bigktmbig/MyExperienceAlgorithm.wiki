* handle singgle or double quote in php to json:
`str_ireplace("'",  "&apos;", $string);` and `str_ireplace("\\", "&bsol;", $string);` and `str_ireplace('"',  "&quot;", $string);`