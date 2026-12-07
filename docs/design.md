# 쇼핑몰 주문 웹 서비스 아키텍처 설계 초안 (Kubernetes 적용)

- 리전: AWS 서울 `ap-northeast-2`
- 목적: 사용자 1명 규모의 최소 Kubernetes 구성에서 동시 사용자 약 1,000명을 고려한 관리형 Kubernetes 고가용성 구성으로 단계적 확장
- 문서 성격: 초기 설계 초안. 실제 용량은 피크 RPS, 주문/조회 비율, 응답시간 목표, 데이터 크기 및 부하 테스트 결과로 보정한다.

## 설계 전제와 범위

1. "사용자 1명"과 "사용자 1,000명"은 동시 접속 규모를 뜻한다. 사용자 수만으로 Pod 수, 노드 타입, RDS 크기를 확정하지 않는다.
2. 웹/API 애플리케이션은 컨테이너 이미지로 패키징하고 Kubernetes Deployment로 배포한다. 설정은 ConfigMap, 비밀정보는 Secrets(운영에서는 AWS Secrets Manager 연동 권장)로 관리한다.
3. 주문 데이터베이스는 Kubernetes 클러스터 외부의 Amazon RDS로 둔다. DB를 일반 애플리케이션 Pod로 배포하지 않아 노드 교체/스케일링과 데이터 수명을 분리한다.
4. 1,000명 단계는 Amazon EKS 관리형 컨트롤 플레인과 두 AZ의 워커 노드를 사용한다. ALB는 AWS Load Balancer Controller가 Kubernetes Ingress를 감지해 프로비저닝하는 구조를 가정한다.
5. RDS Multi-AZ 대기 DB는 장애 조치용이다. 애플리케이션 읽기/쓰기 요청은 주 DB 엔드포인트로 보내며 대기 DB로 읽기 요청을 보내지 않는다.
6. 다이어그램은 논리 배치도다. 실제 CIDR, 노드/Pod 수, 인스턴스 타입, 스토리지, 백업 보존 기간 및 비용은 배포 전 확정한다.

---

## 1. 사용자 1명 단계 — 단일 노드 Kubernetes 최소 구성

### 1) 병목과 장애 범위(단일 장애점)

- 단일 EC2에서 경량 Kubernetes 배포판인 **K3s**를 단일 노드로 실행한다. 컨트롤 플레인과 워크로드가 같은 노드에 있으므로 EC2 또는 노드 장애 시 모든 Pod가 중단된다.
- 노드 한 대의 CPU/메모리/디스크/네트워크를 모든 Pod가 공유한다. 웹/API Pod가 자원을 과다 사용하면 클러스터 구성 요소와 다른 Pod에도 영향을 준다.
- 단일 노드이므로 Pod 재시작은 복구할 수 있어도 노드/AZ 장애를 흡수할 다른 노드가 없다. Pod replica를 2개로 늘려도 같은 노드의 장애 범위는 줄어들지 않는다.
- 단일 AZ RDS를 사용하면 DB 인스턴스/AZ 장애가 주문 기능 전체를 중단시킬 수 있다. DB 연결 수와 디스크 I/O도 주요 병목이다.
- 단일 퍼블릭 진입점/노드에 의존하면 해당 인스턴스의 네트워크 또는 주소 변경이 접속 장애로 이어질 수 있다.

### 2) 바꿀 AWS 구성

- 서울 리전의 단일 VPC, 단일 AZ(ap-northeast-2a)를 사용한다.
- 퍼블릭 서브넷의 EC2 1대에 K3s를 설치하고 단일 노드 Kubernetes 클러스터로 운영한다. 컨트롤 플레인과 워커 역할을 한 노드가 겸한다.
- 웹/API는 컨테이너 이미지 기반 Deployment로 배포하고 초기 replica는 1개로 둔다. Service(ClusterIP)로 Pod에 접근하며, 외부 진입은 간단한 Ingress Controller(예: Traefik)와 노드의 공개 진입점을 사용한다.
- 주문 DB는 EC2/Kubernetes 외부의 프라이빗 서브넷에 단일 AZ Amazon RDS로 분리한다. RDS 보안 그룹은 EC2 노드 보안 그룹에서 오는 DB 포트만 허용한다.
- 영속 데이터는 컨테이너 파일시스템에 저장하지 않는다. 주문 데이터는 RDS, 업로드 파일은 필요 시 S3에 저장한다.
- EC2 보안 그룹은 HTTPS 등 필요한 진입 포트만 허용하고 SSH는 관리자 IP로 제한한다. DB 포트는 인터넷에 공개하지 않는다.
- CloudWatch 에이전트/로그 수집, EC2 지표 경보, RDS 자동 백업 및 스냅샷을 설정한다. K3s 설정과 배포 매니페스트는 Git으로 관리한다.

### 3) 좋아지는 기둥과 늘어나는 비용·운영 부담

- **운영 우수성:** 컨테이너 이미지와 Deployment/Service/Ingress 등 Kubernetes 배포 방식을 작은 규모부터 익히고, 선언형 매니페스트로 재현성을 높인다.
- **이식성·배포 일관성:** 개발/검증/운영 환경에서 동일한 이미지와 Kubernetes 리소스 정의를 재사용하기 쉬워진다.
- **신뢰성의 한계:** Pod 재시작/선언형 복구는 가능하지만 단일 노드·단일 AZ이므로 노드 장애에 대한 고가용성은 없다.
- **보안:** DB를 Kubernetes 노드와 분리하고 DB 인바운드를 노드 보안 그룹으로 제한한다. 컨테이너 이미지 취약점 검사와 최소 권한 ServiceAccount 적용을 권장한다.
- **비용 최적화:** EKS 관리형 컨트롤 플레인 비용 없이 단일 EC2와 단일 AZ RDS로 시작할 수 있다.
- **추가 비용·부담:** 기존 단순 EC2 실행보다 K3s 설치/업그레이드, 컨테이너 이미지 관리, 매니페스트, Ingress 및 로그 수집 운영이 추가된다. 단일 노드에 Kubernetes를 적용하는 것은 학습/개발용 절충안이며, 고가용성 운영 환경으로 간주하면 안 된다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자] -->|HTTPS 요청| PUBIP[EC2 공개 진입 주소]

  subgraph REGION[서울 리전 ap-northeast-2]
    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph PUB[퍼블릭 서브넷]
          NODE[EC2 단일 노드]
          subgraph K3S[K3s 단일 노드 클러스터]
            ING[Ingress Controller]
            SVC[Service ClusterIP]
            POD[웹/API Pod]
          end
        end
        subgraph DBPRIV[프라이빗 DB 서브넷]
          RDS[(Amazon RDS 단일 AZ)]
        end
      end
    end
  end

  PUBIP -->|노드 진입 포트| ING
  ING -->|경로 기반 전달| SVC
  SVC -->|Pod 선택 및 전달| POD
  POD -->|SQL 읽기 및 쓰기| RDS
  POD -->|HTTP 응답| ING
  ING -->|응답 반환| U
```

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(ap-northeast-2) → VPC → AZ(ap-northeast-2a) → 퍼블릭·프라이빗 DB 서브넷 경계를 그리고, 사용자/인터넷, EC2(K3s 단일 노드·Ingress Controller·Service·웹/API Pod), RDS 단일 AZ, EBS, 보안 그룹, CloudWatch 및 백업을 배치한다.

---

## 2. 사용자 1,000명 단계 — Amazon EKS 다중 AZ + ALB + RDS Multi-AZ

### 1) 병목과 장애 범위(단일 장애점)

- 단일 노드 K3s 구성에서는 노드 CPU/메모리/네트워크와 Pod 수용량이 병목이다. 노드 장애나 커널/런타임 문제로 모든 애플리케이션 Pod가 중단된다.
- 단일 AZ는 해당 AZ 장애 시 전체 서비스 중단으로 이어진다. Kubernetes Pod replica만 늘려도 워커 노드와 AZ가 하나라면 장애 도메인은 분리되지 않는다.
- Pod를 여러 개로 늘릴 때 세션을 Pod 로컬 메모리에 저장하면 다음 요청이 다른 Pod로 전달될 때 로그인 상태가 달라질 수 있다. 로컬 파일 저장도 Pod 재생성/이동 시 유실 또는 불일치가 생긴다.
- DB 연결 수, 쓰기 IOPS, 잠금 경합, 느린 쿼리 및 커넥션 풀이 병목이 될 수 있다. 애플리케이션 Pod 수 증가가 DB 연결 폭증으로 이어지지 않도록 풀 크기와 총 연결 수를 제한해야 한다.
- RDS Multi-AZ 대기 DB는 장애 조치용 동기 복제 대상이다. 대기 DB는 읽기 확장용이 아니며 애플리케이션이 대기 DB로 직접 읽기 요청을 보내지 않는다.
- EKS 컨트롤 플레인은 AWS가 관리하지만, 워커 노드/Pod 리소스 요청·제한, 네트워크, 스토리지, 애플리케이션 및 DB 운영 책임은 남는다.

### 2) 바꿀 AWS 구성

- **네트워크 경계:** 서울 리전에 VPC를 만들고 최소 2개 AZ(ap-northeast-2a, ap-northeast-2c)에 퍼블릭 서브넷, 프라이빗 워커 노드 서브넷, 프라이빗 DB 서브넷을 분산한다.
- **Kubernetes 제어 계층:** Amazon EKS 클러스터를 생성한다. EKS 관리형 컨트롤 플레인은 AWS가 가용성을 관리하며, 클러스터 엔드포인트 접근은 관리 네트워크/IAM 인증 등으로 제한한다.
- **진입 계층:** AWS Load Balancer Controller를 설치하고 Kubernetes Ingress 리소스를 선언한다. Controller가 퍼블릭 서브넷의 Application Load Balancer(ALB)를 생성/연결한다. Route 53 도메인은 ALB DNS 이름을 가리키며 ALB는 고정 IP가 아닌 DNS 엔드포인트로 접근한다.
- **애플리케이션 계층:** 두 AZ의 프라이빗 워커 노드 서브넷에 EKS Managed Node Group(EC2)을 배치한다. 노드 그룹은 최소 2개 이상의 워커 노드로 시작하고 AZ 간 분산을 설정한다. 웹/API Deployment는 최소 2개 이상의 Pod replica를 두고 topologySpreadConstraints 또는 podAntiAffinity로 AZ/노드 분산을 유도한다.
- **확장/복구:** Horizontal Pod Autoscaler(HPA)는 CPU/메모리 또는 커스텀 지표에 따라 Pod 수를 조절한다. Cluster Autoscaler 또는 Karpenter는 Pod 배치 수요에 맞춰 워커 노드를 확장한다. Pod readiness/liveness probe와 ALB 대상 헬스 체크를 함께 구성한다.
- **데이터 계층:** 프라이빗 DB 서브넷 그룹에 Amazon RDS Multi-AZ를 둔다. 애플리케이션 Pod는 RDS 주 DB 엔드포인트로 SQL 읽기/쓰기를 보낸다. RDS는 다른 AZ의 대기 DB로 동기 복제하고 장애 시 자동 장애 조치를 수행한다. 대기 DB로 읽기 요청을 보내지 않는다.
- **상태/파일 분리:** 세션은 무상태 토큰 또는 ElastiCache 등 외부 저장소로 관리한다. 업로드/정적 파일은 S3에 저장한다. 주문 데이터는 RDS에만 저장한다.
- **보안:** ALB 보안 그룹은 인터넷 HTTPS만 허용한다. 워커 노드/Pod의 인바운드는 ALB 및 필요한 클러스터 통신으로 제한한다. RDS 보안 그룹은 워커/애플리케이션 보안 경계에서 오는 DB 포트만 허용하고 DB 서브넷에는 퍼블릭 라우팅을 두지 않는다. IRSA 또는 EKS Pod Identity로 Pod별 AWS 권한을 최소화한다. 비밀정보는 Secrets Manager와 연동한다.
- **운영/관측:** CloudWatch Container Insights 및 애플리케이션 로그, EKS 감사 로그, ALB 5xx/응답시간/HealthyHostCount, Pod 재시작·CPU·메모리, 노드 상태, RDS CPU/스토리지/연결 수 경보를 설정한다. 이미지 스캔, 노드 패치, Kubernetes 버전 업그레이드, 백업 복구 테스트를 운영 절차에 포함한다.
- **아웃바운드:** 프라이빗 워커 노드의 이미지 pull/패치/외부 호출을 위해 NAT Gateway 또는 필요한 VPC 엔드포인트를 구성한다. AZ별 NAT Gateway는 AZ 장애 격리와 데이터 경로 측면에서 유리하지만 비용이 증가한다.

### 3) 좋아지는 기둥과 늘어나는 비용·운영 부담

- **신뢰성:** Pod와 워커 노드를 두 AZ에 분산해 단일 Pod/노드/AZ 장애의 영향을 줄인다. ALB 헬스 체크와 Kubernetes probe가 비정상 대상을 트래픽에서 제외하고, RDS Multi-AZ는 DB 장애 조치를 지원한다. 리전 전체 장애까지 해결하는 설계는 아니다.
- **성능 효율성:** ALB가 요청을 분산하고 HPA가 애플리케이션 Pod를, Cluster Autoscaler/Karpenter가 워커 노드를 수요에 맞춰 확장한다. 리소스 requests/limits와 적절한 노드 사이징으로 자원 경합을 관리한다.
- **운영 우수성:** 선언형 배포, RollingUpdate, readiness/liveness probe, 자동 복구, 표준화된 관측을 통해 배포 일관성과 장애 탐지 능력이 개선된다.
- **보안:** 워커/DB를 프라이빗 서브넷에 두고 ALB만 공개한다. IAM 기반 Pod 권한, 네임스페이스/네트워크 정책, 이미지 취약점 검사, Secrets Manager 연동으로 권한과 비밀정보를 통제한다.
- **비용 최적화의 상충:** EKS 클러스터 관리 요금, EC2 워커 노드 2대 이상, ALB, RDS Multi-AZ(주·대기 용량), NAT Gateway, EBS, CloudWatch 로그/지표, 데이터 전송 및 선택한 캐시/S3 비용이 추가된다. 최소 노드와 DB 대기 용량은 유휴 시간에도 비용을 발생시킨다.
- **운영 부담:** Kubernetes/EKS 버전과 애드온, 노드 AMI/패치, HPA 지표, 노드 확장, Pod 분산, Ingress/ALB Controller, IAM 권한, 네트워크 정책, 로그·경보, 배포 롤백 및 용량 계획을 관리해야 한다. Kubernetes 도입 자체가 자동으로 애플리케이션의 고가용성을 보장하지는 않는다.
- **DB 확장 한계:** Multi-AZ는 고가용성/장애 조치 목적이며 읽기 확장 기능이 아니다. 읽기 부하가 커지면 별도의 RDS Read Replica를 추가하고 애플리케이션의 읽기/쓰기 경로를 분리하는 설계를 검토한다. 리전 재해 복구는 교차 리전 백업/복제 등 별도 설계가 필요하다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자] -->|HTTPS 요청| DNS[Route 53 도메인]
  DNS -->|ALB DNS 조회 및 연결| ALB[Application Load Balancer]

  subgraph REGION[서울 리전 ap-northeast-2]
    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph PUBA[퍼블릭 서브넷 A]
          ALBA[ALB 노드 A]
        end
        subgraph WORKA[프라이빗 워커 노드 서브넷 A]
          NODEA[EC2 워커 노드 A]
          PODA[웹/API Pod A]
        end
        subgraph DBA[프라이빗 DB 서브넷 A]
          PRIMARY[(RDS 주 DB)]
        end
      end
      subgraph AZC[가용영역 ap-northeast-2c]
        subgraph PUBC[퍼블릭 서브넷 C]
          ALBC[ALB 노드 C]
        end
        subgraph WORKC[프라이빗 워커 노드 서브넷 C]
          NODEC[EC2 워커 노드 C]
          PODC[웹/API Pod C]
        end
        subgraph DBC[프라이빗 DB 서브넷 C]
          STANDBY[(RDS 대기 DB)]
        end
      end
      subgraph EKS[EKS 관리형 컨트롤 플레인]
        API[Kubernetes API Server]
        CTRL[AWS Load Balancer Controller]
      end
    end
  end

  ALB -->|Ingress 대상 트래픽| ALBA
  ALB -->|Ingress 대상 트래픽| ALBC
  ALBA -->|대상 그룹 전달| PODA
  ALBC -->|대상 그룹 전달| PODC
  PODA -->|SQL 읽기 및 쓰기| PRIMARY
  PODC -->|SQL 읽기 및 쓰기| PRIMARY
  PRIMARY -.->|동기 복제 전용, 읽기 요청 없음| STANDBY
  API -->|스케줄링 및 상태 관리| NODEA
  API -->|스케줄링 및 상태 관리| NODEC
  CTRL -->|Ingress 리소스 감시 및 ALB 구성| ALB
  PODA -->|HTTPS 응답| ALBA
  PODC -->|HTTPS 응답| ALBC
  ALBA -->|응답 반환| U
  ALBC -->|응답 반환| U
```

> 참고: EKS 컨트롤 플레인은 AWS 관리 영역이며 고객 VPC 내부의 EC2 워커 노드와 구분해 표현했다. ALB는 하나의 논리적 로드 밸런서이며 두 AZ의 퍼블릭 서브넷에 노드를 둔다. 실제 Ingress 트래픽은 ALB Target Group 설정에 따라 Pod IP 또는 노드/NodePort로 전달될 수 있다. RDS 대기 DB는 동기 복제만 받으며 애플리케이션 읽기 대상이 아니다.

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(ap-northeast-2) → VPC → AZ(ap-northeast-2a/2c) → 각 AZ의 퍼블릭·프라이빗 워커 노드·프라이빗 DB 서브넷 경계를 그리고, Route 53, 인터넷 게이트웨이, ALB, EKS 관리형 컨트롤 플레인, AWS Load Balancer Controller, EC2 Managed Node Group, 웹/API Pod(Deployment/Service/Ingress/HPA), RDS Multi-AZ 주/대기, NAT Gateway 또는 VPC 엔드포인트, CloudWatch, S3/ElastiCache(선택)를 배치한다.

---

## 배포 전 확인 항목

- [ ] 예상 동시 사용자뿐 아니라 피크 RPS, 주문/조회 비율, 페이로드 크기, 목표 응답시간을 정의한다.
- [ ] 사용자 1명 단계는 K3s 단일 노드 학습/초기 환경이며 고가용성 운영 구성으로 간주하지 않는다.
- [ ] EKS 워커 노드의 AZ 분산, Pod topology spread, PodDisruptionBudget 및 충분한 여유 용량을 검증한다.
- [ ] ALB Ingress Controller, readiness/liveness probe 및 대상 그룹 헬스 체크가 일관되게 동작하는지 검증한다.
- [ ] HPA는 requests 설정과 메트릭 서버/커스텀 메트릭이 준비된 상태에서 설정하고, 노드 자동 확장과 상호작용을 부하 테스트한다.
- [ ] Pod 수 증가로 RDS 연결 수가 폭증하지 않도록 애플리케이션 커넥션 풀 상한과 재시도/타임아웃 정책을 설정한다.
- [ ] RDS Multi-AZ 장애 조치 시 애플리케이션 재연결/재시도와 주문 중복 방지(idempotency)를 검증한다.
- [ ] 백업 복원, 이미지 취약점 검사, IAM 최소 권한, 비밀정보 회전, TLS 인증서 갱신, 노드 패치 및 롤백 절차를 문서화한다.
- [ ] AWS Pricing Calculator로 서울 리전의 EKS, EC2 워커, ALB, RDS Multi-AZ, NAT Gateway, EBS, 백업, 로그 및 데이터 전송 비용을 산정한다.
