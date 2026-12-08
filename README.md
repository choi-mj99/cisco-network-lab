# 300인 규모 기업 네트워크 설계 및 구축

Cisco Packet Tracer를 활용하여 약 300명 규모의 기업 환경을 가정한 네트워크를 설계하고 주요 네트워크 서비스를 구성한 프로젝트입니다.

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-blue)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.x-orange)
![Project](https://img.shields.io/badge/Project-Enterprise%20Network-success)

## 1. 프로젝트 개요

부서별 네트워크를 VLAN으로 분리하고, DHCP·DNS·HTTP 서비스를 구성하여 사내 네트워크 환경을 구현했습니다.

또한 Router-on-a-Stick 방식으로 서로 다른 VLAN 간 통신을 구성하고, Ping 및 서비스 접속 테스트를 통해 네트워크 연결 상태를 확인했습니다.

## 2. 네트워크 구성도

아래 구성도는 프로젝트의 전체 네트워크 토폴로지를 나타냅니다.

![기업 네트워크 토폴로지](images/topology.png)

## 3. 네트워크 아키텍처

| 부서 | VLAN | 네트워크 | 기본 게이트웨이 |
|---|---:|---|---|
| 인사(HR) | 10 | `192.168.10.0/24` | `192.168.10.1` |
| 영업(Sales) | 20 | `192.168.20.0/24` | `192.168.20.1` |
| 개발(Development) | 30 | `192.168.30.0/24` | `192.168.30.1` |
| 서버(Server) | 90 | `192.168.90.0/24` | `192.168.90.1` |

## 4. 주요 구현 기술

- **VLAN Segmentation:** 부서별 네트워크 논리적 분리
- **802.1Q Trunk:** 스위치 간 VLAN 트래픽 전달
- **Router-on-a-Stick:** 라우터 서브인터페이스를 이용한 Inter-VLAN Routing
- **DHCP:** 부서별 IP 주소 자동 할당 및 DNS 서버 정보 배포
- **DNS:** 내부 DNS 서버 및 A Record 구성
- **HTTP:** 사내 인트라넷 웹서버 구성

## 5. 구현 및 검증 결과

프로젝트에서 구성한 주요 기능과 검증 항목입니다.

| 검증 항목 | 확인 내용 |
|---|---|
| DHCP | 클라이언트 IP 주소 및 DNS 서버 주소 자동 할당 |
| DNS | 내부 도메인 이름 해석 |
| HTTP | 내부 웹서버 접속 |
| Inter-VLAN Routing | 서로 다른 VLAN 간 Ping 통신 |

### DHCP 자동 할당

![DHCP 할당 결과](images/dhcp-success.png)

### 내부 DNS 도메인 해석

![DNS 도메인 해석 결과](images/dns-success.png)

### HTTP 웹서버 접속

![HTTP 웹서버 접속 결과](images/http-success.png)

### Inter-VLAN 통신

![Inter-VLAN Ping 검증](images/ping-success.png)

## 6. 트러블슈팅

프로젝트 구성 및 검증 과정에서 확인한 문제와 조치 내용을 별도 문서로 정리했습니다.

| 문서 | 주제 |
|---|---|
| [01. DHCP DNS 정보 갱신 오류](troubleshooting/01-dhcp-dns-issue.md) | DHCP Pool의 DNS 서버 정보 확인 및 수정 |
| [02. VLAN 및 Trunk 구성 점검](troubleshooting/02-vlan-trunk-issue.md) | Core Switch의 VLAN 구성 누락 확인 및 통신 재검증 |
| [03. Inter-VLAN Routing 검증](troubleshooting/03-inter-vlan-verification.md) | VLAN 10과 VLAN 30 간 Ping 통신 확인 |

## 7. 설정 파일

장비별 주요 설정 내용은 아래 문서에서 확인할 수 있습니다.

| 파일 | 설명 |
|---|---|
| [01-router-config.md](configs/01-router-config.md) | 라우터 및 DHCP, Router-on-a-Stick 설정 |
| [02-core-switch-config.md](configs/02-core-switch-config.md) | Core Switch VLAN 및 Trunk 설정 |
| [03-hr-switch-config.md](configs/03-hr-switch-config.md) | HR Access Switch 설정 |
| [04-sales-switch-config.md](configs/04-sales-switch-config.md) | Sales Access Switch 설정 |
| [05-dev-switch-config.md](configs/05-dev-switch-config.md) | Development Access Switch 설정 |

## 8. 개발 환경

- Cisco Packet Tracer
- Cisco IOS
- Cisco 2911 Router
- Cisco Catalyst 2960 Switch

## 9. 프로젝트를 통해 학습한 내용

- VLAN을 활용한 부서별 네트워크 분리 및 스위치 구성
- 802.1Q Trunk와 Router-on-a-Stick을 이용한 VLAN 간 라우팅
- DHCP를 통한 IP 및 DNS 서버 정보 자동 배포
- 내부 DNS와 HTTP 서비스 구성 및 동작 확인
- Ping 테스트와 장비 설정 확인을 통한 네트워크 연결 상태 검증

## 10. 향후 개선 계획

- Standard 및 Extended ACL을 활용한 부서 간 접근 제어
- OSPF 동적 라우팅 구성
- NAT 구성
- 네트워크 장비 및 회선 이중화 구성

---

**참고:** 현재 저장소에 포함된 `packet-tracer/enterprise-network-lab.pkt` 파일은 정상적인 Packet Tracer 프로젝트 파일인지 확인이 필요합니다. 실행 가능한 원본 파일을 재저장한 뒤 교체할 예정입니다.
