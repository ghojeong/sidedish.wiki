- 타이틀 별로 구분하여 issue란에 게시
- `❓` == 논의가 필요한 사항

<br>

### 메인 화면 UI 구성

`#View` `#ViewController`

- [ ] Table View or Collection View 생성
- [ ] 반찬 Custom Cell 생성
  - [ ] 설명 레이블 wrap 가능하도록 구현
- [ ] Section Header Custom Cell 생성
  - [ ] 각 Header 타이틀 적용
- [ ] 모든 아이폰 사이즈에 대응하도록 Auto-Layout 적용

<br>

### 상세 페이지 UI 구성

`#View` `#ViewController`

- [ ] 메인 화면과 네비게이션으로 연결
- [ ] 반찬 이미지 Scroll View (페이징 방식)
- [ ] 상세 페이지 Scroll View (세로 스크롤)
  - [ ] ❓ 기본 정보 영역: 개별 View로 구현
  - [ ] 이미지 영역: content size에 따라 늘어나도록 구현
- [ ] 모든 아이폰 사이즈에 대응하도록 Auto-Layout 적용

<br>

### CocoaPods: Toaster 적용

`#View` `#ViewController` &  `#package`

- [ ] Toaster 패키지 설치
- [ ] 메인 화면의 섹션 제목 영역 터치 시 상품 개수 표시

<br>

### 반찬/반찬 정보 모델 생성

`#Entity` 

- [ ] 반찬 & 반찬 목록 모델 설계 및 구현
- [ ] Codable 하도록 구현

<br>

### 로컬 저장소 구축

`#Storage` 

- [ ] Core Data or Realm or SQLite? 생성
- [ ] CRUD 메소드 구현

<br>

### 네트워크 모델 생성

`#Network` 

- [ ] ❓❓❓ 로그인 이후 사용자 정보 저장/담당하는 객체 생성
- [ ] 서버에서 JSON 데이터 받아오는 객체 생성
  - [ ] Section 별로 GET할 수 있도록 구현

<br>

### ❓ Repository 구축

`#Repository` 

> repository: 네트워크든 로컬이든 무관하게 데이터를 불러와서 use case에 전달해줄 수 있는 층위

- [ ] 로컬 저장소, 네트워크 모델 연결(?)
- [ ] 로컬/네트워크 정보를 어디서 불러올 지 판단하는 로직 생성

이미지 캐싱

- [ ] 캐싱 로직 생성 (캐싱 시점, 보관 기간 등)

<br>

### 메인 화면 상품 정보 로드 [GET]

 `#ViewModel` ↔️  `#UseCase` ↔️ `#Repository`

- [ ] 앱 구동 시 상품 정보 불러와서 표시하도록 구현
- [ ] 데이터가 없더라도 흰 화면이 표시되지 않도록 사용성 개선

<br>

### 상세 페이지 정보 로드 [GET]

 `#ViewModel` ↔️  `#UseCase` ↔️ `#Repository`

- [ ] 상품 cell 터치 시 상품 정보 불러와서 표시하도록 구현
- [ ] 데이터가 없더라도 흰 화면이 표시되지 않도록 사용성 개선

<br>

### 상품 구매 기능 [POST]

 `#View` `#ViewController` ↔️ `#ViewModel` ↔️ `#UseCase` ↔️ `#Repository`

- [ ] 반찬 재고 유무에 따라 상세 페이지 구매 버튼 활성화 상태 변경
- [ ] 반찬 구매 버튼 터치 시 서버에 주문 요청
- [ ] ❓ 주문 불가 시 주문 불가 알림 -> Alert?
- [ ] 주문 완료 응답 시 메인 화면으로 돌아가도록 구현