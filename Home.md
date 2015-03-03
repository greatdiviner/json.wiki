# Serialize from json_value to string:
std::wstring str= json::json_value::to_string(val);

# Deserialize from string to json_value:
json::json_value val = json::json_value::from_string(str);
