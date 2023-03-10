
With the authentication activity comes specific datas, that have very precise pattern. Here is a dictionnary of what are the data we use, their type, their pattern and other specification. 

### User account entity 

|Conceptual name of the property  | Generic data type | Management rules |
|---------------------------------|-------------------|------------------|
|Internal identifier              |      Texte        |   required, pattern = Firstname first letter + Lastname max 6 first letters + hiring date ddmmyy    |  
|Internal email                   |      Texte        |   required, standard email address format     |
|Password                         |      Texte        |   required, pattern = length [8, 42] + at least 1 upper and lower letter, at least 1 digit, at least 1 of %*!     |
|Role                             |      Select       |   required


### Role entity

|Conceptual name of the property  | Generic data type | Management rules |
|---------------------------------|-------------------|------------------|
|Role | Texte | 3 roles : ROLE_DEV, ROLE_TECH_LEAD, ROLE_MANAGER |
