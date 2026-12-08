# 트러블슈팅 01. DHCP DNS 서버 정보 갱신 오류

## 개요

| 구분 | 내용 |
|---|---|
| 장비 | Cisco 2911 라우터 / Packet Tracer PC |
| 대상 네트워크 | HR VLAN 10 (`192.168.10.0/24`) |
| DHCP Pool | `HR` |
| 내부 DNS 서버 | `192.168.90.10` |
| 내부 도메인 | `company.local` |

## 1. 문제 상황 (Problem)

PC에서 DHCP 정보를 갱신했지만 DNS 서버 주소가 내부 DNS 서버(`192.168.90.10`)가 아닌 기존 외부 DNS 주소(`8.8.8.8`)로 유지되는 문제가 발생했다.

이로 인해 클라이언트가 사내 네트워크에 구성된 내부 DNS 서비스를 정상적으로 이용할 수 있도록 DHCP 설정을 확인할 필요가 있었다.

## 2. 원인 분석 (Investigation)

라우터에 설정된 DHCP Pool을 확인하여 클라이언트에 배포되는 DNS 서버 주소를 점검했다.

다음 명령어를 사용해 DHCP 설정과 IP 할당 정보를 확인할 수 있다.

```cisco
show running-config
show ip dhcp pool
show ip dhcp binding
```

각 DHCP Pool의 `dns-server` 옵션이 사내 Server VLAN에 구성된 내부 DNS 서버 주소를 가리키는지 확인했다.

## 3. 원인 (Cause)

DHCP를 통해 클라이언트에 전달되는 DNS 서버 주소가 프로젝트에서 사용하도록 구성한 내부 DNS 서버 주소와 일치하지 않았다.

이에 따라 DHCP Pool에서 배포하는 DNS 서버 주소를 내부 DNS 서버인 `192.168.90.10`으로 설정하도록 수정했다.

## 4. 조치 내용 (Solution)

HR VLAN의 DHCP Pool에서 DNS 서버 옵션을 다음과 같이 설정했다.

```cisco
ip dhcp pool HR
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.90.10
 domain-name company.local
```

설정 변경 후 클라이언트의 DHCP 정보를 갱신하여 변경된 네트워크 설정을 다시 할당받도록 했다.

Sales 및 Development VLAN의 DHCP Pool에도 동일한 내부 DNS 서버 주소가 설정되어 있는지 확인했다.

## 5. 결과 검증 (Verification)

DHCP 정보 갱신 후 클라이언트에 다음과 같은 네트워크 정보가 할당되는 것을 확인했다.

| 항목 | 할당 결과 |
|---|---|
| IPv4 주소 | `192.168.10.101` |
| 서브넷 마스크 | `255.255.255.0` |
| 기본 게이트웨이 | `192.168.10.1` |
| DNS 서버 | `192.168.90.10` |

이후 프로젝트에 구성한 내부 DNS 및 HTTP 서비스를 이용해 다음 항목을 확인했다.

- DHCP: 클라이언트 IP 주소와 내부 DNS 서버 주소가 정상적으로 할당되는지 확인
- DNS: 내부 도메인 이름이 내부 DNS 서버를 통해 해석되는지 확인
- HTTP: 프로젝트 내부 도메인을 이용해 사내 웹페이지에 접속되는지 확인

## 6. 증빙 자료 (Evidence)

아래 이미지는 설정 변경 이후 정상 동작을 확인한 검증 자료다. 최초 장애 발생 당시의 화면은 별도로 보관하지 않았으므로, 아래 이미지를 장애 발생 전 상태의 증빙으로 간주하지 않는다.

### DHCP IP 및 DNS 서버 할당 확인

![DHCP 할당 결과](../images/dhcp-success.png)

### 내부 DNS 도메인 해석 확인

![DNS 도메인 해석 결과](../images/dns-success.png)

### 내부 HTTP 웹서버 접속 확인

![HTTP 웹서버 접속 결과](../images/http-success.png)

## 7. 트러블슈팅을 통해 확인한 점 (Lessons Learned)

- DHCP는 IP 주소뿐 아니라 DNS 서버 주소 등 클라이언트의 네트워크 설정을 함께 배포한다.
- 각 DHCP Pool의 DNS 서버 옵션은 해당 네트워크에서 사용하려는 DNS 서버 주소와 일치해야 한다.
- DHCP 설정을 변경한 경우 클라이언트가 새 설정을 받도록 DHCP 정보를 갱신해야 한다.
- DHCP 할당 정보 확인 후 DNS 이름 해석과 HTTP 서비스 접속까지 순서대로 검증해야 한다.

---

**관련 설정 파일:** [`configs/01-router-config.md`](../configs/01-router-config.md)
