# 쇼핑몰 주문 웹 서비스 AWS Kubernetes 설계 초안

- 리전: AWS 서울 리전 `ap-northeast-2`
- 대상: 사용자 1명 단계와 사용자 1,000명 단계
- 미리보기:

  ![AWS Kubernetes 아키텍처 미리보기](diagrams/order-service-kubernetes-preview.svg)

- 편집 원본: [AWS 2026 아이콘 키트 기반 draw.io 파일](diagrams/order-service-kubernetes.drawio)
- 전제: 사용자 수만으로 EC2 사양·Pod 수·RDS 용량을 확정하지 않는다. 피크 RPS, 주문/조회 비율, 목표 응답 시간, 데이터 크기와 부하 테스트 결과로 실제 용량을 산정한다.

## 1. 사용자 1명 단계 — 단일 노드 K3s 최소 구성

### 1) 병목과 장애 범위(단일 장애점)

- 단일 EC2에서 K3s control plane·worker와 웹/API Pod를 함께 실행하므로 EC2, 운영체제, K3s 또는 노드 네트워크에 장애가 나면 애플리케이션 전체가 중단된다.
- CPU·메모리·디스크·네트워크를 K3s 구성 요소와 웹/API Pod가 공유한다. Pod를 재시작할 수는 있어도 같은 노드의 장애 범위를 벗어나지 못한다.
- 단일 AZ이므로 해당 AZ, 서브넷 경로 또는 보안 그룹 오류에 대한 대체 경로가 없다.
- 단일 AZ RDS는 DB 엔진 장애, 스토리지 I/O 포화, 연결 수 초과, 유지보수 시간에 주문 기능 전체에 영향을 줄 수 있다.
- Pod 또는 EC2 로컬 디스크에 세션·업로드·주문 데이터를 보관하면 재배포·노드 교체 때 데이터 유실 또는 불일치가 생길 수 있다.

### 2) 바꿀 AWS 구성

- 단일 VPC와 단일 AZ(예: `ap-northeast-2a`)를 사용한다. 퍼블릭 서브넷에는 EC2 단일 노드를, 프라이빗 DB 서브넷에는 단일 AZ Amazon RDS를 둔다.
- EC2에 K3s를 설치하고, 웹/API 컨테이너를 Deployment replica 1개로 배포한다. Ingress Controller가 HTTPS 요청을 받고 ClusterIP Service가 Pod로 요청을 전달한다.
- 주문 데이터는 Kubernetes 클러스터 외부의 RDS에 저장한다. RDS 보안 그룹은 EC2 노드 보안 그룹에서 오는 DB 포트만 허용하고, DB 포트는 인터넷에 공개하지 않는다.
- 주문 상태·파일은 컨테이너 파일시스템에 저장하지 않는다. 파일은 필요 시 S3를 사용하고, 세션은 무상태 토큰 또는 외부 저장소 사용을 준비한다.
- EC2 인바운드는 필요한 HTTPS와 관리자 접근만 최소 허용하며, RDS 자동 백업·스냅샷, EC2/RDS 기본 CloudWatch 지표·알림을 설정한다. K3s 매니페스트와 배포 설정은 Git으로 관리한다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **운영 우수성:** 컨테이너 이미지, Deployment, Service, Ingress를 선언형으로 관리해 재현 가능한 배포 기반을 만든다.
- **보안:** DB를 Kubernetes 노드와 분리하고, DB 인바운드를 노드 보안 그룹으로 제한한다. 비밀정보는 운영 환경에서 Secrets Manager 연동을 검토한다.
- **비용 최적화:** EKS 관리형 control plane 비용 없이 EC2 1대와 단일 AZ RDS로 시작한다.
- **신뢰성의 한계:** K3s와 Pod의 자동 재시작은 가능하지만 단일 노드·단일 AZ·단일 DB는 고가용성 구성이 아니다.
- **추가 비용·부담:** K3s 설치·업그레이드, 컨테이너 이미지, 매니페스트, Ingress, 로그 수집과 노드 패치를 직접 운영해야 한다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자]

  subgraph REGION[서울 리전 ap-northeast-2]
    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph PUBA[퍼블릭 서브넷]
          subgraph K3S[K3s 단일 노드 EC2]
            ING[Ingress Controller]
            SVC[Service ClusterIP]
            POD[웹/API Pod]
          end
        end
        subgraph DBA[프라이빗 DB 서브넷]
          RDS[(Amazon RDS 단일 AZ)]
        end
      end
    end
  end

  U -->|HTTPS 요청| ING
  ING -->|경로 기반 전달| SVC
  SVC -->|Pod 선택 및 전달| POD
  POD -->|SQL 읽기 및 쓰기| RDS
  RDS -->|쿼리 결과 반환| POD
  POD -->|애플리케이션 응답| ING
  ING -->|HTTPS 응답| U
```

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

[AWS 2026 아이콘 키트 도식](diagrams/order-service-kubernetes.drawio)의 **사용자 1명** 페이지에서 리전 → VPC → 단일 AZ → 퍼블릭·프라이빗 DB 서브넷 경계를 그리고, 사용자/인터넷, EC2(K3s 단일 노드·Ingress·Service·웹/API Pod), RDS 단일 AZ, 보안 그룹, CloudWatch, 백업 및 필요 시 S3를 배치한다.

---

## 2. 사용자 1,000명 단계 — Amazon EKS 다중 AZ + ALB + RDS Multi-AZ

### 1) 병목과 장애 범위(단일 장애점)

- 단일 노드 K3s에서는 노드 CPU·메모리·네트워크와 Pod 수용량이 병목이며, 노드 또는 AZ 장애가 전체 서비스 중단으로 이어진다.
- 웹/API Pod를 늘려도 세션을 Pod 로컬 메모리에 저장하거나 파일을 로컬 디스크에 저장하면, 요청이 다른 Pod로 분산될 때 상태 불일치가 생길 수 있다.
- Pod 수가 늘면 DB 연결 수가 급증할 수 있다. 느린 쿼리, 쓰기 IOPS, 잠금 경합, 커넥션 풀 크기와 총 연결 수가 RDS 주 DB의 주요 병목이다.
- RDS Multi-AZ 대기 DB는 장애 조치용 동기 복제 대상이다. 읽기 확장용 인스턴스가 아니므로 애플리케이션은 대기 DB로 읽기 요청을 보내지 않는다.
- EKS control plane은 AWS가 관리하지만 워커 노드·Pod의 리소스 요청/제한, 배포, 네트워크, 애플리케이션, DB 및 비용 운영 책임은 남는다.

### 2) 바꿀 AWS 구성

- **네트워크 경계:** 하나의 VPC를 `ap-northeast-2a`, `ap-northeast-2c` 두 AZ에 걸쳐 구성한다. 각 AZ에 퍼블릭 서브넷, 프라이빗 워커 노드 서브넷, 프라이빗 DB 서브넷을 둔다.
- **Kubernetes 제어 계층:** Amazon EKS 관리형 control plane을 사용한다. 클러스터 접근은 IAM 인증과 허용된 관리 네트워크로 제한한다.
- **진입 계층:** AWS Load Balancer Controller가 Ingress 리소스를 감시해 두 퍼블릭 서브넷에 걸친 Application Load Balancer(ALB)를 구성한다. ALB는 헬스 체크로 비정상 대상을 제외한다.
- **애플리케이션 계층:** 서로 다른 AZ의 프라이빗 서브넷에 EC2 워커 노드를 한 대 이상씩 둔 EKS Managed Node Group을 구성한다. 웹/API Deployment는 최소 2개 Pod replica로 시작하고, topology spread 또는 pod anti-affinity로 Pod를 노드·AZ에 분산한다.
- **확장·복구:** readiness/liveness probe와 ALB 대상 헬스 체크를 함께 구성한다. HPA는 Pod를, Cluster Autoscaler 또는 Karpenter는 워커 노드를 수요에 맞춰 확장한다.
- **데이터 계층:** RDS Multi-AZ의 주 DB는 SQL 읽기·쓰기를 처리하고 다른 AZ의 대기 DB로 동기 복제한다. 장애 시 RDS가 자동 장애 조치하며, 대기 DB로는 애플리케이션 읽기 요청을 보내지 않는다.
- **상태·파일·보안:** 세션은 무상태 토큰 또는 외부 세션 저장소로, 파일은 S3로 분리한다. ALB만 공개하고 워커·RDS는 프라이빗 서브넷에 둔다. Pod Identity 또는 IRSA와 Secrets Manager를 사용해 Pod별 권한과 비밀정보를 최소화한다.
- **관측:** CloudWatch Container Insights, EKS 감사 로그, ALB 5xx·응답 시간·정상 대상 수, Pod 재시작·CPU·메모리, 노드 상태, RDS CPU·연결 수·스토리지·장애 조치 이벤트에 대한 대시보드와 알림을 구성한다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **신뢰성:** Pod와 EC2 워커 노드를 두 AZ에 분산해 단일 Pod·노드·AZ 장애 범위를 줄인다. ALB 헬스 체크와 Kubernetes probe가 비정상 대상을 트래픽에서 제외하고, RDS Multi-AZ는 DB 장애 조치를 지원한다.
- **성능 효율성:** ALB가 요청을 분산하고 HPA가 Pod를, 노드 자동 확장기가 워커 노드를 수요에 맞춰 확장한다.
- **운영 우수성:** 선언형 배포, RollingUpdate, probe, 표준화된 로그·지표·알림으로 배포 일관성과 장애 탐지 능력이 개선된다.
- **보안:** ALB만 공개하고 워커·DB를 프라이빗 서브넷에 배치한다. IAM 기반 Pod 권한, 최소 보안 그룹 규칙, 이미지 검사와 비밀정보 분리로 접근 경계를 강화한다.
- **비용 최적화의 상충:** EKS 관리 요금, 최소 2대 이상의 EC2 워커 노드, ALB, RDS Multi-AZ의 주·대기 용량, NAT Gateway 또는 VPC 엔드포인트, EBS, CloudWatch 로그·지표와 데이터 전송 비용이 추가된다.
- **운영 부담:** EKS·애드온·노드 AMI·Kubernetes 버전, HPA와 노드 확장, Pod 분산, Ingress/ALB Controller, IAM, 로그·경보, 배포 롤백과 용량 계획을 관리해야 한다. Multi-AZ는 읽기 확장 기능이 아니며, 읽기 확장이 필요하면 별도의 Read Replica를 검토한다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자]
  ALB[Application Load Balancer]

  subgraph REGION[서울 리전 ap-northeast-2]
    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph PUBA[퍼블릭 서브넷 A]
          ALBA[ALB 노드 A]
        end
        subgraph APPA[프라이빗 워커 노드 서브넷 A]
          NODEA[EC2 워커 노드 A]
          PODA[웹/API Pod A]
          CTRL[AWS Load Balancer Controller]
        end
        subgraph DBA[프라이빗 DB 서브넷 A]
          PRIMARY[(RDS 주 DB)]
        end
      end

      subgraph AZC[가용영역 ap-northeast-2c]
        subgraph PUBC[퍼블릭 서브넷 C]
          ALBC[ALB 노드 C]
        end
        subgraph APPC[프라이빗 워커 노드 서브넷 C]
          NODEC[EC2 워커 노드 C]
          PODC[웹/API Pod C]
        end
        subgraph DBC[프라이빗 DB 서브넷 C]
          STANDBY[(RDS 대기 DB)]
        end
      end
    end
    EKS[EKS 관리형 control plane]
  end

  U -->|HTTPS 요청| ALB
  ALB -->|AZ A로 요청 분산| ALBA
  ALB -->|AZ C로 요청 분산| ALBC
  ALBA -->|대상 그룹 트래픽 전달| PODA
  ALBC -->|대상 그룹 트래픽 전달| PODC
  PODA -->|SQL 읽기 및 쓰기| PRIMARY
  PODC -->|SQL 읽기 및 쓰기| PRIMARY
  PRIMARY -->|쿼리 결과 반환| PODA
  PRIMARY -->|쿼리 결과 반환| PODC
  PRIMARY -.->|동기 복제 전용 — 읽기 요청 없음| STANDBY
  CTRL -->|Ingress 리소스 감시 및 ALB 구성| ALB
  EKS -->|스케줄링 및 상태 관리| NODEA
  EKS -->|스케줄링 및 상태 관리| NODEC
  PODA -->|애플리케이션 응답| ALBA
  PODC -->|애플리케이션 응답| ALBC
  ALBA -->|HTTPS 응답| U
  ALBC -->|HTTPS 응답| U
```

> RDS 대기 DB는 애플리케이션 연결 대상이 아니다. 주 DB에서 대기 DB로 이어지는 점선은 동기 복제만 뜻하며, 대기 DB에는 읽기 요청을 보내지 않는다.

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

[AWS 2026 아이콘 키트 도식](diagrams/order-service-kubernetes.drawio)의 **사용자 1,000명** 페이지에서 리전 → VPC → 2개 AZ → 각 AZ의 퍼블릭·프라이빗 워커 노드·프라이빗 DB 서브넷 경계를 그리고, 사용자/인터넷, ALB, EKS control plane, AWS Load Balancer Controller, AZ별 EC2 워커 노드와 웹/API Pod, RDS Multi-AZ 주/대기 DB, 보안 그룹, CloudWatch, 백업 및 필요 시 S3·외부 세션 저장소를 배치한다.

---

## 배포 전 확인 항목

- [ ] 피크 RPS, 주문/조회 비율, 목표 p95/p99 응답 시간, 허용 오류율과 복구 목표를 정의한다.
- [ ] 1명 단계의 K3s 단일 노드는 학습·초기 환경용이며, 고가용성 운영 구성으로 간주하지 않는다.
- [ ] 1,000명 단계에서 EC2 워커 노드와 웹/API Pod가 서로 다른 AZ에 실제로 분산됐는지, 한 AZ 장애 시 남은 용량이 충분한지 검증한다.
- [ ] ALB 대상 그룹 헬스 체크, Ingress, readiness/liveness probe, HPA와 노드 자동 확장을 부하 테스트한다.
- [ ] Pod 수 증가가 RDS 연결 수 폭증으로 이어지지 않도록 커넥션 풀 상한, 재시도·타임아웃, 주문 멱등성 정책을 설정한다.
- [ ] RDS Multi-AZ 장애 조치 시 애플리케이션 재연결과 주문 중복 방지 처리를 검증하고, 대기 DB에 읽기 연결이 없는지 점검한다.
- [ ] AWS Pricing Calculator로 서울 리전의 EKS, EC2 워커, ALB, RDS Multi-AZ, NAT Gateway 또는 VPC 엔드포인트, EBS, 백업, 로그·지표 및 데이터 전송 비용을 산정한다.
