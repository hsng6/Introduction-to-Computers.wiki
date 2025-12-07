## 1. 실습 환경

<img width="1870" height="40" alt="image" src="https://github.com/user-attachments/assets/c038c6b2-51b3-49aa-a72f-436532217d5b" />

## 2. SQL 실행 결과

### 2.1 A-1

<img width="786" height="288" alt="image" src="https://github.com/user-attachments/assets/bb9ba17c-ecfc-4316-8bad-1d1ff42b112b" />

<img width="957" height="208" alt="image" src="https://github.com/user-attachments/assets/9d7d346b-1303-4fed-bc8a-c2f79db71e19" />

### 2.2 A-2

<img width="1111" height="411" alt="image" src="https://github.com/user-attachments/assets/793a2673-2575-471b-a7b6-d28168e5d8b8" />

<img width="1075" height="95" alt="image" src="https://github.com/user-attachments/assets/63c6eac3-1778-453e-aa18-2e6ff6393081" />

### 2.3 B-1

<img width="1116" height="303" alt="image" src="https://github.com/user-attachments/assets/766abd21-347a-4880-8dc4-4f7a7386ed0d" />

<img width="1010" height="123" alt="image" src="https://github.com/user-attachments/assets/8d18c97b-5e55-4a3c-a6e4-7d01b4ef29a1" />


### 2.4 B-2

<img width="652" height="182" alt="image" src="https://github.com/user-attachments/assets/b8153fcc-17ae-4e98-972a-0066582989b9" />

<img width="1025" height="127" alt="image" src="https://github.com/user-attachments/assets/4f4f813f-29c4-4ba9-b38b-62715503a673" />


### 2.5 B-3

<img width="1012" height="39" alt="image" src="https://github.com/user-attachments/assets/0a815031-7773-4f72-9a36-f7a7f91799f0" />

### 2.6 B-4

<img width="742" height="280" alt="image" src="https://github.com/user-attachments/assets/2d46b82e-bfe5-48b0-a1c6-a8d11b5d04d3" />

<img width="1056" height="100" alt="image" src="https://github.com/user-attachments/assets/22fe219d-25c2-4194-84f8-82f1df7a9ba2" />

## 3. 개념정리

### 3.1 관계 스키마 VS 속성
- 관계 스키마 : 테이블이 어떤 구조로 이루어져 있는지 정리한 일종의 설계도이다. 테이블 이름뿐 아니라 어떤 속성들이 포함되는지, 각 속성이 어떤 자료형을 갖는지, 그리고 필요한 제약조건까지 함께 정의한다.

- 속성 : 설계도 안에 들어가는 개별 열로, 각 속성은 고유한 도메인을 가지며 실제 데이터가 저장되는 위치가 된다.

- 차이점 : 스키마는 테이블 전체의 구성(자료형 , 속성 집합, 제약조건 등)을 정의하고, 속성은 그 중에서 실제 데이터를 담는 각각의 항목을 의미한다.

### 3.2 DROP VS DELETE
- DELETE : 실습에서 사용했던 것처럼, 테이블 안에 들어 있는 데이터(행, 튜플)만 지우는 명령어이다. 조건을 주면 해당 조건에 맞는 데이터만 삭제되고, 테이블 구조 자체는 그대로 남아 있다.

- DROP : 데이터만 지우는 것이 아니라, 테이블 자체를 완전히 삭제하는 명령어이다. 테이블 이름, 속성 구조, 제약조건까지 모두 사라지기 때문에 다시 사용할 수 없다.

- 차이점 : DELETE는 테이블 내부의 데이터만 제거하는 명령어이고, DROP은 테이블 전체를 제거하는 명령어이다