# 🔐 IaaS 기반 WEB/DB 3-Tier 구축

> 퍼블릭 클라우드 IaaS 위에 **Reverse Proxy · Private CA · 다중 접근제어**로 3-Tier 웹 서비스를 직접 구축.
> Managed 서비스(LB·RDS)와 Docker 없이 모든 소프트웨어를 VM에 직접 설치해, 각 계층의 역할을 밑바닥부터 구현·검증했습니다.

![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-TLS_Termination-106DA9)
![Node.js](https://img.shields.io/badge/Node.js-App-339933?logo=nodedotjs&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-DB-003545?logo=mariadb&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-Private_CA-721412?logo=openssl&logoColor=white)

---

## 📋 개요

| | |
|---|---|
| **기간** | 2026.10 |
| **역할** | 네트워크·VM 구성부터 VM 내부 구축·검증까지 **단독 수행** |
| **환경** | NHN Cloud · VPC · Public Subnet · Ubuntu 22.04 |
| **스택** | HAProxy · Node.js · MariaDB · OpenSSL Private CA · iptables · systemd |
| **제약** | **Docker·Managed(LB/RDS) 미사용** — 전부 VM OS에 직접 설치 |

## 🗺️ 아키텍처

![논리 구성도](architecture.png)

- 외부 진입점을 **HAProxy의 HTTPS 443 하나**로 한정
- WEB·DB는 공인 IP 없이 **VPC 내부 사설 IP로만 통신**
- VM마다 **Security Group(Cloud) + iptables(OS)** 이중 접근제어

## 🧭 설계 & 보안

**① Reverse Proxy — 외부 노출 지점 단일화**

WEB을 직접 노출하는 대신 HAProxy를 별도 VM으로 분리해 외부 진입점을 하나로 한정. WEB은 HAProxy의 HTTP 8080만 수신하고, Backend Health Check로 비정상 서버를 제외한다.

**② TLS · Private CA — 도메인 신뢰와 TLS Termination**

OpenSSL Private Root CA로 서버 인증서를 SAN 포함 발급하고, Client Trust Store에는 Root CA 인증서만 배포. HAProxy에서 TLS Termination하며 **Private Key는 VM 외부로 반출하지 않는다.**

**③ Defense in Depth — 계층별 접근제어**

공인 IP 미할당으로 인터넷 → WEB·DB 직접 인바운드를 차단하고, 그 위에 Security Group·iptables를 이중 적용. DB 계정은 출발지(WEB)와 권한을 한정한다.

**인바운드 허용 정책** (Security Group · iptables 동일 기준)

| VM | 서비스 | 관리(SSH) | 그 외 |
|---|---|---|---|
| HAProxy | 443 ← Any | 22 ← 관리 PC | DROP |
| WEB | 8080 ← HAProxy | 22 ← HAProxy | DROP |
| DB | 3306 ← WEB | 22 ← HAProxy | DROP |

## ✅ 검증

허용 경로뿐 아니라 **차단 경로까지 테스트**해 접근제어가 의도대로 동작함을 확인했다.

| 경로 | 기대 | 결과 |
|---|---|---|
| Client → HAProxy 443 (도메인 HTTPS) | 허용 | 200 OK · 인증서 경고 없음 ✅ |
| WEB → DB 3306 (appuser) | 허용 | 접속·조회 성공 ✅ |
| External → 8080 · 3306 | 차단 | 접근 불가 ✅ |
| DB → WEB 8080 / HAProxy → DB 3306 | 차단 | timeout ✅ |
| VM 재부팅 | 자동 복구 | 서비스·iptables 복원 ✅ |

## 🧩 트러블슈팅

> **진단 원칙** — `Timeout`(중간 구간에서 Drop → 네트워크/방화벽)과 `Connection Refused`(도착 후 거부 → 서비스 Listen)를 먼저 구분해 막힌 계층을 좁힌다.

<details>
<summary><b>① Silent Failure — 화면은 정상인데 데이터가 없다</b></summary>

- **증상** — 브라우저에서 항목 추가·조회는 정상인데 DB에는 데이터가 없음. 오류 메시지도 없음.
- **진단** — DB 계층을 직접 조회해 저장 여부 확인 → 8080 리슨 프로세스가 systemd가 아닌 **수동 실행 프로세스**임을 발견 → 해당 프로세스 환경변수에 `MYSQL_HOST`가 없음을 확인.

```bash
sudo mariadb -e "SELECT * FROM webapp.todo_items;"          # 저장 여부 직접 확인
sudo ss -tlnp | grep ':8080'                                # 리슨 프로세스 확인
sudo cat /proc/<PID>/environ | tr '\0' '\n' | grep MYSQL_HOST # 앱이 받은 DB 접속 정보
```

- **원인** — 앱은 `MYSQL_HOST`가 없으면 SQLite로 대체 저장. systemd Unit 미등록으로 DB 접속 정보가 앱에 전달되지 않았다.
- **조치** — systemd Unit 작성(전용 계정 · `EnvironmentFile` · `Restart=on-failure`) → MariaDB 연결·인증 정합화 → 브라우저 입력과 DB 조회에서 동일 레코드 확인.
- **교훈** — 화면이 정상이어도 데이터 경로가 맞다는 보장은 없다. 검증 항목에 **DB 계층 직접 조회**를 넣어 UI와 저장소를 분리해 확인하도록 했다.

</details>

<details>
<summary><b>② 재구축 후 Private IP 변경으로 구간 연결 실패</b></summary>

- **증상** — VM 재구축 후 WEB·DB의 사설 IP가 바뀌어, IP를 적어 둔 설정과 불일치해 구간별 연결 실패.
- **원인** — 사설 IP는 VM이 아니라 **NIC에 할당**된다. 사전 생성한 NIC를 연결하자 VM이 그 NIC의 IP를 사용.
- **조치** — 통신 정책표를 기준으로 IP 종속 설정을 전수 갱신 (HAProxy `bind`·backend, WEB의 `EnvironmentFile`, DB의 Listen·계정 Source, Security Group, iptables).
- **교훈** — IP 하나의 변경이 여러 계층 설정으로 번진다. Security Group Source를 IP 대신 **Security Group 참조**로 바꾸면 영향 범위를 줄일 수 있다.

</details>

## 💡 배운 점 & 개선 방향

**배운 점**
- Docker가 대신하던 이름 해석·실행 관리·접근제어를 Private IP·systemd·방화벽으로 직접 구성하며 각 역할을 이해
- UI가 정상이어도 데이터 경로는 별도로 검증해야 한다 (트러블슈팅 ①)

**개선 방향**
- WEB·DB를 Private Subnet에 두고 NAT Gateway로 Outbound만 허용
- hosts 대신 DNS A 레코드로 도메인 관리
- Security Group Source를 IP 대신 SG 참조로 전환, Root CA Private Key 분리 보관

## 📂 Repository 구성

```
.
├── README.md
├── architecture.png     # 논리 구성도
└── configs/             # 구성 파일 (민감 정보 마스킹)
    ├── haproxy/
    ├── systemd/
    ├── iptables/
    └── openssl/
```
