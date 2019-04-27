## Group Class
This page documents all the functions that are available in the Group Class
***
### GetGroupInfo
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
***
### GetGroupAllies
Function Type: json

Parameters:
- int groupId

Returns: 
- Groups
   - Name
   - Id
   - Owner
       - Name
       - Id
   - EmblemUrl
   - Description
   - Roles
       - Name
       - Rank 

Example:
```c++
json data = cblox::Group::GetGroupAllies(2958402);
std::cout << data << std::endl;
```
***
### GetGroupGames
Function Type: json

Parameters:
- int groupId

Returns:
- Games
    - Name
    - Id
    - Description
    - Created
    - Updated
 

Example:
```c++
json data = cblox::Group::GetGroupGames(2958402);
std::cout << data << std::endl;
```

