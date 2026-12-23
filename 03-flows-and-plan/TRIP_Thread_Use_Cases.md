# TRIP Thread 유스케이스 다이어그램 v4.1

기준: 최종 확정된 요구사항 명세서 v1.1 · 비즈니스 정책서 · ERD v1.3. P0/P1 범위를 반영하며 P2 및 명시적 제외 기능은 제외한다.

## 표기법

- 실선: 액터와 유스케이스의 연관 관계
- `«include»`: 기본 유스케이스 → 반드시 수행하는 포함 유스케이스
- `«extend»`: 선택적·조건부 확장 유스케이스 → 기본 유스케이스
- 노란색 점선: P1 (구현 우선순위이며 extend 여부와는 별개)
- Mermaid flowchart의 둥근 노드로 유스케이스, 사각 노드로 액터를 표현한다.

## 1. 전체 유스케이스

```mermaid
flowchart LR
    G["비회원"]
    U["회원"]
    T["여행방 참여자"]
    A["관리자"]
    subgraph S["TRIP Thread"]
        direction TB
        AUTH(["회원가입·로그인·비밀번호 재설정"])
        N(["공지사항 조회"])
        MY(["회원·프로필 관리"])
        F(["피드·게시물 관리"])
        P(["장소 탐색·개인 저장"])
        R(["여행방 생성·초대 응답"])
        C(["여행방 관리·채팅·공유"])
        L(["공동 일정 관리"])
        I(["AI 추천 일정 관리"])
        AN(["공지사항 관리"])
    end
    G --- AUTH & N
    U --- N & MY & F & P & R
    T --- C & L & I
    A --- AN
    T -->|"회원 권한"| U
    A -->|"회원 권한"| U
```

## 2. 회원·인증·공지

```mermaid
flowchart LR
    G["비회원"]
    U["회원"]
    A["관리자"]
    E["SMTP 이메일 서비스"]
    subgraph S["TRIP Thread — 회원·인증·공지"]
        direction TB
        R(["회원가입"])
        EC(["가입 이메일 인증"])
        SEND(["가입 코드 발송"])
        VERIFY(["가입 코드 검증"])
        ED(["이메일 중복 확인"])
        ND(["닉네임 중복 확인"])
        L(["로그인"])
        LO(["로그아웃"])
        PW(["비밀번호 재설정"])
        PC(["재설정 이메일 코드 발송·검증"])
        RESET(["새 비밀번호 설정"])
        WD(["회원 탈퇴"])
        WC(["현재 비밀번호 확인"])
        US(["사용자 검색"])
        PR(["작성자 프로필 조회"])
        MY(["마이페이지 조회"])
        NM(["닉네임 수정"])
        PP(["프로필 사진 수정·삭제"])
        NL(["공지 목록 조회"])
        NS(["공지 상세 조회"])
        NC(["공지 작성"])
        NE(["공지 수정"])
        NX(["공지 삭제"])
    end
    G --- R & L & PW & NL & NS
    U --- LO & WD & US & PR & MY & NM & PP & NL & NS
    A --- NC & NE & NX
    E --- SEND & PC
    R -. "«include»" .-> EC
    R -. "«include»" .-> ND
    EC -. "«include»" .-> SEND
    EC -. "«include»" .-> VERIFY
    SEND -. "«include»" .-> ED
    PW -. "«include»" .-> PC
    PW -. "«include»" .-> RESET
    WD -. "«include»" .-> WC
    NM -. "«include»" .-> ND
    NM -. "«extend»" .-> MY
    PP -. "«extend»" .-> MY
    NS -. "«extend»" .-> NL
    classDef actor fill:#e9f3ff,stroke:#456b92,color:#17354a
    classDef p0 fill:#f2faf9,stroke:#087e82,color:#17354a
    classDef p1 fill:#fff4db,stroke:#c28a2e,stroke-dasharray:5 3
    class G,U,A,E actor
    class R,EC,SEND,VERIFY,ED,ND,L,LO,PW,PC,RESET,WD,WC,US,PR,MY,NM,PP,NL,NS,NC,NE,NX p0
```

## 3. 피드·장소 탐색

```mermaid
flowchart LR
    U["회원"]
    T["여행방 참여자"]
    MAP["카카오맵 API"]
    subgraph S["TRIP Thread — 피드·장소 탐색"]
        direction TB
        F(["피드 목록 조회"])
        FDT(["게시물 상세 조회"])
        FF(["카테고리 필터 P1"])
        FC(["게시물 작성"])
        COURSE(["여행 코스 첨부 P1"])
        DAYS(["참여 여행방·DAY 선택 및 공개 장소 확인"])
        VIEWCOURSE(["코스 보기 · DAY별 방문 순서 P1"])
        IM(["이미지 첨부"])
        LINK(["모든 이미지 장소 연결"])
        ONE(["공통 장소 연결"])
        MULTI(["사진별 장소 연결"])
        CHECK(["등록 조건 검증"])
        IR(["첨부 이미지 삭제·순서 변경"])
        IV(["이미지 캐러셀 전환"])
        FE(["게시물 본문 수정"])
        FD(["게시물 논리 삭제"])
        LK(["좋아요 등록·취소"])
        FS(["게시물 공유"])
        PS(["장소 검색·필터"])
        PD(["장소 상세 조회"])
        AS(["선생성 AI 요약 조회"])
        MP(["지도 위치 표시"])
        PF(["관련 피드 조회"])
        PB(["개인 장소 저장·해제"])
        BL(["저장 장소 조회"])
        SH(["장소 공유"])
        PA(["공동 일정에 장소 담기"])
        SEL(["대상 여행방 결정"])
        POS(["후보지·DAY 선택"])
        REF(["공유 장소 ID 보존"])
    end
    U --- F & FDT & FC & FE & FD & LK & PS & PD & PB & BL
    T --- FS & SH & PA
    MAP --- MP
    FC -. "«include»" .-> IM
    FC -. "«include»" .-> LINK
    FC -. "«include»" .-> CHECK
    T --- COURSE
    COURSE -. "«extend»" .-> FC
    COURSE -. "«include»" .-> DAYS
    VIEWCOURSE -. "«extend»" .-> FDT
    PD -. "«extend»" .-> VIEWCOURSE
    ONE -->|"연결 방식"| LINK
    MULTI -->|"연결 방식"| LINK
    PD -. "«include»" .-> AS
    PD -. "«include»" .-> MP
    PD -. "«include»" .-> PF
    FS -. "«include»" .-> SEL
    FS -. "«include»" .-> REF
    SH -. "«include»" .-> SEL
    SH -. "«include»" .-> REF
    PA -. "«include»" .-> SEL
    PA -. "«include»" .-> POS
    FF -. "«extend»" .-> F
    FDT -. "«extend»" .-> F
    IR -. "«extend»" .-> FC
    IV -. "«extend»" .-> F
    IV -. "«extend»" .-> FDT
    LK -. "«extend»" .-> F
    LK -. "«extend»" .-> FDT
    FS -. "«extend»" .-> F
    FS -. "«extend»" .-> FDT
    PD -. "«extend»" .-> F
    PD -. "«extend»" .-> FDT
    PB -. "«extend»" .-> PD
    SH -. "«extend»" .-> PD
    PA -. "«extend»" .-> PD
    classDef actor fill:#e9f3ff,stroke:#456b92,color:#17354a
    classDef p0 fill:#f2faf9,stroke:#087e82,color:#17354a
    classDef p1 fill:#fff4db,stroke:#c28a2e,stroke-dasharray:5 3
    class U,T,MAP actor
    class F,FDT,FC,IM,LINK,ONE,MULTI,CHECK,IR,IV,FE,FD,LK,FS,PS,PD,AS,MP,PF,PB,BL,SH,PA,SEL,POS,REF p0
    class FF p1
```

## 4. 여행방·초대

```mermaid
flowchart LR
    U["회원"]
    T["여행방 참여자"]
    subgraph S["TRIP Thread — 여행방·초대"]
        direction TB
        RC(["여행방 생성"])
        PC(["공동 일정 자동 생성"])
        RL(["참여 여행방 목록 조회"])
        RD(["여행방 상세 조회"])
        RT(["여행 기간 변경"])
        DAY(["DAY 구성 갱신"])
        OVER(["초과 DAY 장소 후보지 이동"])
        RM(["참여·대기 멤버 목록 조회"])
        RX(["여행방 나가기"])
        LAST(["마지막 멤버 이탈 시 방·일정 논리 삭제"])
        VOID(["대기 초대 무효화"])
        IR(["받은 초대 조회"])
        IA(["초대 수락"])
        JOIN(["멤버 등록·참여 시점 기록"])
        IJ(["초대 거절"])
        IS(["사용자 초대"])
        US(["대상 검색·선택"])
        IC(["초대 가능 여부 검증"])
        RE(["거절 사용자 재초대"])
        IO(["보낸 초대 상태 조회"])
    end
    U --- RC & RL & IR & IA & IJ
    T --- RD & RT & RM & RX & IS & RE & IO
    RC -. "«include»" .-> PC
    RT -. "«include»" .-> DAY
    LAST -. "«include»" .-> VOID
    IA -. "«include»" .-> JOIN
    IS -. "«include»" .-> US
    IS -. "«include»" .-> IC
    RE -. "«include»" .-> IS
    RE -. "«extend»" .-> IO
    OVER -. "«extend»" .-> RT
    LAST -. "«extend»" .-> RX
    IS -. "«extend»" .-> RC
    IA -. "«extend»" .-> IR
    IJ -. "«extend»" .-> IR
    classDef actor fill:#e9f3ff,stroke:#456b92,color:#17354a
    classDef p0 fill:#f2faf9,stroke:#087e82,color:#17354a
    class U,T actor
    class RC,PC,RL,RD,RT,DAY,OVER,RM,RX,LAST,VOID,IR,IA,JOIN,IJ,IS,US,IC,RE,IO p0
```

## 5. 실시간 채팅·공유 장소

```mermaid
flowchart LR
    T["여행방 참여자"]
    subgraph S["TRIP Thread — 실시간 채팅·공유 장소"]
        direction TB
        CL(["채팅 목록 조회"])
        UN(["읽지 않은 메시지 표시"])
        CH(["참여 이후 채팅 내역 조회"])
        SEND(["텍스트 메시지 전송"])
        WS(["실시간 메시지 수신"])
        STORE(["메시지 저장"])
        MORE(["긴 메시지 더보기"])
        PS(["게시물 공유"])
        LS(["장소 공유"])
        REF(["공유 장소 ID 보존"])
        ALL(["공유 장소 모아보기"])
        ST(["공동 일정 등록 상태 확인"])
        PD(["장소 상세 조회"])
        ADD(["미등록 장소 일정 추가"])
        POS(["후보지·DAY 선택"])
        DEL(["등록 장소 일정 제거"])
        CONF(["제거 확인"])
        CDEL(["후보지 완전 제거"])
        DC(["DAY 장소 후보지 이동"])
        REC(["연결 오류 안내·복구 P1"])
    end
    T --- CL & CH & SEND & WS & PS & LS & ALL & PD & ADD & DEL
    CL -. "«include»" .-> UN
    SEND -. "«include»" .-> STORE
    PS -. "«include»" .-> REF
    PS -. "«include»" .-> STORE
    LS -. "«include»" .-> REF
    LS -. "«include»" .-> STORE
    ALL -. "«include»" .-> ST
    ADD -. "«include»" .-> POS
    DEL -. "«include»" .-> CONF
    MORE -. "«extend»" .-> CH
    PD -. "«extend»" .-> ALL
    ADD -. "«extend»" .-> ALL
    ADD -. "«extend»" .-> CH
    DEL -. "«extend»" .-> ALL
    DEL -. "«extend»" .-> CH
    CDEL -. "«extend»" .-> DEL
    DC -. "«extend»" .-> DEL
    REC -. "«extend»" .-> CH
    classDef actor fill:#e9f3ff,stroke:#456b92,color:#17354a
    classDef p0 fill:#f2faf9,stroke:#087e82,color:#17354a
    classDef p1 fill:#fff4db,stroke:#c28a2e,stroke-dasharray:5 3
    class T actor
    class CL,UN,CH,SEND,WS,STORE,MORE,PS,LS,REF,ALL,ST,PD,ADD,POS,DEL,CONF,CDEL,DC p0
    class REC p1
```

## 6. 공동 일정·AI 추천

```mermaid
flowchart LR
    T["여행방 참여자"]
    AI["LLM API"]
    subgraph S["TRIP Thread — 공동 일정·AI 추천"]
        direction TB
        V(["공동 일정 조회"])
        C(["후보지 추가"])
        D(["DAY 직접 추가"])
        DUP(["장소 중복 검사"])
        CD(["후보지 → DAY 이동"])
        DD(["DAY 간 이동"])
        DC(["DAY → 후보지 이동"])
        X(["후보지 완전 제거"])
        O(["방문 순서 변경"])
        M(["후보지 일괄 이동 P1"])
        MS(["후보지 다중 선택 P1"])
        LOCK(["일정 버전 검사"])
        CR(["충돌 안내·최신 일정 재조회"])
        G(["AI 추천 일정 생성"])
        INPUT(["등록 장소 및 여행 기간 조회"])
        TOOL(["장소 상세·좌표 조회"])
        VALID(["추천 결과 검증"])
        NONE(["등록 장소 없음 안내"])
        MISS(["누락 장소 안내"])
        RETRY(["오류·시간 초과 재시도"])
        R(["추천 결과 조회"])
        RE(["추가 요청으로 재생성"])
        SAVE(["AI 일정 이름 지정·저장"])
        LIMIT(["저장 한도 검증"])
        LIST(["저장 일정 목록 조회"])
        DETAIL(["저장 일정 상세 조회"])
        CMP(["저장 AI 일정 비교 P1"])
        DEL(["저장 일정 삭제"])
        APPLY(["공동 일정 적용"])
        CONF(["적용 확인"])
        OLD(["제거 장소 재등록 안내·처리"])
        OVER(["초과 DAY 후보지 이동 안내·처리"])
        EMPTY(["빈 일정 안내 P1"])
    end
    T --- V & C & D & CD & DD & DC & X & O & M & G & R & RE & SAVE & LIST & DETAIL & CMP & DEL & APPLY
    AI --- G
    C -. "«include»" .-> DUP
    C -. "«include»" .-> LOCK
    D -. "«include»" .-> DUP
    D -. "«include»" .-> LOCK
    CD -. "«include»" .-> LOCK
    DD -. "«include»" .-> LOCK
    DC -. "«include»" .-> LOCK
    X -. "«include»" .-> LOCK
    O -. "«include»" .-> LOCK
    M -. "«include»" .-> MS
    M -. "«include»" .-> LOCK
    G -. "«include»" .-> INPUT
    G -. "«include»" .-> TOOL
    G -. "«include»" .-> VALID
    RE -. "«include»" .-> G
    SAVE -. "«include»" .-> LIMIT
    APPLY -. "«include»" .-> CONF
    APPLY -. "«include»" .-> LOCK
    CR -. "«include»" .-> V
    CR -. "«extend»" .-> C
    CR -. "«extend»" .-> D
    CR -. "«extend»" .-> CD
    CR -. "«extend»" .-> DD
    CR -. "«extend»" .-> DC
    CR -. "«extend»" .-> X
    CR -. "«extend»" .-> O
    CR -. "«extend»" .-> M
    CR -. "«extend»" .-> APPLY
    NONE -. "«extend»" .-> G
    MISS -. "«extend»" .-> R
    RETRY -. "«extend»" .-> G
    RE -. "«extend»" .-> R
    RE -. "«extend»" .-> DETAIL
    SAVE -. "«extend»" .-> R
    DETAIL -. "«extend»" .-> LIST
    CMP -. "«extend»" .-> LIST
    DEL -. "«extend»" .-> DETAIL
    APPLY -. "«extend»" .-> R
    APPLY -. "«extend»" .-> DETAIL
    APPLY -. "«extend»" .-> CMP
    OLD -. "«extend»" .-> APPLY
    OVER -. "«extend»" .-> APPLY
    EMPTY -. "«extend»" .-> V
    classDef actor fill:#e9f3ff,stroke:#456b92,color:#17354a
    classDef p0 fill:#f2faf9,stroke:#087e82,color:#17354a
    classDef p1 fill:#fff4db,stroke:#c28a2e,stroke-dasharray:5 3
    class T,AI actor
    class V,C,D,DUP,CD,DD,DC,X,O,LOCK,CR,G,INPUT,TOOL,VALID,NONE,MISS,RETRY,R,RE,SAVE,LIMIT,LIST,DETAIL,DEL,APPLY,CONF,OLD,OVER p0
    class M,MS,EMPTY,CMP p1
```

## 7. 초기 콘텐츠 운영

```mermaid
flowchart LR
    OP["초기 데이터 구축 담당자"]
    TOUR["TourAPI"]
    AI["LLM API"]
    subgraph S["TRIP Thread — 초기 데이터 구축"]
        direction TB
        C(["관광 장소 수집·정제"])
        V(["필수값 및 중복 검증"])
        DB(["장소 DB 적재"])
        F(["초기 AI 피드 생성"])
        LINK(["실제 장소 연결 및 AI 배지 표시"])
        SUM(["AI 장소 요약 선생성·저장"])
        UP(["공개 후기 기반 요약 갱신 P1"])
    end
    OP --- C & F & SUM & UP
    TOUR --- C
    AI --- F & SUM & UP
    C -. "«include»" .-> V
    C -. "«include»" .-> DB
    F -. "«include»" .-> LINK
    classDef p1 fill:#fff4db,stroke:#c28a2e,stroke-dasharray:5 3
    class UP p1
```

초기 데이터 구축 담당자는 운영 작업의 수행 주체이며 서비스 ADMIN 권한과 동일한 의미가 아니다.

## 8. 공통 제약

- 가입 이메일 인증 요청 시 서버가 이메일 중복을 선검사한 뒤 6자리 코드(유효시간 5분·재발송 쿨타임 60초)를 발송하며, 비밀번호는 최소 8자 이상, 이메일·닉네임은 영구 유일(탈퇴 후 재가입·닉네임 재사용 불가)을 유지한다. 비회원은 인증 관련 기능과 공지 조회만 허용한다.
- 회원 탈퇴는 현재 비밀번호 재입력 본인 확인을 거치며 모든 여행방 자동 이탈, 작성 게시물 논리 삭제, Refresh Token 무효화를 수반한다. 채팅 메시지와 공유 장소 참조는 보존한다. 프로필 사진은 `jpg/jpeg/png/webp` 5MB 이하이며 삭제 시 기본 이미지(`NULL`)로 복귀한다.
- 게시물 작성은 이미지 1~5장, 각 이미지에 장소 필수 연결(`공통 장소` / `사진별 장소` 방식 중 선택)이며 단건 상세 조회(P0)를 제공한다. 본문만 수정 가능하다. AI 생성 피드는 AI 생성 안내 표시 외 좋아요·공유·상세 등 나머지 기능을 일반 피드와 동일하게 제공한다.
- **여행 코스(P1)** · 활성 멤버가 한 여행방의 전체 또는 일부 DAY를 골라 장소만 제외하고 첨부한다. 게시 후 원본 일정 변경과 독립적으로 유지한다. 회원은 홈의 **코스 보기**로 상세에 진입해 지도 없이 DAY별 목록을 보고 장소 상세로 이동한다. 채팅에는 사진에 연결된 장소만 공유한다.
- 장소 탐색은 4개 카테고리(`전체`, `관광지`, `카페`, `음식점`)와 검색을 지원하며, 장소 상세는 DB에 선생성된 AI 요약을 표시한다(요약 부재 시에도 기본 정보 유지). 외부 진입 장소 담기 시 참여 여행방이 0개이면 새 여행방 생성으로 이동하고 기등록 방 선택 시 안내 후 차단한다. 개인 저장 장소 목록에는 여행방 일정 등록 상태 배지를 표시하지 않는다.
- 여행방 생성 시 초대는 선택적이다. 보낸 초대 상태 조회는 P0이며 `거절됨` 항목에 `다시 초대` 버튼을 제공한다. 방 내부에서 장소를 추가하거나 공유할 때 대상 방은 현재 방으로 고정한다.
- 모든 방 관리 기능은 해당 방의 참여 멤버에게 허용되며 관리자도 미참여 방에는 접근 불가하다. 신규·재입장 멤버 모두 새 수락 시점 이전 메시지는 조회 불가하지만 과거 공유 장소는 모아보기(최근 공유순)에서 조회 가능하다. 읽음 처리는 채팅방 진입 시 최신 메시지로 갱신한다.
- 게시물 삭제 뒤에도 공유 메시지·장소 ID를 보존한다. 일정에서 제거해도 공유 내역은 유지한다.
- 일정 변경과 여행 기간 변경 모두 단일 버전 낙관적 락(불일치 시 HTTP 409)으로 검사하고 성공 시 버전을 증가시킨다. P1 실시간 갱신 및 일괄 이동 원자성은 내부 처리 요구사항이다.
- AI 일정 생성은 등록 장소만 사용하고 읽기 전용 Tool 호출과 결과 검증을 수행한다. 장소가 없으면 실제 LLM 호출 없이 안내한다. 생성 결과 화면과 저장 일정 상세 화면 모두에서 추가 요청(최대 500자) 재생성을 지원하며, 빈 DAY는 읽기 전용 안내를 표시한다. 저장은 방별 최대 3개(제목 최대 100자, 읽기 전용)이며 4번째 저장 차단 시 기존 안 삭제 확인 안내 후 방금 만든 `DRAFT`를 재저장할 수 있도록 유지한다. 저장된 두 일정 비교 화면은 P1이다. 적용 시 확인 후 원자적으로 교체하며 누락 장소는 후보지로 유지하고 초과 DAY도 후보지로 이동한다.

