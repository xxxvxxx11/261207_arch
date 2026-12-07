# 쇼핑몰 주문 웹 서비스 AWS 설계 초안

- 리전: AWS 서울 리전 `ap-northeast-2`
- 대상: 사용자 1명 단계와 사용자 1,000명 단계
- 전제: 실제 인스턴스 유형과 DB 용량은 피크 RPS, 주문/조회 비율, 목표 응답 시간, 부하 테스트 결과를 바탕으로 확정한다. 이 문서는 단계별 아키텍처 방향을 정의한다.

## 1. 사용자 1명 단계 — 단일 AZ 최소 구성

### 1) 병목과 장애 범위(단일 장애점)

- 단일 EC2 웹 서버가 웹 요청 처리, 애플리케이션 실행, 네트워크 진입을 모두 맡으므로 CPU·메모리·디스크·네트워크가 병목이 될 수 있다. EC2 인스턴스 또는 해당 웹 서버 프로세스에 장애가 나면 서비스 전체가 중단된다.
- 단일 가용영역(AZ)에만 배치하므로 해당 AZ, 서브넷 경로, 보안 그룹 설정에 문제가 생기면 대체 경로가 없다.
- 단일 AZ RDS 인스턴스는 DB 엔진 장애, 스토리지 I/O 포화, 연결 수 초과, 유지보수 시간에 주문 기능 전체에 영향을 줄 수 있다.
- 웹 서버의 로컬 디스크에 세션·업로드·주문 데이터를 보관하면 인스턴스 교체나 장애 때 데이터 유실 또는 불일치가 발생할 수 있다.

### 2) 바꿀 AWS 구성

- 서울 리전의 VPC 안에서 단일 AZ(예: `ap-northeast-2a`)를 사용한다.
- 퍼블릭 서브넷에 단일 EC2 웹 서버를 두고, HTTPS 요청을 직접 받는다. 운영 접근은 관리자 IP로 제한하고, 애플리케이션 포트는 필요한 경로만 연다.
- 같은 AZ의 프라이빗 DB 서브넷에 단일 AZ Amazon RDS를 둔다. RDS는 EC2 웹 서버 보안 그룹에서 오는 DB 포트만 허용하며 인터넷에서 직접 접근할 수 없게 한다.
- 주문 데이터는 RDS에 저장하고, 업로드 파일이 필요하면 S3를 사용한다. EC2 로컬 디스크는 애플리케이션 실행용으로만 사용한다.
- RDS 자동 백업, EC2/RDS 기본 CloudWatch 지표와 장애 알림을 설정한다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **보안:** DB를 프라이빗 서브넷에 두고, 보안 그룹으로 웹 서버와 DB 간 통신만 허용해 공격 표면을 줄인다.
- **운영 우수성:** RDS 자동 백업과 기본 지표·알림을 사용해 최소한의 복구·관측 체계를 갖춘다.
- **비용 최적화:** EC2 1대와 단일 AZ RDS로 시작하므로 초기 고정 비용과 구성 복잡도가 낮다.
- **신뢰성의 한계:** 서버·AZ·DB가 각각 하나뿐이어서 단일 장애점을 제거하지 못한다.
- **추가 비용·부담:** EC2, RDS, 스토리지·백업, 모니터링 비용이 발생하며, OS 패치·애플리케이션 배포·백업 복원 검증은 직접 운영해야 한다.

### 4) Mermaid 흐름도

```mermaid
flowchart LR
  U[사용자]

  subgraph REGION[서울 리전 ap-northeast-2]
    subgraph VPC[VPC]
      subgraph AZA[가용영역 ap-northeast-2a]
        subgraph PUBA[퍼블릭 서브넷]
          WEB[EC2 웹 서버]
        end
        subgraph DBA[프라이빗 DB 서브넷]
          RDS[(Amazon RDS 단일 AZ)]
        end
      end
    end
  end

  U -->|HTTPS 요청| WEB
  WEB -->|SQL 읽기 및 쓰기| RDS
  RDS -->|쿼리 결과 반환| WEB
  WEB -->|HTTPS 응답| U
```

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(`ap-northeast-2`) → VPC → 단일 AZ → 퍼블릭 서브넷·프라이빗 DB 서브넷 경계를 그리고, 사용자/인터넷, EC2 웹 서버, Amazon RDS 단일 AZ, 보안 그룹, CloudWatch, 백업 및 필요 시 S3를 배치한다.

---

## 2. 사용자 1,000명 단계 — ALB, 2개 AZ의 EC2 웹 서버, RDS Multi-AZ

### 1) 병목과 장애 범위(단일 장애점)

- 단일 EC2 웹 서버와 단일 AZ 구성은 트래픽 증가뿐 아니라 인스턴스·AZ 장애에도 전체 서비스가 멈추는 단일 장애점이다.
- 웹 서버를 두 대로 늘려도 세션을 서버 메모리에 보관하거나 파일을 로컬 디스크에 저장하면 요청이 다른 서버로 분산될 때 로그인 상태와 데이터가 일관되지 않을 수 있다.
- 웹 계층이 확장되어도 DB 연결 수, 느린 쿼리, 쓰기 IOPS, 잠금 경합이 RDS 주 DB의 병목이 될 수 있다. 웹 서버별 커넥션 풀 상한과 총 DB 연결 수를 관리해야 한다.
- RDS Multi-AZ의 대기 DB는 장애 조치용 동기 복제 대상이다. 읽기 확장용 인스턴스가 아니므로 애플리케이션은 대기 DB로 읽기 요청을 보내지 않는다.
- ALB, 두 웹 서버, RDS Multi-AZ로 단일 서버·단일 AZ 장애 범위는 줄어들지만, 리전 전체 장애와 애플리케이션 논리 오류·잘못된 배포는 별도 대응이 필요하다.

### 2) 바꿀 AWS 구성

- 하나의 VPC를 `ap-northeast-2a`, `ap-northeast-2c`의 두 AZ에 걸쳐 구성하고, 각 AZ에 퍼블릭 서브넷과 프라이빗 애플리케이션·DB 서브넷을 둔다.
- 퍼블릭 서브넷 두 곳에 Application Load Balancer(ALB)를 배치하고, HTTPS 요청을 두 대상 그룹에 분산한다. ALB 헬스 체크가 비정상 EC2를 트래픽 대상에서 제외한다.
- 서로 다른 AZ의 프라이빗 애플리케이션 서브넷에 EC2 웹 서버를 한 대씩 둔다. 시작 구성은 최소 2대이며, 수요에 따라 Auto Scaling Group으로 추가 확장을 검토한다.
- RDS Multi-AZ를 구성한다. 주 DB는 한 AZ의 프라이빗 DB 서브넷에서 애플리케이션의 SQL 읽기·쓰기를 처리하고, 다른 AZ의 대기 DB로 동기 복제한다. 장애 시 RDS가 대기 DB로 장애 조치한다.
- 보안 그룹은 인터넷 → ALB의 HTTPS, ALB → EC2의 애플리케이션 포트, EC2 → RDS의 DB 포트만 허용한다. EC2와 RDS는 인터넷에서 직접 접근할 수 없게 한다.
- 세션은 무상태 토큰 또는 외부 세션 저장소로 관리하고, 파일은 S3에 저장한다. 웹 서버 로컬 저장소에 서비스 상태를 남기지 않는다.
- ALB 4xx/5xx·응답 시간·정상 대상 수, EC2 CPU/메모리·상태, RDS CPU·연결 수·스토리지·장애 조치 이벤트를 CloudWatch 대시보드와 알림으로 운영한다.

### 3) 개선되는 Well-Architected 기둥과 증가 비용·운영 부담

- **신뢰성:** 웹 서버를 두 AZ에 분산하고 ALB 헬스 체크로 장애 난 서버를 우회한다. RDS Multi-AZ는 DB 인스턴스 또는 AZ 장애 시 자동 장애 조치를 지원한다.
- **성능 효율성:** ALB가 요청을 두 웹 서버로 분산하며, 수요가 검증되면 Auto Scaling Group으로 웹 계층을 확장할 수 있다.
- **보안:** ALB만 공개하고 EC2·RDS를 프라이빗 서브넷에 배치하며, 계층별 보안 그룹 규칙으로 통신을 최소화한다.
- **운영 우수성:** 헬스 체크, 지표·알림, 표준 배포 절차와 장애 조치 검증으로 장애 탐지와 운영 일관성이 개선된다.
- **비용 최적화의 상충:** ALB, 최소 2대의 EC2, RDS Multi-AZ의 주·대기 용량, 추가 서브넷·데이터 전송·로그·백업 비용이 늘어난다. 최소 용량도 유휴 시간에 비용을 발생시킨다.
- **운영 부담:** 로드 밸런서 대상 관리, 자동 확장 정책, 무상태 애플리케이션 전환, 보안 그룹·패치·배포·롤백, RDS 장애 조치 및 백업 복원 훈련을 운영 절차에 포함해야 한다.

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
        subgraph APPA[프라이빗 애플리케이션 서브넷 A]
          WEBA[EC2 웹 서버 A]
        end
        subgraph DBA[프라이빗 DB 서브넷 A]
          PRIMARY[(RDS 주 DB)]
        end
      end

      subgraph AZC[가용영역 ap-northeast-2c]
        subgraph PUBC[퍼블릭 서브넷 C]
          ALBC[ALB 노드 C]
        end
        subgraph APPC[프라이빗 애플리케이션 서브넷 C]
          WEBC[EC2 웹 서버 C]
        end
        subgraph DBC[프라이빗 DB 서브넷 C]
          STANDBY[(RDS 대기 DB)]
        end
      end
    end
  end

  U -->|HTTPS 요청| ALB
  ALB -->|AZ A로 요청 분산| ALBA
  ALB -->|AZ C로 요청 분산| ALBC
  ALBA -->|대상 그룹 트래픽 전달| WEBA
  ALBC -->|대상 그룹 트래픽 전달| WEBC
  WEBA -->|SQL 읽기 및 쓰기| PRIMARY
  WEBC -->|SQL 읽기 및 쓰기| PRIMARY
  PRIMARY -->|쿼리 결과 반환| WEBA
  PRIMARY -->|쿼리 결과 반환| WEBC
  PRIMARY -.->|동기 복제 전용 — 읽기 요청 없음| STANDBY
  WEBA -->|애플리케이션 응답| ALBA
  WEBC -->|애플리케이션 응답| ALBC
  ALBA -->|HTTPS 응답| U
  ALBC -->|HTTPS 응답| U
```

> RDS 대기 DB는 애플리케이션 연결 대상이 아니다. 도식에서 주 DB에서 대기 DB로 이어지는 점선은 동기 복제만 뜻하며, 대기 DB에는 읽기 요청을 보내지 않는다.

### 5) draw.io AWS 아이콘 도식 고도화 경계·구성 요소

리전(`ap-northeast-2`) → VPC → 2개 AZ(`ap-northeast-2a/2c`) → 각 AZ의 퍼블릭·프라이빗 애플리케이션·프라이빗 DB 서브넷 경계를 그리고, 사용자/인터넷, ALB, AZ별 EC2 웹 서버, RDS Multi-AZ 주/대기 DB, 보안 그룹, Auto Scaling Group, CloudWatch, 백업 및 필요 시 S3·외부 세션 저장소를 배치한다.

---

## 배포 전 확인 항목

- [ ] 피크 RPS, 주문/조회 비율, 목표 응답 시간, 허용 오류율과 데이터 보존·복구 목표를 정한다.
- [ ] 1,000명 단계에서 두 웹 서버가 서로 다른 AZ에 실제로 분산됐는지와 한 AZ 장애 시 남은 웹 서버 용량이 충분한지 확인한다.
- [ ] ALB 헬스 체크, 배포 중 연결 종료 처리, EC2 자동 복구·확장 정책을 부하 테스트한다.
- [ ] 애플리케이션 세션·파일이 특정 EC2에 종속되지 않는지 확인한다.
- [ ] RDS Multi-AZ 장애 조치 중 애플리케이션 재연결·재시도와 주문 중복 방지 처리를 검증한다.
- [ ] 대기 DB에 애플리케이션 읽기 연결이 설정되지 않았는지 점검한다.
- [ ] AWS Pricing Calculator로 서울 리전의 EC2, ALB, RDS Multi-AZ, 스토리지·백업, CloudWatch, 데이터 전송 및 선택한 세션 저장소 비용을 산정한다.
