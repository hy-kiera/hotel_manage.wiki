### mariaDB JDBC 연동 확인하는 방법

> maria db cmd접속

mysql -uroot //초기설치시 비밀번호 없이 접근가능
***


> 초기설치시 비밀번호 생성하기 

mysql -uroot   
use mysql;  
update user set password=password('1234') where user='root';  
FLUSH PRIVILEGES;  
***

> 초기설치 이후 cmd 접속방법

mysql -uroot -p 입력 후 password입력.

***



![image](https://user-images.githubusercontent.com/29560815/48491379-c7bc8b80-e86a-11e8-98bc-53bc054b8c27.png)

개인적으로 jdbc연동 확인하고 싶으시면 이런식으로 root에 비밀번호 설정한 뒤 jdbc connection 코드 돌려보시면 될거같아요!