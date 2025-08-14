

1. CSP의 Global/Regional/Zonal 서비스 개념 이해 문제: [[https://learn.microsoft.com/en-us/azure/reliability/regions-nonregional-services]]
2. PaaS DBMS의 특성 이해: [[https://learn.microsoft.com/ko-KR/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview?view=azuresql]]
3. Azure Resource Network 접근 제어 및 Private 구성 
   * [[https://learn.microsoft.com/ko-KR/azure/storage/common/storage-private-endpoints]]
   * [[https://learn.microsoft.com/ko-KR/azure/private-link/disable-private-endpoint-network-policy?tabs=network-policy-portal]]
4. 각 Azure 자원의 가용성 구성의 특징에 대한 이해
   * Availability Set [[https://learn.microsoft.com/ko-KR/azure/virtual-machines/availability-set-overview]]
   * LB : [[https://learn.microsoft.com/ko-KR/azure/reliability/reliability-load-balancer?toc=%2Fazure%2Fload-balancer%2Ftoc.json&bc=%2Fazure%2Fload-balancer%2Fbreadcrumb%2Ftoc.json]]
   * VPN Gateway: [[https://learn.microsoft.com/ko-kr/azure/vpn-gateway/vpn-gateway-about-vpngateways]]



***



* Azure Resource RBAC Policy: 관리그룹 및 구도에 계층형 구조에 따른 사용자권한 제어
  * (https://learn.microsoft.com/ko-kr/azure/role-based-access-control/scope-overview)
* Azure Storage Account(Object Storage) Tier 별 특성
  * (https://learn.microsoft.com/ko-kr/azure/storage/blobs/access-tiers-overview)
* Azure Storage Account Life Cycle Event 활용법: Event 처리를 위한 구성방법, 데이터 유지관리 등 자동화 기능에 대한 이해
  * (https://learn.microsoft.com/ko-kr/azure/storage/blobs/lifecycle-management-overview)
  * (https://learn.microsoft.com/ko-kr/azure/storage/blobs/storage-blob-event-overview)
* VNet 구성시 Inbound(LB), Outbound(NAT)구성방법과 기술구조/네트웍 흐름 이해
  * (https://learn.microsoft.com/ko-KR/azure/nat-gateway/nat-gateway-design)
* Saving Plan, Reserved Instance을 활용한 비용절감 방안 이해
  * (https://learn.microsoft.com/ko-kr/azure/cost-management-billing/savings-plan/savings-plan-compute-overview)
* Azure Storage Account  특징과 차이
  * (https://learn.microsoft.com/ko-kr/azure/storage/common/storage-introduction?toc=%2Fazure%2Fstorage%2Fblobs%2Ftoc.json&bc=%2Fazure%2Fstorage%2Fblobs%2Fbreadcrumb%2Ftoc.json)
  * (https://learn.microsoft.com/ko-kr/azure/storage/blobs/storage-feature-support-in-storage-accounts)
* VMSS 특성에 대한 이해
  * (https://learn.microsoft.com/ko-kr/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)
* DNS Resolver 구성법: AWS/Azure/Onpremise DNS동기화를 위한 구성과 필요한 Network  구성
  * (https://learn.microsoft.com/ko-kr/azure/dns/dns-private-resolver-overview)
  * (https://learn.microsoft.com/ko-kr/azure/dns/dns-private-resolver-get-started-portal)
* AKS Monitoring를 활용한 자원/Workload 모니터링 이해
  * (https://learn.microsoft.com/ko-kr/azure/azure-monitor/autoscale/autoscale-overview)
  * (https://learn.microsoft.com/ko-kr/azure/azure-monitor/platform/monitor-azure-resource)
* Azure 기반 Messaging 구성법 및 필요로 하는 Azure 서비스
  * (https://learn.microsoft.com/ko-kr/azure/messaging-services/)
* AKS Autoscale 이해: POD, Node(Node Group)
  * (https://learn.microsoft.com/ko-kr/azure/aks/cluster-autoscaler?tabs=azure-cli)
  * (https://kubernetes.io/ko/docs/tasks/run-application/horizontal-pod-autoscale/)
* AKS 설치 구성에 대한 이해: Ingress Controller, CNI, CSI (최근 업데이트 된 내용 확인 필요)
  * (https://learn.microsoft.com/ko-kr/azure/aks/learn/quick-kubernetes-deploy-terraform?pivots=development-environment-azure-cli)
  * (https://learn.microsoft.com/ko-kr/azure/aks/concepts-network-cni-overview)
  * (https://learn.microsoft.com/ko-kr/azure/aks/concepts-network-ingress)
  * (https://learn.microsoft.com/ko-kr/azure/aks/concepts-storage)
* AKS PV/PVC 사용법 및 CSI구성에 따른 Azure Files 특성 이해
* AKS Overlaynetwork 구성에 대한 이해: POD IP 할당과 특징
* Github Action의 의 기술구조 이해(Trigger Event 등)
  * (https://docs.github.com/ko/actions/reference/workflow-syntax-for-github-actions)
* CICD 기본 개념
  * (https://docs.github.com/ko/actions/how-tos/security-for-github-actions/security-guides/using-secrets-in-github-actions)
* Azure RBAC 이해: Built in Role/Role Group 활용법
* Azure Loadbalancer 이해: 가용성, 분산처리 특징과 Coverage
  * (https://learn.microsoft.com/ko-kr/azure/load-balancer/skus)
* AKS권한 관리 방식: K8S의 IAM처리 방식의 이해 Entra ID, Service Account 등 이해와 차이점
  * (https://learn.microsoft.com/ko-kr/azure/aks/enable-authentication-microsoft-entra-id)
* Container 기본 개념 및 Dockerfile 이해
* Support VM OS SKU 및 Migration 방법(제약사항)
  * (https://learn.microsoft.com/ko-KR/azure/migrate/server-migrate-overview?view=migrate-classic)
* AKS 장애 대응:Node Not Ready,POD  Pending 등 이슈 원인 파악 및 대응방법 이해
* Azure Network의 암호화 방식 단답식
* AKS의 이슈상황 원인과 대응방안 역량: POD Faile, FackOff, POD Schedule Design, Nodegroup scale in 시 고래해야할 POD Life Cycle 설정
* 용도에 따른 Azure Storage Account 선택
* RAG를 위한 저장소/DBMS Azure 서비스 선택
* Azure Function Tier 특징이해와 선택(대용량 Batch를 위한 Function Tier)
  * (https://learn.microsoft.com/ko-kr/azure/azure-functions/durable/)
* Azure Disk 관리 운영 상의 특징: 크기 조절방법 및 제약 사항, OS Reboot 필요 등
* Terraform 내용 이해
* 비용 최적화 방안: Saving Plan, RI, Size 조절, VM Schedule 방안에 대한 이해와 적용법
* PV, PVC 운영상의 특징(Azure File)
* Express Route 개념 및 SKU Tier 특징 이해
* DNS Resolver 방법 및 개념
* Istio Service Mesh 개념과 각 자원/서비스 용어와 이해
* AKS 성능 개선에 대한 이해
* Node Pool 개념 이해와 운영 방안 특징
* CICD Pipeline 구성시 Credential관리 주의 사항에 대한 이해와 방법
* Github Action의 기본구성 이해와 기본 Task명에 대한 이해
* Storage의 암호화 방식에 대한 이해
* Azure Native 보안 서비스 이해
* Azure Monitoring 서비스 활용시 비용적인 측면의 Log Data 관리 방법에 대한 이해
* Migration From VMWare VM: 제약조건, 구성법 등
* PV/PVC with Azure File 구성시 필요한 Network 설정
* Data Platform 구축시 요구사항정의와 그에 따른 Cloud특징
* 구독 할당 및 관리에 대한 이해
* Vnet Flow log 서비스 종류와 특징 이행
* AKS with GPU 구성시, 자원을 효율적으로 사용하기 위한 방안






***

GPT를 통해 출제 동향을 요약 했습니다.


아래는 시험을 준비하는 수험생 관점에서 주요 출제 동향과 Azure 관련 핵심 영역을 쉽게 정리한 내용입니다. 각 항목별로 최근 실무/시험에서 자주 출제되는 포인트, 그리고 핵심 학습 방향을 명확히 강조하였습니다.

---

## 1. **Azure 권한 관리 (RBAC, 최소 권한 원칙)**
- **출제 포인트:**  
  - RBAC의 개념: 리소스 접근제어를 역할(Reader, Contributor, Owner, Custom Role)로 관리  
  - 최소 권한 원칙: 사용자/앱에 꼭 필요한 권한만 부여하는 설계  
- **핵심:** Custom Role 구성 방법과 Scope 제한에 집중

---

## 2. **스토리지 계층화 및 보안(Blob Archive, Immutable 등)**
- **출제 포인트:**  
  - Archive 계층: 장기보관/최저비용  
  - Immutable(불변성) 설정: WORM 적용, 규제 대응에 활용
- **핵심:** 보관 정책/유형별 차이와 보안 설정

---

## 3. **AI Search 및 인덱스 (Vector, Text)**
- **출제 포인트:**  
  - Azure AI Search를 이용한 하이브리드(텍스트+벡터) 인덱싱  
  - RAG(검색 기반 생성형 AI) 시스템 구조 이해
- **핵심:** 벡터/텍스트 검색 통합 아키텍처

---

## 4. **Durable Functions, 배치 처리**
- **출제 포인트:**  
  - Durable Functions: 상태저장 워크플로우, 자동 복구 활용  
  - 거래 배치/이관 업무에 적합
- **핵심:** Orchestrator, Activity, Entity Function 구성 이해

---

## 5. **VM 및 디스크/파일 관리**
- **출제 포인트:** VM 디스크 성능, TRIM, IOPS, 불필요한 리소스 정리  
- **핵심:** 자원 최적화 및 모니터링 방법

---

## 6. **Azure Policy 및 거버넌스(명명규칙 등)**
- **출제 포인트:**  
  - 리소스 이름 규칙 강제  
  - 정책(JSON) 작성법 및 적용 Scope  
- **핵심:** 조건문(like, match 등) 활용 정책 지정법

---

## 7. **비용 최적화 및 실제 절감 실무**
- **출제 포인트:**  
  - RI/SP(예약/절약), VM 최적화, 예약 인스턴스  
  - 미사용 자원 자동 정리(태그/정책)
- **핵심:** Azure Advisor 활용 및 실제 절감 사례

---

## 8. **네트워크/온프레미스 연동(ExpressRoute, Private DNS)**
- **출제 포인트:**  
  - ExpressRoute 및 Hybrid DNS(Private DNS Resolver 등)  
  - NSG, GW, Route Table, DNS 연동 구조
- **핵심:** 온프레미스-클라우드 연계 구성 및 PEER, Endpoint 개념

---

## 9. **Service Mesh 및 AKS(확장, 네트워크, 관리)**
- **출제 포인트:**  
  - Istio Mesh 구조, Service Entry, Sidecar, egress Gateway 이슈  
  - AKS 확장(Auto-scaler, Kured, GPU노드), StorageClass
- **핵심:** 실무 구성/트러블슈팅 포인트

---

## 10. **IaC/CI/CD/DevOps & 보안**
- **출제 포인트:**  
  - Terraform, Bicep, ARM, GitHub Actions 핵심 구조 및 선호 용도  
  - 최소 권한, Secret, 보안 파이프라인 설계
- **핵심:** 선언적 인프라 배포법/Genre, CI/CD 보안 강화

---

## 11. **데이터 마이그레이션, 인프라 보안, 로깅/모니터링**
- **출제 포인트:**  
  - 온프레미스→클라우드 데이터 마이그레이션(DataBox 등)  
  - pgcrypto 등 DB 암복호화와 통신/저장소 보안 적용  
  - AMA/Log Analytics/보안 로그 롤링
- **핵심:** 실제 전환 시 현업 이슈와 보안 통합

---

## 12. **클라우드 보안, 인증/컴플라이언스**
- **출제 포인트:**  
  - 금융/공공 클라우드 보안, ISMS-P, 내부정보 분리  
  - Entra ID(AD) 로그, Defender/Key Vault, Policy 활용
- **핵심:** 실무 보안 설계 운용, 규제 준수 항목

---

## 13. **추가 출제 동향 및 실전 대비**
- 다양한 유형의 Azure 리소스 관리(할당량, VMSS 전환, 스케일 아웃 등)
- 멀티AZ, HPA, 리소스 Provider, 네트워크 CNI 테스트
- 중앙 관제(모니터링, 트래픽 분석 등)

---

# 📚 **시험/실무 대비 추천 학습 로드맵**
- **기본:** Azure Core 서비스(컴퓨트/네트워크/스토리지/DB/보안)  
- **관리/거버넌스:** RBAC, Policy, DevOps, IaC
- **보안:** Key Vault, 암호화, 액세스 로그, 규제준수
- **운영/자동화:** 모니터링, 비용/자원/네트워크 최적화 및 자동화
- **실전:** 마이그레이션, 하이브리드 클라우드, 실무 trouble-shooting

---

# 📝 **요약**
출제는 실무 적용 및 아키텍처 설계 중심, 보안·비용·운영 최적화 및 자동화 영역에서 비중 높음  
기초 이론(서비스별 역할)+ 실제 적용법(정책/보안/자동화/모니터링/비용관리) 위주로 학습 권장

필수 용어/구성요소(Table 등), 최신 운영 트렌드, 정책 승인/컴플라이언스는 반드시 반복 숙지!

---

**단계별 실습(Portal, CLI, IaC 활용) 해보는 것이 이해도/점수 향상에 매우 효과적입니다.**  
궁금한 영역별 예상문제/최신 출제경향 별도 문의도 가능합니다!



