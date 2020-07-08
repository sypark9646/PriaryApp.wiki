

* collection

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|collectionId|varchar(40)|컬렉션 번호(PK)|NOT NULL|
|collectionName|Text|컬렉션 이름|NOT NULL|
|collectionMadeDate|DateTime|컬렉션 생성 날짜|NOT NULL|
|collectionModifyDate|DateTime|컬렉션 최종 수정 날짜|NOT NULL|
|collectionOrder|Integer|컬렉션 순서||
|collectionThumnail|Text|컬렉션 썸네일 위치||
|collectionCategory|Text|컬렉션 카테고리||

* collectionItem

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|collectionItemId|varchar(40)|컬렉션 아이템 번호(PK)|NOT NULL|
|collectionId|varchar(40)|컬렉션 번호(FK)|NOT NULL|
|collectionItemMadeDate|DateTime|컬렉션 아이템 생성 날짜|NOT NULL|
|collectionItemModifyDate|DateTime|컬렉션 아이템 최종 수정 날짜|NOT NULL|
|collectionItemPicPath|Text|컬렉션 아이템 갤러리 위치 경로||
|collectionItemText|Text|컬렉션 아이템 코멘트||
|collectionItemPlace|Text|컬렉션 아이템 장소명||

* Trip

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|tripId|varchar(40)|여행 기록 번호(PK)|NOT NULL|
|tripName|Text|여행 이름|NOT NULL|
|tripStart|DateTime|여행 시작일|NOT NULL|
|tripEnd|DateTime|여행 종료일|NOT NULL|
|tripPicturePath|Text|여행 커버 사진 갤러리 위치 경로||

* Diary

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|diaryId|varchar(40)|일지 번호(PK)|NOT NULL|
|tripId|varchar(40)|여행 번호(FK)|NOT NULL|
|tripIndex|Integer|여행 날짜 중 몇째 날인지|NOT NULL|
|diaryDate|DateTime|일지 작성 날짜|NOT NULL|
|diaryText|Text|일지 내용||

* Memo

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|memoId|varchar(40)|메모장 번호(PK)|NOT NULL|
|tripId|varchar(40)|여행 기록 번호(FK)|NOT NULL|
|tripIndex|Integer|여행 날짜 중 몇째 날인지(FK)|NOT NULL|
|diaryId|varchar(40)|일지 번호(FK)|NOT NULL|
|memoDate|DateTime|메모 작성 날짜|NOT NULL|
|memoText|Text|메모 내용||
|memoPlace|Text|메모 작성 위치 이름||
|memoPicturePath|Text|메모 사진 경로||

* GPS

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|gpsId|varchar(40)|GPS 번호(PK)|NOT NULL|
|tripId|varchar(40)|여행 번로(FK)|NOT NULL|
|tripIndex|Integer|여행 날짜 중 몇째 날인지(FK)|NOT NULL|
|gpsLatitude|REAL|위도||
|gpsLongitude|REAL|경도||
|gpsTime|DateTime|gps 위치 시간||

--- 추후 추가

* User

|변수명|데이터 타입|설명||
|------------|-----------|------------|--------|
|userId|varchar(40)|유저 번호(PK)|NOT NULL|
|userName|varchar(40)|유저 이름||
|userMessage|Text|상태메세지||
|userBirth|DateTime|생년월일||
|userPicturePath|Text|프사 주소||