# 트러블슈팅 03. Inter-VLAN Routing 통신 검증

## 개요

| 구분 | 내용 |
|---|---|
| 시뮬레이션 도구 | Cisco Packet Tracer |
| 라우터 | Cisco 2911 (`EDGE-RTR-01`) |
| 스위치 | Cisco Catalyst 2960 |
| 라우팅 방식 | Router-on-a-Stick |
| 출발 단말 | HR 부서 PC1 (VLAN 10) |
| 목적지 단말 | Development 부서 PC (VLAN 30) |
| 목적지 IP | `192.168.30.101` |

## 1. 검증 목적 (Objective)

부서별 네트워크를 VLAN 10(HR), VLAN 20(Sales), VLAN 30(Development)으로 분리한 후, 서로 다른 VLAN에 속한 단말 간 통신이 가능한지 확인했다.

이를 위해 Router-on-a-Stick 방식으로 구성한 라우터의 서브인터페이스와 각 VLAN의 기본 게이트웨이를 기반으로 Inter-VLAN Routing 동작을 검증했다.

## 2. 네트워크 구성 (Network Configuration)

라우터 `EDGE-RTR-01`의 `GigabitEthernet0/0` 인터페이스에 VLAN별 서브인터페이스를 구성했다.

```cisco
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0

interface GigabitEthernet0/0.90
 encapsulation dot1Q 90
 ip address 192.168.90.1 255.255.255.0
```

각 VLAN의 기본 게이트웨이는 다음과 같이 구성되어 있다.

| VLAN | 부서 | 네트워크 | 기본 게이트웨이 |
|---|---|---|---|
| 10 | HR | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Sales | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Development | `192.168.30.0/24` | `192.168.30.1` |
| 90 | Server | `192.168.90.0/24` | `192.168.90.1` |

## 3. 검증 방법 (Test Method)

HR 부서 VLAN 10에 연결된 PC1에서 Development 부서 VLAN 30의 단말 IP 주소로 Ping 테스트를 수행했다.

```text
ping 192.168.30.101
```

서로 다른 네트워크 대역 간 통신이므로, 출발 단말에서 기본 게이트웨이를 거쳐 라우터의 Inter-VLAN Routing 기능으로 목적지 VLAN까지 패킷이 전달되는지 확인하는 방식이다.

## 4. 검증 결과 (Verification Result)

Packet Tracer에서 수행한 Ping 결과는 다음과 같다.

| 항목 | 결과 |
|---|---|
| 출발 단말 | HR 부서 PC1 (VLAN 10) |
| 목적지 단말 | Development 부서 PC (VLAN 30) |
| 목적지 IP | `192.168.30.101` |
| 전송 패킷 | 4 |
| 수신 패킷 | 4 |
| 손실 패킷 | 0 |
| 패킷 손실률 | 0% |
| TTL | 127 |

Ping 요청 4회에 대해 모두 응답을 수신했으며, 패킷 손실 없이 서로 다른 VLAN 간 통신이 정상적으로 이루어지는 것을 확인했다.

### Ping 테스트 화면

![VLAN 10에서 VLAN 30으로 Ping 테스트](../images/ping-success.png)

### 전체 네트워크 구성도

![300인 규모 기업 네트워크 토폴로지](../images/topology.png)

## 5. 검증을 통해 확인한 점 (Key Findings)

- VLAN으로 분리된 서로 다른 IP 네트워크 간 통신에는 Layer 3 라우팅이 필요하다.
- Router-on-a-Stick 방식은 하나의 물리 인터페이스에 VLAN별 서브인터페이스를 구성해 Inter-VLAN Routing을 수행한다.
- 서브인터페이스의 802.1Q VLAN 태그와 각 VLAN의 기본 게이트웨이 설정이 올바르게 구성되어야 한다.
- Ping 테스트를 통해 HR VLAN 10에서 Development VLAN 30으로의 통신 성공을 확인했다.

## 6. 참고 및 검증 범위

본 문서는 저장소에 포함된 네트워크 구성도, 라우터 설정 문서 및 Ping 성공 화면을 근거로 작성했다.

현재 저장소의 Ping 화면에는 목적지 `192.168.30.101`에 대한 4회 응답과 0% 손실이 표시되어 있다. 출발 단말의 IP 주소는 해당 화면에 표시되지 않으므로, 출발 단말의 실제 IP 주소는 별도로 기재하지 않았다.

---

**관련 설정 파일**
- [`configs/01-router-config.md`](../configs/01-router-config.md)
- [`configs/02-core-switch-config.md`](../configs/02-core-switch-config.md)
- [`configs/03-hr-switch-config.md`](../configs/03-hr-switch-config.md)
- [`configs/04-sales-switch-config.md`](../configs/04-sales-switch-config.md)
- [`configs/05-dev-switch-config.md`](../configs/05-dev-switch-config.md)
