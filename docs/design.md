# 쇼핑몰 주문 웹 서비스 AWS Kubernetes 설계 초안

- 리전: AWS 서울 리전 `ap-northeast-2`
- 대상: 사용자 1명, 1,000명, 1만~10만명, 50만명, 100만명 단계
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

---

## 3. 사용자 1만~10만 단계 — 읽기·정적 콘텐츠·반복 조회 분리

### 1) 병목과 장애 범위(단일 장애점)

- 웹/API Pod와 워커 노드를 수평 확장해도 상품·카테고리·주문 내역처럼 읽기 빈도가 높은 요청이 RDS 주 DB에 집중되면 DB CPU, 읽기 IOPS, 연결 수와 잠금 경합이 병목이 된다.
- RDS Read Replica는 비동기 복제이므로 복제 지연이 발생할 수 있다. 주문 직후 상태 확인, 결제 상태처럼 최신성이 필요한 읽기를 복제본으로 보내면 오래된 결과가 표시될 수 있다.
- ElastiCache가 단일 노드이거나 캐시 장애·대량 캐시 미스에 대비하지 않으면 RDS 주 DB로 트래픽이 급증하는 캐시 스탬피드가 생길 수 있다.
- 정적 파일을 웹/API Pod에서 직접 제공하면 애플리케이션 CPU·네트워크와 배포가 정적 파일 트래픽의 영향을 받는다. S3 원본 또는 CloudFront 설정 오류는 파일 제공 범위에 영향을 준다.
- RDS Multi-AZ 대기 DB는 고가용성용 동기 복제 대상이며, Read Replica와 역할이 다르다. 대기 DB에는 애플리케이션 읽기 요청을 보내지 않는다.

### 2) 바꿀 AWS 구성

- EKS 다중 AZ, ALB, EC2 워커 노드, 웹/API Deployment와 RDS Multi-AZ 주·대기 DB 구성을 유지한다.
- **읽기 경로:** RDS 주 DB는 주문 쓰기와 최신성이 필요한 읽기를 처리한다. 별도의 RDS Read Replica는 상품·카탈로그·지연 허용 주문 조회처럼 읽기 부하를 분산할 수 있는 요청만 처리한다.
- **반복 조회:** ElastiCache for Redis를 다중 AZ 복제 그룹으로 구성한다. 상품·카테고리·세션 등 적합한 데이터를 TTL, 무효화, 요청 병합 정책과 함께 캐시한다. 캐시는 원본 주문 데이터가 아니다.
- **정적 파일:** 이미지·CSS·JavaScript·첨부 파일은 S3에 저장하고 CloudFront를 통해 배포한다. 동적 API는 기존 ALB → EKS 경로로 유지한다.
- **운영 보호:** Cache hit ratio, evictions, Redis 메모리·연결 수, Read Replica lag, RDS 연결 수·쿼리 지연, CloudFront cache hit ratio·오류율을 관측하고 알림을 둔다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **성능 효율성:** CloudFront가 정적 콘텐츠를 엣지에서 제공하고, Redis와 Read Replica가 반복·지연 허용 읽기를 분산해 주 DB의 부하를 낮춘다.
- **신뢰성:** RDS Multi-AZ는 장애 조치용으로 유지하고, Redis 다중 AZ와 캐시 장애 시 DB 보호 정책으로 일부 계층 장애의 영향을 줄인다.
- **운영 우수성:** 캐시 적중률, ReplicaLag, 원본 S3 오류, CloudFront 오류를 계층별로 관측해 병목 원인을 분리한다.
- **보안:** S3 버킷은 비공개로 유지하고 CloudFront만 원본에 접근하게 하며, 캐시·DB 접근은 워커 Pod 보안 경계와 최소 권한 IAM으로 제한한다.
- **비용·운영 부담:** Read Replica, ElastiCache 복제 그룹, CloudFront 요청·전송, S3 저장·요청 비용이 추가된다. 캐시 키·TTL·무효화, 읽기/쓰기 라우팅과 복제 지연에 따른 일관성 정책을 운영해야 한다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자] -->|정적 파일 HTTPS 요청| CF[Amazon CloudFront]
  U -->|동적 API HTTPS 요청| ALB[Application Load Balancer]

  subgraph REGION[서울 리전 ap-northeast-2]
    S3[(Amazon S3 정적 파일 원본)]

    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph APPA[프라이빗 워커 노드 서브넷 A]
          PODA[웹/API Pod A]
        end
        subgraph DBA[프라이빗 DB 서브넷 A]
          PRIMARY[(RDS 주 DB)]
          REPLICA[(RDS Read Replica)]
        end
      end
      subgraph AZC[가용영역 ap-northeast-2c]
        subgraph APPC[프라이빗 워커 노드 서브넷 C]
          PODC[웹/API Pod C]
        end
        subgraph DBC[프라이빗 DB 서브넷 C]
          STANDBY[(RDS 대기 DB)]
        end
      end
      CACHE[(ElastiCache for Redis)]
    end
  end

  CF -->|정적 파일 원본 조회| S3
  ALB -->|대상 그룹 트래픽 전달| PODA
  ALB -->|대상 그룹 트래픽 전달| PODC
  PODA -->|반복 조회 캐시 조회·갱신| CACHE
  PODC -->|반복 조회 캐시 조회·갱신| CACHE
  PODA -->|주문 쓰기·최신성 읽기| PRIMARY
  PODC -->|주문 쓰기·최신성 읽기| PRIMARY
  PODA -->|지연 허용 읽기| REPLICA
  PODC -->|지연 허용 읽기| REPLICA
  PRIMARY -.->|동기 복제 전용 — 읽기 요청 없음| STANDBY
  PRIMARY -.->|비동기 복제 — 복제 지연 가능| REPLICA
```

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(`ap-northeast-2`) → VPC → 2개 AZ → 퍼블릭·프라이빗 워커 노드·프라이빗 DB·프라이빗 캐시 서브넷 경계를 그리고, CloudFront, 비공개 S3 원본, ALB, EKS·EC2 워커 노드·웹/API Pod, ElastiCache Redis, RDS 주/대기 DB와 별도 Read Replica, 보안 그룹·CloudWatch를 배치한다.

---

## 4. 사용자 50만 단계 — EC2 Auto Scaling으로 웹 계층 용량 조절

### 1) 병목과 장애 범위(단일 장애점)

- 트래픽 급증 시 Pod만 늘리고 이를 배치할 EC2 워커 노드가 부족하면 Pending Pod가 늘어나며 처리량이 증가하지 않는다. 반대로 노드 확장이 늦으면 ALB 대기 시간과 오류율이 상승할 수 있다.
- 고정된 EC2 수는 평상시 유휴 비용을 높이고 피크에는 웹/API 처리 용량 부족을 만든다. 스케일 인이 너무 빠르면 연결 중인 요청 또는 종료 중인 Pod에 영향을 줄 수 있다.
- 워커 노드가 여러 대로 늘어도 RDS 주 DB의 쓰기 처리량, 연결 수, Redis 핫키, Read Replica 복제 지연은 별도의 병목으로 남는다.
- Auto Scaling Group의 최소·최대·원하는 용량, 다중 AZ 균형, 헬스 체크·드레이닝 설정이 잘못되면 한 AZ 또는 일부 노드에 부하가 집중될 수 있다.

### 2) 바꿀 AWS 구성

- EKS Managed Node Group의 EC2 워커 노드를 Auto Scaling Group으로 관리한다. 최소 2개 AZ에 걸쳐 최소·원하는·최대 용량을 정하고, 한 AZ 장애 시에도 남은 AZ가 감당할 수 있는 N+1 여유를 둔다.
- HPA는 CPU·메모리 또는 요청률로 웹/API Pod 수를 조절하고, Cluster Autoscaler 또는 Karpenter가 배치 불가 Pod 수요에 맞춰 EC2 Auto Scaling Group의 워커 노드 수를 조절한다.
- ALB 대상 그룹의 deregistration delay, Pod terminationGracePeriodSeconds, readiness probe와 PodDisruptionBudget을 맞춰 스케일 인·배포 중 연결을 안전하게 드레이닝한다.
- CloudFront/S3, ElastiCache, RDS Read Replica, RDS Multi-AZ를 그대로 유지한다. 노드 수 증가가 RDS 연결 폭증으로 이어지지 않도록 Pod별 커넥션 풀 상한을 설정한다.
- EC2 CPU·메모리·네트워크, ASG desired/in-service/pending 인스턴스, 노드 조인 시간, Pending Pod, HPA·노드 확장 지연, ALB 지연·5xx를 함께 모니터링한다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **성능 효율성:** 요청량에 맞춰 웹/API Pod와 그 실행 기반인 EC2 워커 노드 수를 함께 늘려 피크 처리량을 확보한다.
- **신뢰성:** 다중 AZ ASG와 헬스 체크가 비정상 노드를 교체하고, AZ 간 용량 균형으로 단일 노드·AZ 장애 영향을 줄인다.
- **비용 최적화:** 비피크에는 노드 수를 줄이고 피크에만 확장할 수 있지만, 최소 용량·스케일 아웃 여유와 신규 노드 준비 시간의 균형이 필요하다.
- **운영 우수성:** 확장 임계치, 최대 용량, 장애 시 용량, 드레이닝·롤백·알림을 코드와 운영 절차로 관리한다.
- **비용·운영 부담:** 추가 EC2·EBS·네트워크·로그 비용과 함께 스케일 정책 튜닝, 용량 계획, 이미지 캐시·노드 부팅 시간, 과도한 확장 또는 스케일 인 방지 운영이 늘어난다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자] -->|동적 API HTTPS 요청| ALB[Application Load Balancer]

  subgraph REGION[서울 리전 ap-northeast-2]
    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        ASGA[EC2 Auto Scaling 워커 노드 A]
        PODA[웹/API Pod A]
      end
      subgraph AZC[가용영역 ap-northeast-2c]
        ASGC[EC2 Auto Scaling 워커 노드 C]
        PODC[웹/API Pod C]
      end
      PRIMARY[(RDS 주 DB)]
      STANDBY[(RDS 대기 DB)]
      REPLICA[(RDS Read Replica)]
      CACHE[(ElastiCache Redis)]
    end
    HPA[Horizontal Pod Autoscaler]
    CA[Cluster Autoscaler 또는 Karpenter]
  end

  ALB -->|AZ A 대상 그룹 트래픽| PODA
  ALB -->|AZ C 대상 그룹 트래픽| PODC
  HPA -->|Pod replica 수 조절| PODA
  HPA -->|Pod replica 수 조절| PODC
  CA -->|ASG 용량 조절| ASGA
  CA -->|ASG 용량 조절| ASGC
  ASGA -->|Pod 실행 용량 제공| PODA
  ASGC -->|Pod 실행 용량 제공| PODC
  PODA -->|캐시 조회·갱신| CACHE
  PODC -->|캐시 조회·갱신| CACHE
  PODA -->|주문 쓰기·최신성 읽기| PRIMARY
  PODC -->|주문 쓰기·최신성 읽기| PRIMARY
  PODA -->|지연 허용 읽기| REPLICA
  PODC -->|지연 허용 읽기| REPLICA
  PRIMARY -.->|동기 복제 전용 — 읽기 요청 없음| STANDBY
  PRIMARY -.->|비동기 복제 — 복제 지연 가능| REPLICA
```

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(`ap-northeast-2`) → VPC → 2개 AZ → 각 AZ의 퍼블릭·프라이빗 워커 노드·DB·캐시 서브넷 경계를 그리고, ALB, EKS, HPA, Cluster Autoscaler 또는 Karpenter, AZ별 EC2 Auto Scaling Group·워커 노드·웹/API Pod, ElastiCache, RDS 주/대기·Read Replica, CloudFront/S3와 CloudWatch Auto Scaling 지표를 배치한다.

---

## 5. 사용자 100만 단계 — SQS와 Lambda를 이용한 주문 후속 작업 비동기화

### 1) 병목과 장애 범위(단일 장애점)

- 주문 생성 요청 안에서 알림 전송, 재고 후처리, 영수증 생성, 분석 이벤트 전달을 동기 실행하면 웹/API Pod와 DB 연결이 오래 점유되어 응답 시간이 악화된다.
- SQS 소비량이 발행량보다 낮으면 큐 적체와 후속 처리 지연이 발생한다. Lambda 동시성을 무제한으로 늘리면 RDS 주 DB·외부 API에 쓰기 폭주를 만들 수 있다.
- SQS Standard는 중복 전달과 순서 변경이 가능하다. Lambda가 같은 주문 후속 작업을 여러 번 실행해도 안전하도록 멱등성 키와 상태 전이를 구현해야 한다.
- 실패 메시지를 격리할 DLQ, 재시도·visibility timeout·예약된 재처리 절차가 없으면 오류가 반복되거나 업무 누락을 발견하기 어렵다.
- SQS/Lambda는 비동기 후속 작업용이다. 주문 생성의 핵심 트랜잭션 성공 여부와 즉시 사용자 응답은 RDS 주 DB와 웹/API 경로에서 확정해야 한다.

### 2) 바꿀 AWS 구성

- 주문 웹/API Pod는 주문 트랜잭션을 RDS 주 DB에 확정한 뒤, Transactional Outbox 또는 동등한 내구성 있는 발행 절차로 주문 후속 작업 이벤트를 SQS Standard Queue에 전달한다.
- Lambda는 SQS event source mapping으로 메시지를 배치 처리한다. 알림·재고 반영·영수증·분석 등 후속 작업을 실행하며, 필요한 결과만 RDS 주 DB 또는 해당 외부 서비스에 기록한다.
- 실패한 메시지는 설정한 재시도 횟수 뒤 DLQ로 이동한다. DLQ 재처리는 원인 수정 후 통제된 동시성으로 수행하고, 메시지 보존 기간·visibility timeout·batch size를 작업 시간에 맞춘다.
- Lambda reserved concurrency 또는 event source maximum concurrency로 DB와 외부 API를 보호한다. 함수는 멱등성 키, 제한된 재시도, 지수 백오프와 관측 가능한 오류 처리를 적용한다.
- 앞 단계의 CloudFront/S3, ElastiCache, RDS Read Replica, EC2 Auto Scaling 기반 EKS 워커 노드, RDS Multi-AZ를 유지한다. 주문 쓰기와 최신성 읽기는 계속 RDS 주 DB로, 지연 허용 읽기만 Read Replica로 보낸다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **성능 효율성:** 오래 걸리는 후속 작업을 요청 경로에서 분리해 주문 API의 응답 시간과 웹/API Pod·DB 연결 점유를 줄인다.
- **신뢰성:** SQS의 내구성 있는 버퍼, Lambda 재시도, DLQ와 멱등성 처리가 일시 장애·중복 전달을 흡수한다.
- **운영 우수성:** 큐 깊이, 오래된 메시지 지연, DLQ 수, Lambda 오류·duration·throttle을 기준으로 처리량과 장애를 관측하고 재처리 절차를 표준화한다.
- **보안:** Lambda IAM 역할은 필요한 SQS·RDS·알림 서비스 권한만 갖고, 메시지·로그·DLQ 데이터는 KMS 암호화와 민감정보 마스킹을 적용한다.
- **비용 최적화의 상충:** Lambda 요청·실행 시간, SQS 요청, DLQ 보존·재처리, 로그·지표 비용이 추가된다. 잘못된 배치 크기·동시성은 비용과 DB 부하를 동시에 높일 수 있다.
- **운영 부담:** 이벤트 스키마 버전, Outbox 발행, 멱등성, 순서·중복 정책, DLQ 재처리, 동시성 제한, 외부 API 실패·재시도 정책을 운영해야 한다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자] -->|주문 API HTTPS 요청| ALB[Application Load Balancer]

  subgraph REGION[서울 리전 ap-northeast-2]
    SQS[[Amazon SQS Standard Queue]]
    DLQ[[SQS Dead Letter Queue]]
    LAMBDA[AWS Lambda]

    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph APPA[프라이빗 워커 노드 서브넷 A]
          APIA[웹/API Pod A]
        end
        subgraph DBA[프라이빗 DB 서브넷 A]
          PRIMARY[(RDS 주 DB)]
          REPLICA[(RDS Read Replica)]
        end
      end

      subgraph AZC[가용영역 ap-northeast-2c]
        subgraph APPC[프라이빗 워커 노드 서브넷 C]
          APIC[웹/API Pod C]
        end
        subgraph DBC[프라이빗 DB 서브넷 C]
          STANDBY[(RDS 대기 DB)]
        end
      end
    end
  end

  ALB -->|AZ A 대상 그룹 트래픽| APIA
  ALB -->|AZ C 대상 그룹 트래픽| APIC
  APIA -->|주문 트랜잭션 쓰기| PRIMARY
  APIC -->|주문 트랜잭션 쓰기| PRIMARY
  APIA -->|후속 작업 이벤트 발행| SQS
  APIC -->|후속 작업 이벤트 발행| SQS
  SQS -->|배치 메시지 전달| LAMBDA
  LAMBDA -->|후속 작업 결과 기록| PRIMARY
  SQS -->|재시도 초과 메시지 격리| DLQ
  PRIMARY -.->|동기 복제 전용 — 읽기 요청 없음| STANDBY
  PRIMARY -.->|비동기 복제 — 지연 허용 읽기용| REPLICA
```

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(`ap-northeast-2`) → VPC → 2개 AZ → 퍼블릭·프라이빗 워커 노드·DB·캐시 서브넷 경계를 그리고, CloudFront/S3, ALB, EKS·HPA·EC2 Auto Scaling 워커 노드·웹/API Pod, ElastiCache, RDS 주/대기·Read Replica, SQS·DLQ·Lambda, IAM 역할, KMS, CloudWatch·알림을 배치한다.

---

## 6. 사용자 100만 단계 전체 구성 Mermaid flowchart LR

```mermaid
flowchart LR
  U[사용자] -->|정적 파일 HTTPS 요청| CF[Amazon CloudFront]
  U -->|동적 API HTTPS 요청| ALB[Application Load Balancer]

  subgraph REGION[서울 리전 ap-northeast-2]
    S3[(Amazon S3 정적 파일 원본)]
    SQS[[Amazon SQS Standard Queue]]
    DLQ[[SQS Dead Letter Queue]]
    LAMBDA[AWS Lambda]

    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph PUBA[퍼블릭 서브넷 A]
          ALBA[ALB 노드 A]
        end
        subgraph APPA[프라이빗 워커 노드 서브넷 A]
          ASGA[EC2 Auto Scaling 워커 노드 A]
          PODA[웹/API Pod A]
        end
        subgraph DBA[프라이빗 DB 서브넷 A]
          PRIMARY[(RDS 주 DB)]
          REPLICA[(RDS Read Replica)]
        end
      end

      subgraph AZC[가용영역 ap-northeast-2c]
        subgraph PUBC[퍼블릭 서브넷 C]
          ALBC[ALB 노드 C]
        end
        subgraph APPC[프라이빗 워커 노드 서브넷 C]
          ASGC[EC2 Auto Scaling 워커 노드 C]
          PODC[웹/API Pod C]
        end
        subgraph DBC[프라이빗 DB 서브넷 C]
          STANDBY[(RDS 대기 DB)]
        end
      end

      CACHE[(ElastiCache for Redis)]
    end

    EKS[EKS 관리형 control plane]
    HPA[Horizontal Pod Autoscaler]
    CA[Cluster Autoscaler 또는 Karpenter]
  end

  CF -->|정적 파일 원본 조회| S3
  ALB -->|AZ A로 요청 분산| ALBA
  ALB -->|AZ C로 요청 분산| ALBC
  ALBA -->|대상 그룹 트래픽 전달| PODA
  ALBC -->|대상 그룹 트래픽 전달| PODC
  HPA -->|Pod replica 수 조절| PODA
  HPA -->|Pod replica 수 조절| PODC
  CA -->|ASG 용량 조절| ASGA
  CA -->|ASG 용량 조절| ASGC
  EKS -->|스케줄링 및 상태 관리| ASGA
  EKS -->|스케줄링 및 상태 관리| ASGC
  ASGA -->|Pod 실행 용량 제공| PODA
  ASGC -->|Pod 실행 용량 제공| PODC
  PODA -->|반복 조회 캐시 조회·갱신| CACHE
  PODC -->|반복 조회 캐시 조회·갱신| CACHE
  PODA -->|주문 쓰기·최신성 읽기| PRIMARY
  PODC -->|주문 쓰기·최신성 읽기| PRIMARY
  PODA -->|지연 허용 읽기| REPLICA
  PODC -->|지연 허용 읽기| REPLICA
  PODA -->|주문 후속 작업 이벤트 발행| SQS
  PODC -->|주문 후속 작업 이벤트 발행| SQS
  SQS -->|배치 메시지 전달| LAMBDA
  LAMBDA -->|후속 작업 결과 기록| PRIMARY
  SQS -->|재시도 초과 메시지 격리| DLQ
  PRIMARY -.->|동기 복제 — 대기 DB 읽기 요청 없음| STANDBY
  PRIMARY -.->|비동기 복제 — Read Replica 지연 가능| REPLICA
```

> RDS Multi-AZ 대기 DB는 고가용성·장애 조치용이며 애플리케이션 읽기 대상이 아니다. RDS Read Replica만 지연 허용 읽기를 처리하고, 비동기 복제 지연이 있을 수 있다. SQS/Lambda는 주문 후속 작업만 비동기화하며 주문 트랜잭션의 최종 확정은 RDS 주 DB에서 수행한다.
