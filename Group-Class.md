# Group Class
This page documents all the functions that are available in the Group Class
***
## GetGroupInfo
Function Type: json

Parameters:
- int GroupId

Returns: 
- Name
- Id
- Owner
   - Name
   - Id
- Logo Url (EmblemUrl)
- Description
- Roles
   - Name
   - Id (Rank Id 0-255)

Example:
```c++
json data = cblox::Group::GetGroupInfo(2958402);
std::cout << data << std::endl;
```
