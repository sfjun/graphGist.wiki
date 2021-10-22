라이브 콘솔 
http://console.neo4j.org/

로컬 GraphGist 만들기

사이트 참조 
https://gist.github.com/jexp/70296ce410ff431ddbef
install-graphgist.sh

git clone https://github.com/neo4j-contrib/rabbithole
cd rabbithole
mvn clean test-compile 
mvn exec:java&


git 다운로드
>
Git-2.33.1-64-bit.exe
설치

>powershell 실행
>cd my // 폴더로 이동
git clone https://github.com/neo4j-contrib/rabbithole
>>
my/rabithole 폴더 생성

mvn 다운로드
>
apache-maven-3.8.3-bin.zip
압축해제, 
my 폴더로 이동

>>
my/apache-maven-3.8.3

>
고급설정/시스템에 path 정보 등록
>>
C:\my\apache-maven-3.8.3\bin

mvn 실행
>mvn clean test-compile 

>mvn exec:java&
&에러 빼고 실행

웹서버 접속 가능
>http://localhost:8080
기본화면 출력

================================================================
 # If you don't trust us on this :) you can also run the graphgist locally


>pwd.
>>my

>git clone https://github.com/neo4j-contrib/graphgist
>>my/graphgist 폴더 생성

>cd graphgist

>
sed -e 's/:neo4j-version:.*/:neo4j-version: local/g' gists/syntax.adoc > gists/my-graph-use-case2.adoc
>>sed 명령이 안되어서 수작업으로 진행
>
python -m SimpleHTTPServer&
>> Because I am using Python 3 the module SimpleHTTPServer has been replaced by http.server, at least in Windows.

PS C:\my\graphgist> python -m SimpleHTTPServer
C:\Python38\python.exe: No module named SimpleHTTPServer
PS C:\my\graphgist> python -m http.server
Serving HTTP on :: port 8000 (http://[::]:8000/) ...

>
open http://localhost:8000/?http%3A%2F%2Flocalhost%3A8000%2Fgists%2Fmy-graph-use-case.adoc

>>
type에러 발생

>
http://localhost:8000/index.html?http%3A%2F%2Flocalhost%3A8000%2Fgists%2Fmy-graph-use-case.adoc

>>
오류
AsciiDoc 소스 구문 분석 중 오류 - TypeError:
null의 속성을 읽을 수 없습니다('join' 읽기).



