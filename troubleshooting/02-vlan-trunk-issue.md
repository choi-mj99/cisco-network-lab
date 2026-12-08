# 트러블슈팅 02. VLAN 간 통신 장애 및 Core Switch VLAN 설정 누락

## 개요

| 구분 | 내용 |
|---|---|
| 장비 | Cisco Catalyst 2960 Core Switch / Access Switch |
| 네트워크 구성 | Core Switch - 부서별 Access Switch |
| 대상 VLAN | VLAN 10(HR), VLAN 20(Sales), VLAN 30(Development) |
| 연결 방식 | Access Switch와 Core Switch 간 Trunk 연결 |
| 라우팅 방식 | Router-on-a-Stick |

## 1. 문제 상황 (Problem)

부서별 VLAN을 구성한 후 통신을 확인하는 과정에서 동일 VLAN 내 PC 간 통신은 가능했지만, 서로 다른 VLAN 간 통신 및 각 VLAN의 게이트웨이 통신이 정상적으로 이루어지지 않는 문제가 발생했다.

이에 따라 PC의 IP 및 게이트웨이 설정과 스위치의 VLAN 및 Trunk 구성을 순서대로 점검했다.

## 2. 원인 분석 (Investigation)

장애 범위를 확인하기 위해 다음 항목을 점검했다.

1. PC의 IP 주소, 서브넷 마스크 및 기본 게이트웨이 설정 확인
2. `show vlan brief` 명령어로 Core Switch의 VLAN 생성 여부 확인
3. `show interfaces trunk` 명령어로 Core Switch와 Access Switch 간 Trunk 동작 상태 확인
4. 동일 VLAN 내 통신과 서로 다른 VLAN 간 통신 결과 비교

점검 결과, Core Switch에 부서별 VLAN이 생성되어 있지 않은 것을 확인했다.

## 3. 원인 (Cause)

Core Switch에 VLAN 10, VLAN 20, VLAN 30이 생성되지 않아 부서별 VLAN 트래픽을 처리하는 데 문제가 발생했다.

Access Switch의 VLAN 및 Trunk 설정만으로는 전체 스위치 구간에서 VLAN 구성이 일관되게 동작하지 않으므로, 중앙 스위치에도 필요한 VLAN을 생성해야 했다.

## 4. 조치 내용 (Solution)

Core Switch에서 누락된 부서별 VLAN을 생성했다.

```cisco
configure terminal

vlan 10
 name HR

vlan 20
 name SALES

vlan 30
 name DEVELOPMENT

end
```

VLAN 생성 후 다음 명령어를 이용해 VLAN 등록 상태와 Trunk 연결 상태를 다시 확인했다.

```cisco
show vlan brief
show interfaces trunk
```

## 5. 결과 검증 (Verification)

VLAN 생성 및 설정 확인 후 다음 항목을 재검증했다.

- 동일 VLAN 내 PC 간 통신 정상 여부
- 각 VLAN에서 기본 게이트웨이까지의 통신 여부
- 서로 다른 VLAN 간 Ping 통신 여부
- Core Switch와 Access Switch 간 Trunk 연결 상태

재검증 결과, VLAN 게이트웨이 및 다른 VLAN 간 Ping 통신이 정상적으로 이루어지는 것을 확인했다.

## 6. 증빙 자료 (Evidence)

아래 이미지는 프로젝트의 네트워크 구성 및 설정 조치 후 통신이 정상 동작하는지 확인한 자료다. 장애 발생 당시의 화면은 별도로 보관하지 않았으므로, 아래 자료는 조치 전 장애 상태가 아닌 구성 및 조치 후 검증 자료로 사용한다.

### 전체 네트워크 구성

![네트워크 토폴로지](../images/topology.png)

### 조치 후 통신 확인

![Ping 통신 검증](../images/ping-success.png)

## 7. 트러블슈팅을 통해 확인한 점 (Lessons Learned)

- VLAN은 Access Switch뿐 아니라 해당 VLAN 트래픽을 전달·처리하는 스위치 구간에도 일관되게 구성되어야 한다.
- Trunk 포트는 여러 VLAN의 트래픽을 전달하므로 연결 양쪽의 Trunk 상태와 VLAN 구성을 함께 확인해야 한다.
- 통신 장애 발생 시 PC의 IP 및 게이트웨이 설정, VLAN 등록 상태, Trunk 연결 상태를 단계적으로 점검하면 장애 범위를 좁힐 수 있다.
- 설정 변경 후에는 동일 VLAN 및 서로 다른 VLAN 간 Ping 테스트로 통신 여부를 검증해야 한다.

---

**관련 설정 파일**
- [`configs/02-core-switch-config.md`](../configs/02-core-switch-config.md)
- [`configs/03-hr-switch-config.md`](../configs/03-hr-switch-config.md)
- [`configs/04-sales-switch-config.md`](../configs/04-sales-switch-config.md)
- [`configs/05-dev-switch-config.md`](../configs/05-dev-switch-config.md)
