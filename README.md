# Iceapple Place – 키오스크 공간 예약 서비스 (place-service)

> 학과 키오스크에서 회의실 등 공간을 시간 단위로 예약하고, 관리자가 공간과 예약을 관리하는 Spring Boot 백엔드

**Iceapple 학과 키오스크** 프로젝트를 구성하는 서비스 중 하나입니다. 학생은 키오스크에서 학번, 전화번호, 비밀번호로 로그인 없이 예약하고, 같은 정보로 자기 예약을 조회·취소합니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2025-04-01 ~ 2025-12-10 |

<br>

## 주요 기능

- **공간 조회**: 공간 목록, 날짜별 시간대 예약 현황(시간당 예약 수)
- **예약**: 학번·전화번호·비밀번호로 예약 생성, 여러 시간대를 한 번에 예약
- **내 예약 조회·취소**: 학번과 비밀번호로 본인 예약 확인 후 취소
- **예약 비밀번호 암호화**: BCrypt로 해시해서 저장하고, 조회할 때 해시를 비교
- **관리자 공간 관리**: 공간(회의실) 등록, 조회, 삭제
- **관리자 예약 관리**: 전체 예약 조회, 등록, 수정, 삭제

<br>

## 기술 스택

| 구분 | 기술 |
|---|---|
| Language / Framework | Java 21, Spring Boot 3.5 (Web, JDBC, Security) |
| DB | PostgreSQL, JdbcTemplate |
| Security | Spring Security, BCryptPasswordEncoder |
| CI/CD | GitHub Actions (dev 브랜치 push → bootJar 빌드 → SSH 배포) |
| Build | Gradle, Lombok |

<br>

## 구조

```
iceapple.placeservice
├── config       # SecurityConfig, CorsConfig, PlaceConfig(Repository 구현체 선택)
├── web          # PlaceController, ReservationController
│                # AdminPlaceController, AdminReservationController
├── service      # PlaceService, ReservationService
├── repository   # PlaceRepository, ReservationRepository + jdbc 구현체
├── entity       # Place, Reservation
├── dto          # request / response (record)
└── util         # TimeCount
```

- 사용자용과 관리자용(`/admin`) 컨트롤러를 분리했습니다.
- Repository는 인터페이스로 두고 JDBC 구현체와 Mock 구현체를 설정으로 바꿔 끼울 수 있게 했습니다.
- 공간 ID는 `p_` 접두어 문자열을 씁니다.

<br>

## API

| Method | Path | 설명 |
|---|---|---|
| GET | `/places` | 공간 목록 |
| GET | `/places/{place_id}` | 공간 상세 + 시간대별 예약 현황 |
| POST | `/reservations` | 예약 생성 |
| POST | `/reservations/reservation-info` | 학번·비밀번호로 내 예약 조회 |
| DELETE | `/reservations` | 예약 취소 |
| GET / POST | `/admin/places` | 공간 목록 / 등록 |
| DELETE | `/admin/places/{place_id}` | 공간 삭제 |
| GET / POST | `/admin/reservations` | 예약 목록 / 등록 |
| PATCH / DELETE | `/admin/reservations/{reservation_id}` | 예약 수정 / 삭제 |

JSON 필드는 snake_case를 씁니다.

<br>

## DB

```sql
place (
  id, name, description          -- id: p_xxx
)

reservation (
  id, student_number, phone_number,
  password,                      -- BCrypt hash
  place_id,                      -- → place.id
  date,
  times,                         -- 예약한 시간대 배열
  res_count
)

time_count (
  time, count                    -- 공간·날짜별 시간대 예약 수
)
```

<br>

## 실행 및 배포

```bash
./gradlew clean bootJar
java -jar build/libs/*.jar
```

`dev` 브랜치에 push하면 GitHub Actions가 JDK 21로 빌드하고, JAR을 아티팩트로 올린 뒤 SSH로 서버에 배포합니다. 서버 접속 정보와 DB 정보는 GitHub Secrets와 서버 환경 변수로 관리합니다.
