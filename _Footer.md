# Python 공부
## 1. 텍스트 파일 가공하기

텍스트 파일을 읽어올 때 `open` 을 사용함.

`f = open('...txt', 'r')` # 내용을 읽을 때

`f = open('...txt', 'w')` # 내용을 새로쓸 때

`f = open('...txt', ' a')` # 내용을 추가할 때

`f.close()` # **Python** 내에서 파일을 사용한 후 반드시 닫아줘야 함.

1. `'w'`, `'a'`

   `f.write('...')` # 문자열을 텍스트 파일에 작성하기. `'a'` 모드에서는 원래 텍스트 뒤로 추가됨.

2. `'r'`

   `f.read()` # 인터프리터에서 한번 읽으면 커서 위치가 맨 끝으로 이동함.

   `f.seek(0)` # 커서 위치를 다시 맨 앞으로.

   `f.read()` # 다시 읽을 수 있음.

   `string = f.read()` # str 형태로 변수에 저장.

`with open ('...txt', 'r') as f:
f에 수행할 명령`

***

> 한글파일 codecs 에러 해결

> `import codecs`

> `f = codecs.open('...txt', 'r', utf-8)`

> `f.read()`

