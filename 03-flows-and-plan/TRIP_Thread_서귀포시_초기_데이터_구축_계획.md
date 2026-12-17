# TRIP Thread 서귀포시 초기 데이터 구축 계획

첫 사용자가 서귀포시의 관광지·카페·음식점을 검색하고, 상세 정보를 확인한 뒤 여행방에 공유할 수 있도록 장소 데이터를 준비한다. **1차 작업은 TourAPI 목록과 상세 정보 수집, 정제, MySQL 적재 및 검증까지 진행한다.**

## 확정 범위

- 한국관광공사 TourAPI에서 제주특별자치도(`50`) 서귀포시(`130`)에 해당하는 장소를 수집한다.
- 외부 ID, 장소명, 주소, 좌표, 카테고리, 대표 이미지를 검증하고 필수값이 빠진 항목은 제외한다.
- MySQL `places.region`은 모든 대상에 **`제주특별자치도 서귀포시`**로 통일한다. 공급자와 외부 ID가 동일한 장소는 기존 내부 ID를 유지해 피드·채팅·일정에서 같은 장소를 참조하게 한다.
- TourAPI가 제공하는 소개문은 `places.description`에 저장한다. AI 요약이 없어도 기본 정보와 좌표를 조회할 수 있어야 한다.
- **기본 정보를 먼저 적재한다.** 상세 요청이 계속 실패하면 해당 `contentId`만 별도로 기록하고 다음 실행에서 그 건만 보완한다.

## 카테고리 매핑과 수집 규모

**카페에는 찻집과 기타 음료점도 포함한다.** TourAPI 음식점 중 중분류가 `FD05`인 장소는 모두 `CAFE`로 저장한다. 2026년 12월 17일 조회에서 이 기준을 통과한 카페 후보는 카페 69건, 찻집 2건, 기타 음료점 1건이다.

| TourAPI 분류 | 저장 코드 | 원본 | 대표 이미지 누락 | 적재 후보 |
| --- | --- | ---: | ---: | ---: |
| 관광지(`12`) | `ATTRACTION` | 250 | 12 | 238 |
| 음식점(`39`) 중 `FD05` 전체 | `CAFE` | 80 | 8 | 72 |
| 음식점(`39`) 중 그 외 유효한 중분류 | `RESTAURANT` | 185 | 35 | 150 |
| **합계** | | **515** | **55** | **460** |

수집 시점에 필수값과 중복 여부를 다시 검증한다. 화면의 ‘전체’는 카테고리 필터를 생략해 조회한다.

## 수집과 적재 순서

서버에서 `bootstrap` 프로필을 명시적으로 켜면 `TourApiPlaceSeeder`가 수집 순서를 제어한다. TourAPI 호출과 파일 입출력은 DB 트랜잭션 밖에서 수행하고, 장소 저장과 소개문 갱신은 `place` 서비스와 MyBatis 매퍼가 짧은 트랜잭션으로 처리한다.

1. **표본 확인** — 관광지·카페·음식점별 표본으로 목록 필드와 상세 응답의 `contentId`, `overview`를 확인한다. HTTP 이미지의 HTTPS 호환성도 아래 기준으로 점검한다. 표본 응답은 본 수집에서 재사용한다.
2. **목록 확보** — `areaBasedList2`에 `lDongRegnCd=50`, `lDongSignguCd=130`을 지정한다. `contentTypeId` 12와 39를 각각 마지막 페이지까지 읽고 유형별 `totalCount`와 수신 건수를 대조한다. 누락된 페이지가 있으면 해당 페이지만 다시 확보한 뒤 적재한다.
3. **정제와 기본 정보 적재** — 아래 규칙에 따라 검증하고 `contentId` 기준으로 중복을 제거한다. `(external_provider, external_id) = ('TOUR_API', contentId)` 기준으로 새 행을 추가하거나 기존 기본 정보만 갱신한다. 이때 기존 소개문은 보존한다.
4. **소개문 보완** — 저장된 장소 중 소개문이 필요한 건에 한해 상세 스냅샷을 먼저 확인한다. 필요한 경우 `detailCommon2`를 호출하고 응답의 ID가 요청 ID와 일치할 때만 정제한 소개문을 저장한다.
5. **결과 대조** — 기본 정보 적재 결과와 상세 처리 결과를 따로 집계한다. 소개문 요청 실패가 남아 있으면 기본 정보 적재 완료와 상세 보완 대기 건수를 함께 표시한다.

## 필드별 정제 기준

| 항목 | 처리 규칙 |
| --- | --- |
| 지역과 필수값 | 원본 지역 코드가 서귀포시와 일치하는지 먼저 확인한다. `contentId`, `title`, `addr1`, 좌표, 카테고리, `firstimage` 중 공백 제거 후 비거나 유효하지 않은 항목이 있으면 사유별로 제외한다. |
| 좌표 | `mapy`를 위도, `mapx`를 경도로 읽는다. 숫자로 변환할 수 없는 값, 무한대, NaN, 0, 위·경도 반전, 제주 권역 밖의 값은 제외한다. 반전된 값을 자동 교정하지 않는다. |
| 대표 이미지 | `firstimage`를 `thumbnail_url`에 매핑한다. HTTP 표본은 호스트별로 경로와 쿼리를 유지해 HTTPS로 요청한다. 최종 URL이 HTTPS이고 응답이 200이며 이미지 형식으로 열리는지 확인한다. 확인된 호스트에만 전환을 적용하고 실패하거나 미확인인 경우 원본 URL을 유지해 별도 점검한다. |
| 소개문 | HTML 파서로 `script`·`style` 내용을 제거하고 `<br>`, `<br/>`, 문단 경계는 줄바꿈으로 바꾼다. 나머지 태그는 텍스트만 남긴다. `&amp;`, `&nbsp;`, 숫자 엔티티 등은 한 번만 해석한다. 줄바꿈 형식을 통일하고 연속 공백과 과도한 빈 줄을 정리한 뒤 양끝 공백을 없앤다. |

**좌표 검증 범위 제안** — 제주 본섬과 서귀포시 부속 도서를 포함하도록 위도 `33.05~33.65`, 경도 `126.10~127.00`을 양 끝 포함으로 적용한다. 서귀포시 판별은 법정동 코드로 하고, 이 사각 범위는 좌표 오류를 걸러내는 보조 기준으로 쓴다. 표본과 범위 밖으로 분류된 좌표를 검토해 정상 장소가 빠지는지 확인한다. [제주 지리적 위치 참고 자료](https://clik.nanet.go.kr/clikr-collection/policyinfo/74/644/2013/CLIKC2002144094163623_attach_1.pdf#page=49)

예를 들어 `바다&nbsp;전망<br>커피 &amp; 차`는 첫 줄에 ‘바다 전망’, 둘째 줄에 ‘커피 & 차’로 저장한다. 정상 응답에 소개문이 없거나 정제 후 비면 ‘원문 없음’으로 집계한다. 신규 행은 `NULL`을 허용하고 기존 소개문은 보존한다.

## 호출 절약과 실패 복구

**로컬 저장 방식 제안** — Git 저장소 밖의 지정 폴더에 수집 회차별로 원본 JSON을 보관한다. 목록은 유형·페이지별, 상세는 `contentId`별로 저장한다. 파일은 임시 파일에 쓴 후 교체하고, 인증키와 요청 URL은 기록하지 않는다.

- **간격과 횟수** — 기본안은 순차 호출과 요청 간 최소 300ms 간격이다. 타임아웃·일시적 서버 오류에는 같은 실행에서 최초 요청 후 최대 2회만 재시도한다. 대기 시간은 1초, 2초로 늘린다. HTTP 클라이언트의 자동 재시도까지 합쳐 ID당 최대 3회다.
- **실패 ID 관리** — 상세 조회가 끝내 실패한 `contentId`만 중복 없이 JSON 배열에 기록한다. 정상 응답에 소개문이 없는 건은 재시도 대상에서 뺀다. 재수집 중 성공한 건은 저장 확인 후 목록에서 제거하고, 다시 실패한 건은 다음 명시적 실행까지 남긴다. 같은 실행 안에서 실패 목록을 반복 처리하지 않는다.
- **중단과 재개** — 일일 한도 소진이나 인증 오류가 확인되면 외부 호출을 중단한다. 중단으로 미처 요청하지 못한 건은 진행 상태로 구분해 재개한다. 파일 저장 후 DB 반영에 실패했다면 저장된 응답을 다시 적용한다. 정상 상세 응답과 이미 저장된 소개문을 활용해 중복 호출을 방지한다.

## 백엔드 파일별 구현 설계

현재 서버의 `bootstrap`과 `place` 패키지에는 빈 디렉터리만 있다. 기존 [설정 스캔](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/src/main/java/com/tripthread/TripThreadApplication.java), [매퍼 스캔](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/src/main/java/com/tripthread/global/config/MyBatisConfig.java), [TourAPI·MyBatis 설정](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/src/main/resources/application.yml)을 재사용한다. 아래 파일명과 내부 메서드는 구현 제안이다.

### 수집과 정제

Java 경로는 `main-server/src/main/java/com/tripthread/domain/` 기준이다.

| 제안 파일 | 담당 작업 |
| --- | --- |
| `bootstrap/TourApiPlaceSeeder.java` | `@Profile("bootstrap")`을 적용한 `ApplicationRunner`로 실행한다. 모드와 회차를 확인하고, 목록 검증 → 기본 정보 저장 → 상세 보완 → 결과 집계를 진행한다. |
| `bootstrap/config/TourApiProperties.java` | 기존 `app.tour-api.base-url`과 `service-key`를 바인딩한다. 온라인 요청 직전에만 키를 검사한다. |
| `bootstrap/config/PlaceSeedProperties.java` | `app.bootstrap.places` 아래 실행 모드, 스냅샷 폴더, 지역 코드, 페이지 크기, 호출 간격과 재시도 상한을 바인딩한다. 실행 모드의 기본값은 두지 않는다. |
| `bootstrap/client/TourApiClient.java` | Java 21 HTTP 클라이언트로 목록·상세 JSON을 받아 HTTP 상태와 본문 결과 코드를 모두 검사한다. 타임아웃, 호출 간격, 재시도 횟수를 한 곳에서 관리한다. |
| `bootstrap/TourApiSnapshotStore.java` | 원본 JSON 읽기·검증·교체, 실패 ID 관리, 동일 회차의 중복 실행 방지를 맡는다. API 호출과 DB 갱신은 실행기가 담당한다. |
| `bootstrap/TourApiPlaceNormalizer.java` | 목록 JSON에서 필드명과 코드값을 읽어 지역·필수값·좌표·길이를 검증하고 장소 저장용 레코드 또는 제외 사유를 반환한다. 상세 원문의 HTML도 여기서 정제한다. |

### 장소 저장

| 제안 파일 | 담당 작업 |
| --- | --- |
| `place/enums/PlaceCategory.java` | `ATTRACTION`, `CAFE`, `RESTAURANT`를 정의한다. TourAPI 코드 판별은 수집 단계에서 끝낸다. |
| `place/dto/PlaceSeed.java` | 검증된 `externalId`, `name`, `region`, `category`, `address`, `latitude`, `longitude`, `thumbnailUrl`을 전달한다. 외부 ID는 문자열, 좌표는 `BigDecimal`을 사용한다. |
| `place/service/PlaceSeedService.java` · `place/service/PlaceSeedServiceImpl.java` | 기본 정보 저장, 소개문 보유 여부 조회, 소개문 보완을 제공한다. 저장은 메서드별 트랜잭션으로 처리하고 조회에는 `readOnly = true`를 적용한다. |
| `place/mapper/PlaceSeedMapper.java` | `@Mapper` 인터페이스로 저장·조회·갱신 SQL을 호출한다. 여러 인자에는 각각 `@Param`을 붙인다. |
| `main-server/src/main/resources/mapper/place/PlaceSeedMapper.xml` | 매퍼 전체 클래스명을 네임스페이스로 지정하고 `#{}` 바인딩과 명시적 컬럼을 사용한다. |

**도메인 간 호출 제안** — `bootstrap`에서 `place`의 서비스만 호출한다. 아래 인터페이스는 두 도메인에 영향을 주므로 구현 전에 팀과 이름·입력·반환 의미를 합의한다. 기존 공개 API와 DB 스키마만으로 이번 수집 결과를 저장할 수 있다.

| 서비스 호출 제안 | 매퍼와 저장 규칙 |
| --- | --- |
| `applyBasicPlaces(List<PlaceSeed>)` | `insertOrUpdatePlaces`로 검증된 목록을 저장한다. `INSERT … ON DUPLICATE KEY UPDATE`에서 공급자는 `TOUR_API`로 고정하고 기존 기본 필드만 갱신한다. 내부 ID와 소개문을 보존한다. `selectPlaceIdsByExternalIds`로 대상 전체를 대조하고 외부 ID와 내부 ID의 대응표를 반환한다. |
| `findDescribedIds(List<String>)` | `selectDescribedExternalIds`로 대상 중 소개문이 비어 있지 않은 외부 ID 집합을 한 번에 가져온다. 입력이 비면 빈 집합을 반환한다. |
| `applyDescription(String externalId, String description)` | `updateMissingDescription`으로 공급자와 외부 ID가 일치하고 기존 소개가 비어 있을 때만 갱신한다. 영향 행이 0이면 대상 존재와 기존 소개를 재확인한다. 대상 행이 없으면 저장 오류로 보고한다. |

기본 정보는 목록 수집과 정제를 마친 뒤 한 트랜잭션에서 저장한다. SQL을 여러 묶음으로 나눠도 한 묶음이 실패하면 기본 정보 변경 전체를 롤백한다. 기본 정보 커밋 후 상세 처리를 시작하고, 소개문은 건별로 커밋한다. 적재 수는 UPSERT 영향 행 합계 대신 저장 대상 외부 ID와 실제 DB 행을 대조해 확인한다.

### 설정과 의존성

- **`main-server/src/main/resources/application-bootstrap.yml` 신규** — 지역 `50/130`, 유형 `12/39`, 페이지당 100건, 순차 호출 간격 300ms, 연결 5초·응답 10초, 추가 재시도 2회를 초기값으로 제안한다. 지역 코드와 저장할 지역명은 한 쌍으로 검증한다. 수집용 실행에서는 웹 서버를 `127.0.0.1`의 임시 포트로 제한하고 개발 도구의 자동 재시작을 끈다.
- **[서버 의존성](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/pom.xml)** — JSON은 기존 Jackson을 사용한다. HTML 문단·엔티티 처리는 `org.jsoup:jsoup`을 직접 의존성으로 추가하는 안이다. 구현 시 프로젝트와 호환되는 버전을 명시하고 의존성 트리를 검토한다.
- **[서버 실행 안내](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/README.md)** — 구현 검증을 마친 뒤 실행 모드, 필요한 설정 이름, 결과 확인과 복구 방법을 기재한다. 인증키는 기존 로컬 설정이나 `TOUR_API_SERVICE_KEY`로 주입한다. 예외 메시지에도 인증키와 요청 URL이 남지 않도록 한다.

## 스냅샷 구조와 재실행 방식

회차는 같은 시점의 목록과 그 목록에서 파생된 상세 응답의 묶음이다. 다음은 Windows 로컬 폴더 예시다. 실제 경로는 실행 시 지정한다.

```text
C:\SSAFY\data\trip-thread\seogwipo\run-001\
├── manifest.json
├── list\
│   ├── 12\page-001.json
│   └── 39\page-001.json
├── detail\
│   └── <contentId>.json
└── failed-content-ids.json
```

- `manifest.json`에는 지역·유형·정렬·페이지 크기, 수집 시각, 유형별 총건수, 완료 단계와 표본에서 HTTPS가 검증된 호스트를 기록한다. 조건이 다르면 새 회차를 사용한다. 원본 파일은 정제 전에 저장하고 오류 응답이 정상 파일을 덮어쓰지 못하게 한다.
- 같은 회차는 한 프로세스만 갱신한다. 목록의 총건수가 도중에 바뀌거나 같은 ID의 기본 정보가 충돌하면 해당 회차 적재를 보류하고 원인을 알린다. 값이 같은 중복은 한 건으로 집계한다.
- 상세 응답을 파일에 먼저 저장한 뒤 DB에 반영한다. 중단 후에는 DB 소개문, 정상 상세 파일, 실패 ID를 대조해 남은 작업을 구한다. 성공 응답에 원문이 없는 경우도 정상 파일로 보관한다. DB에만 있던 소개문은 스냅샷으로 새 DB를 복원할 때 누락될 수 있으므로 해당 건수를 보고한다.

### 실행 모드

| 모드 | 동작과 종료 기준 |
| --- | --- |
| `sample` | 목록을 순서대로 읽어 세 분류의 유효 표본을 확보하고 상세와 이미지 호환성을 확인한다. 표본 응답과 점검 결과만 로컬에 저장한다. |
| `collect` | 같은 회차의 표본과 완료 페이지를 재사용한다. 기본 정보를 저장한 뒤 DB에 소개문이 있거나 정상 상세 파일이 있으면 상세 호출을 건너뛴다. 이미 실패로 기록된 ID는 `retry`에서 처리한다. 중단된 회차도 이 모드로 재개한다. |
| `retry` | 실행 시작 시 `failed-content-ids.json`을 한 번만 읽는다. 원본 목록은 로컬 파일로 대조한다. 해당 회차의 실패 ID 중 DB 소개문과 정상 상세 파일이 모두 없는 건만 호출한다. 목록이 비어 있으면 호출 없이 종료한다. |
| `replay` | 선택한 회차의 로컬 JSON을 지정한 DB에 적재한다. TourAPI·이미지 요청과 원본·실패 목록 갱신은 0회다. 목록이 불완전하면 쓰기 전에 중단하고, 상세 파일 누락은 별도 집계한다. |

**호출량 예시** — 이전 조사 기준으로 목록은 관광지 3페이지와 음식점 3페이지다. 상세 460건을 한 번씩 호출하면 목록을 합쳐 466회다. 이는 표본 응답을 재사용하고 재시도와 기존 소개문이 없는 경우의 계산이다. 실행 전에 실제 남은 한도를 확인하고 결과에 목록·상세·재시도 횟수를 구분해 남긴다.

### 구현 후 실행 예시

`main-server`에서 Java 21, 로컬 DB 연결, JWT 설정을 준비한다. 첫 검증에는 격리된 MySQL을 사용하고, 실행 전 대상 스키마와 회차를 확인한다. 아래는 표본 확인을 위한 PowerShell 명령 제안이다.

```powershell
$seedDirectory = 'C:/SSAFY/data/trip-thread/seogwipo/run-001'
$seedMode = 'sample'
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local,bootstrap" "-Dspring-boot.run.arguments=--app.bootstrap.places.mode=$seedMode --app.bootstrap.places.directory=$seedDirectory"
```

표본 확인 후 같은 경로에서 `$seedMode`를 `collect`로 바꿔 한 번 실행한다. 결과에 실패 ID가 남으면 다음 실행에서 `retry`를 선택한다. 재적재 검증은 격리 DB 연결을 확인하고 `replay`로 실행한다. 매번 완료 요약을 확인한 뒤 로컬 서버를 `Ctrl+C`로 종료한다. 일반 `local` 실행은 수집기를 등록하지 않는다.

## 구현 순서와 단계별 검증

구현을 시작할 때 최신 `develop`에서 장소 수집용 작업 브랜치를 준비하고, 팀과 `PlaceSeedService`의 범위를 확인한다. 테스트 파일 경로는 `main-server/src/test/java/com/tripthread/domain/` 기준이다.

| 순서 | 구현 단위 | 통과 기준 |
| --- | --- | --- |
| 1 | 설정과 실행 진입점 | `bootstrap/TourApiPlaceSeederTest.java`에서 일반 기동 시 실행 0회, 잘못된 모드·경로·지역은 첫 요청과 쓰기 전에 차단하는지 확인한다. |
| 2 | 목록·상세 클라이언트와 스냅샷 | `bootstrap/client/TourApiClientTest.java`와 `bootstrap/TourApiSnapshotStoreTest.java`에서 가짜 HTTP 응답과 임시 폴더를 사용한다. 본문 오류, 잘못된 ID, 응답 중단, 손상된 JSON, 호출 한도 중단, 횟수 제한을 검증한다. |
| 3 | 정제 규칙과 표본 점검 | `bootstrap/TourApiPlaceNormalizerTest.java`에서 세 분류, 필수값, 좌표, HTML, 엔티티, DB 길이 초과를 검증한다. 이후 `sample`에서 실제 응답 필드명과 HTTPS 이미지 표본을 확인하고 정제 규칙을 조정한다. |
| 4 | 장소 서비스·매퍼 | `place/service/PlaceSeedMySqlIntegrationTest.java`에서 최초 삽입, 동일 ID 재적재, 기본 정보 변경, 소개문 보존, 묶음 저장 도중 실패 시 롤백을 격리 MySQL로 검증한다. |
| 5 | 기본 정보 우선 저장과 상세 복구 | 실행기 테스트에서 상세 요청 직전에 기본 정보 커밋을 확인한다. 가짜 응답으로 실패 3건 → 1건 → 0건, DB 커밋 전후 중단, 원문 없음, 재실행 시 이미 완료된 ID 건너뛰기를 검증한다. |
| 6 | 전체 수집과 재현 검증 | 격리 DB에서 `collect`와 필요한 `retry`를 수행한다. 별도의 빈 검증 스키마에서 같은 회차를 `replay`로 두 번 적용한다. 완료 기준을 만족하면 검증한 회차를 지정한 개발 DB에 `replay`로 적재한다. |

**MySQL 격리 방법** — [기존 통합 테스트](https://github.com/TRIP-Thread/main-server/blob/e6dae7bf8477a0f08d3978c9049fd78cdbe2087a/src/test/java/com/tripthread/domain/auth/service/AuthMySqlIntegrationTest.java)처럼 별도 `PLACE_IT_DB_URL`, `PLACE_IT_DB_USERNAME`, `PLACE_IT_DB_PASSWORD`를 사용하고 `place_it_*` 전용 스키마에서만 실행한다. [실행 DDL](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/src/main/resources/db/schema.sql)은 첫 부분에서 `USE trip_thread`를 실행하므로 테스트 초기화 시 원본의 `CREATE TABLE IF NOT EXISTS places` 구문만 대상 스키마에 적용한다. Maven 통합 테스트용 환경변수와 수집기 실행용 Spring 데이터소스 설정은 별개다.

**검증 명령 제안** — `main-server`에서 다음 순서로 실행한다. 통합 테스트는 결과의 실제 실행 건수와 건너뛴 건수까지 확인한다.

```powershell
.\mvnw.cmd -B "-Dtest=TourApiPlaceSeederTest,TourApiClientTest,TourApiSnapshotStoreTest,TourApiPlaceNormalizerTest" test
.\mvnw.cmd -B "-Dtest=PlaceSeedMySqlIntegrationTest" test
.\mvnw.cmd -B test
```

## 완료 기준과 검증 예시

- **수량과 정합성** — 유형별 수신 건수에서 제외·중복을 차감한 고유 ID와 DB에서 해당 ID로 조회한 행이 일치한다. 모든 대상의 지역명이 `제주특별자치도 서귀포시`이고, 세 분류별 표본의 주소·좌표·소개문·이미지를 원본과 대조한다. 460건은 이전 조사에서 얻은 비교 수치다.
- **오류 입력** — 빈 좌표, `(0, 0)`, 반전 좌표, 범위 밖 좌표와 경계값을 각각 검증한다. HTML·엔티티가 섞인 소개문, 빈 소개문, HTTPS 실패 표본도 확인한다.
- **실패 복구** — 예를 들어 기본 정보 460건 중 상세 3건이 재시도 후에도 실패하면 460건을 유지하고 3개 ID만 기록한다. 다음 실행에서 2건이 복구되면 1개 ID만 남는다. 성공한 457건과 목록의 재호출은 0회다.
- **재적재** — 격리된 MySQL에서 같은 JSON을 두 번 적용한다. 외부 호출 없이 내부 ID와 행 수가 유지되고 빈 소개문이나 오류로 기존 설명이 지워지지 않는지 검증한다. 일반 서버 기동 시에도 수집 호출이 0회인지 확인한다.

## 후속 MVP 작업

장소 적재 검증 후 저장된 장소를 바탕으로 AI 장소 요약과 초기 AI 소개 피드를 생성한다. 초기 피드의 선정 기준과 건수는 해당 단계에서 정한다.

## 남은 확인 사항

사용자가 정할 1차 범위와 분류·복구 정책은 확정했다. 구현 전에는 도메인 간 서비스 계약을 팀과 확인한다. 표본 단계에서 좌표 범위, 소개문 정제 결과와 이미지의 HTTPS 호환성을 검증한다. 파일명, 실행 옵션, 호출 간격과 대기 시간은 설계 제안값이다.

[장소 및 초기 콘텐츠 요구사항](../02-specs/TRIP_Thread_요구사항_명세서.md) · [초기 데이터 구축 운영 규격](https://github.com/TRIP-Thread/docs/blob/c7b3673131a3f2729e9ccf1adc8b52da5a7942fd/api/place-feed.md) · [MySQL 테이블 정의](https://github.com/TRIP-Thread/main-server/blob/08b7c9e829fd309cfe627c78c7a9458539f7f1c5/src/main/resources/db/schema.sql) · [한국관광공사 국문 관광정보 서비스](https://www.data.go.kr/data/15101578/openapi.do)
