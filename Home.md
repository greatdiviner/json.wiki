# Serialize:
std::wstring str= json::json_value::to_string(val);

# Deserialize:
json::json_value val = json::json_value::from_string(str);
