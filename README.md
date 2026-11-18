# IaaS 기반 WEB/DB 3-Tier 구축

> 퍼블릭 클라우드 IaaS 위에 **Reverse Proxy · Private CA · 다중 접근제어**를 직접 구성한 3-Tier 웹 서비스 구축 프로젝트.
> Managed 서비스(Load Balancer, RDS)를 쓰지 않고 모든 소프트웨어를 VM OS에 직접 설치해, 각 계층이 맡는 역할을 밑바닥부터 이해하는 데 집중했습니다.

---

## 한눈에 보기

| 항목 | 내용 |
|---|---|
| 기간 | 2026.10 |
| 역할 | 네트워크·VM 구성부터 VM 내부 구축, 검증까지 **단독 수행** |
| 환경 | NHN Cloud · VPC · Public Subnet · Ubuntu 22.04 |
| 핵심 스택 | HAProxy (TLS Termination) · Node.js · MariaDB · OpenSSL Private CA · iptables · systemd |
| 제약 조건 | Docker · Managed LB/RDS **미사용** — 전부 VM에 직접 설치 |

### 핵심 결과
- 도메인 기반 **HTTPS 접속부터 DB 저장까지 End-to-End** 구현·검증
- 외부 노출 지점을 **HAProxy의 HTTPS 443 하나**로 한정
- WEB·DB는 공인 IP 없이 **사설 IP로만 통신**
- **Security Group(클라우드) + iptables(OS)** 이중 접근제어
- **재부팅 후 서비스·방화벽 정책 자동 복구** 확인

---

## 아키텍처

```mermaid
flowchart LR
    Client["Client Browser<br/>(hosts · Trust Store)"]
    HA["HAProxy VM<br/>:443 TLS Termination<br/>Private CA 인증서"]
    WEB["WEB VM<br/>:8080 Node.js App<br/>systemd · 전용 계정"]
    DB[("DB VM<br/>:3306 MariaDB")]

    Client -->|HTTPS 443| HA
    HA -->|HTTP 8080| WEB
    WEB -->|TCP 3306| DB
```

- **외부 진입점**: HAProxy 한 곳(HTTPS 443)으로 한정
- **내부 통신**: WEB·DB는 공인 IP 없이 VPC 내부 사설 IP로만 통신
- **접근 제어**: VM마다 Security Group과 iptables로 허용 출발지를 한정

---

## 보안 설계 — Defense in Depth

| 계층 | 적용 내용 |
|---|---|
| **Reverse Proxy** | 외부 진입점을 HAProxy 1개로 단일화. WEB은 HAProxy의 8080만 수신, Backend Health Check로 비정상 서버 제외 |
| **TLS · Private CA** | OpenSSL로 Root CA 구성 → 서버 인증서를 SAN 포함 발급. HAProxy에서 TLS Termination, **개인키는 VM 외부로 미반출** |
| **접근 제어** | 공인 IP 미할당으로 인터넷 → WEB·DB 직접 인바운드 차단. Security Group(클라우드) + iptables(OS) **이중 적용**. DB 계정은 출발지(WEB)와 권한을 한정 |

**인바운드 허용 정책** (Security Group · iptables 동일 기준)

| VM | 서비스 | 관리(SSH) | 그 외 |
|---|---|---|---|
| HAProxy | 443 ← Any | 22 ← 관리 PC | DROP |
| WEB | 8080 ← HAProxy | 22 ← HAProxy | DROP |
| DB | 3306 ← WEB | 22 ← HAProxy | DROP |

---

## 트러블슈팅

### 1. Silent Failure — 화면은 정상, 데이터는 다른 저장소에

- **증상**: 브라우저에서 항목 추가·조회는 정상인데, DB에는 데이터가 없음. 오류 메시지도 없음.
- **진단**: DB 계층을 직접 조회해 저장 여부 확인 → `ss`로 8080 리슨 프로세스가 systemd가 아닌 **수동 실행 프로세스**임을 발견 → 해당 프로세스의 환경변수에 `MYSQL_HOST`가 없음을 확인.
- **원인**: 앱은 `MYSQL_HOST`가 없으면 **SQLite로 대체 저장**. systemd Unit 미등록으로 DB 접속 정보가 앱에 전달되지 않았음.
- **조치**: systemd Unit 작성(전용 계정 · EnvironmentFile · `Restart=on-failure`) → DB 연결 확인 후 인증 정보 정합화 → 브라우저 입력과 DB 조회에서 동일 레코드 확인.
- **배운 점**: 화면이 정상이어도 데이터 경로가 맞다는 보장은 없다. **검증 항목에 DB 계층 직접 조회를 포함**해 UI와 저장소를 분리해 확인하도록 했다.

### 2. 재구축 후 Private IP 변경 대응

- **증상**: VM 재구축 후 WEB·DB의 사설 IP가 바뀌어, IP를 적어 둔 설정과 불일치해 구간별 연결 실패.
- **원인**: 사설 IP는 VM이 아니라 NIC에 할당된다. 사전 생성한 NIC를 연결하자 VM이 그 NIC의 IP를 사용.
- **조치**: 통신 정책표를 기준으로 **IP 종속 설정을 전수 목록화**해 갱신 (HAProxy bind·backend, WEB의 EnvironmentFile, DB의 Listen·계정 출발지, Security Group·iptables).
- **배운 점**: IP 하나의 변경이 여러 계층 설정으로 번진다. Security Group 출발지를 IP 대신 **Security Group 참조**로 바꾸면 영향 범위를 줄일 수 있다.

---

## 검증 — 허용·차단 경로 모두 확인

| 경로 | 결과 |
|---|---|
| Client → HAProxy 443 (도메인 HTTPS) | 200 OK · 인증서 경고 없음 ✅ |
| HAProxy → WEB 8080 | 200 OK ✅ |
| WEB → DB 3306 | 접속·조회 성공 ✅ |
| External → 8080 · 3306 | 차단됨 ❌ |
| DB → WEB 8080 / HAProxy → DB 3306 | 차단됨 ❌ |
| VM별 재부팅 | 서비스·iptables 자동 복구 ✅ |

> 허용 경로뿐 아니라 **차단 경로까지 검증**해야 안전성을 확인할 수 있다는 점을 기준으로 잡았습니다.

---

## 배운 점 · 개선 방향

- Docker가 대신하던 **이름 해석 · 실행 관리 · 접근 제어**를 사설 IP · systemd · 방화벽으로 직접 구성하며 각 역할을 이해
- `Timeout` / `Connection Refused`로 막힌 계층을 먼저 가르는 진단 방식 체득
- **개선 방향**: WEB·DB를 Private Subnet에 두고 NAT Gateway로 Outbound만 허용 · hosts 대신 DNS A 레코드로 도메인 관리 · HAProxy Active/Standby 구성

---

## Repository 구성

```
.
├── README.md
├── docs/            # 상세 설계·검증 자료
└── configs/         # 구성 파일 (민감 정보 마스킹)
    ├── haproxy/
    ├── systemd/
    ├── iptables/
    └── openssl/
```

> `configs/`의 설정 파일은 실제 IP·비밀번호 등 민감 정보를 마스킹한 버전입니다.
