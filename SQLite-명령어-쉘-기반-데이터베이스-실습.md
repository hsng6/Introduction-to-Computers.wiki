## 1. 실습 결과
- sqlite3.exe 실행 화면

<img width="497" height="99" alt="image" src="https://github.com/user-attachments/assets/3c30a737-8586-4e25-abb0-ddefc0b1fe3a" />


- 테이블 생성, 확인

<img width="458" height="211" alt="image" src="https://github.com/user-attachments/assets/555e58d3-b924-48b5-8923-b8efbbc4ab6c" />

- 데이터 INSERT, SELECT

<img width="600" height="382" alt="image" src="https://github.com/user-attachments/assets/ba64c3ae-7710-4e4b-8347-93662de99764" />

- DB 파일 저장하고 다시 열기

<img width="459" height="149" alt="image" src="https://github.com/user-attachments/assets/1e5ffdcb-5d74-4768-919b-ec69049cb7d9" />

## 2. 실습소감
 이번 실습을 통해 SQLite의 기본적인 사용 흐름을 처음부터 끝까지 직접 따라 해볼 수 있었다.
그동안 SQL 문법만 이론으로 접했을 때는 단순히 명령어를 외우는 느낌이었지만,
이번에 명령행에서 테이블을 만들고 데이터를 삽입해 보면서
데이터베이스가 실제로 어떻게 동작하는지 훨씬 더 구체적으로 이해할 수 있었다. 특히 PRIMARY KEY가 중복되었을 때 실제로 오류가 발생하는 과정을 보면서 제약 조건이 왜 필요한지 체감할 수 있었다. 그냥 “중복 안 됨”이라는 문장으로 배우는 것보다 직접 오류 메시지를 보는 게 훨씬 기억에 남았다. 또 .save와 .open 명령을 사용해 메모리 DB와 파일 DB의 차이를 경험한 것도 의미 있었다. 평소에는 프로그램 안에서 DB가 어디에 저장되는지 크게 신경 쓰지 않았는데, 직접 파일로 저장해 보고 다시 불러오는 과정을 거치니까 데이터베이스가 실제로 어떤 식으로 관리되는지 이해가 더 잘 되었다. 전체적으로 짧은 실습이었지만 SQL 문법, 제약 조건, DB 저장 구조 같은 기본 개념을 한 번에 정리할 수 있어서 도움이 많이 된 시간이었다.