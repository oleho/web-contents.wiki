# 1. 기본개념
용어 | 설명
-- | --
Tenant (테넌트) | Azure AD(Entra ID) 기반의 조직 단위. 회사/기관 단위로 고유한 디렉터리를 가짐.
Subscription (구독) | Azure 서비스 사용을 위한 과금 단위. 여러 개의 구독을 가질 수 있고, 비용/리소스 관리 목적에 따라 분리 가능.
Resource (리소스) | Azure에서 생성되는 개별 서비스 인스턴스 (예: VM 1대, Storage 계정 1개).
Resource Group (리소스 그룹) | 관련된 리소스들을 묶어 관리하는 컨테이너. 삭제하면 그룹 안의 모든 리소스도 삭제됨.
Region (지역/리전) | 데이터 센터의 물리적 위치 (예: Korea Central, East US).
Availability Zone (AZ) | 한 리전 내의 물리적으로 분리된 데이터 센터 영역. 고가용성 아키텍처에 사용.
Management Group (관리 그룹) | 여러 구독을 묶어 정책(Policy), RBAC 권한, 거버넌스 규칙을 적용할 수 있는 계층. 트리 구조로 조직 단위 관리 가능.

Tenant → Management Group → Subscription → Resource Group → Resource

* Tenant (테넌트) : Azure AD(현재는 Entra ID)에서 조직 단위. 회사 전체의 보안 경계선.
* Subscription (구독) : 비용 청구 단위. 리소스를 배치하는 ‘그릇’.
* Resource Group (리소스 그룹) : 동일한 수명주기를 가진 리소스를 모아놓는 논리적 컨테이너.
* Region (리전) : Azure 데이터센터가 있는 물리적 지역 (예: Korea Central, East US).
* Availability Zone (AZ) : 동일 리전 내의 물리적으로 분리된 데이터센터 단위. 고가용성 설계에 사용.
* Resource (리소스) : 실제 배포되는 개별 서비스 인스턴스 (VM, DB, 스토리지 등).



# 2. 컴퓨팅 서비
서비스명 | 설명
-- | --
Azure Virtual Machine (VM) | IaaS. 가상 서버(윈도우/리눅스)를 배포.
Azure App Service | PaaS. 웹 앱/모바일 백엔드/API 호스팅 서비스.
Azure Functions | 이벤트 기반 서버리스 컴퓨팅 (코드 단위 실행).
Azure Kubernetes Service (AKS) | 관리형 Kubernetes 클러스터 서비스.
Azure Virtual Desktop (AVD) | 클라우드 기반 원격 데스크톱 환경 제공.

* Virtual Machine (VM) : Azure의 가상 서버.
* VM Scale Set (VMSS) : 동일한 VM을 자동 확장/축소하는 그룹.
* App Service : 웹앱/모바일앱/REST API 등을 실행하는 PaaS 환경.
* Azure Functions : 이벤트 기반 서버리스 코드 실행 서비스.
* Container Instances (ACI) : 서버 관리 없이 컨테이너 단일 실행.
* Azure Kubernetes Service (AKS) : 매니지드 쿠버네티스 클러스터.


# 3. 네트워크 서비스
서비스명 | 설명
-- | --
Virtual Network (VNet) | 클라우드 내의 네트워크 영역 (온프레미스의 VLAN과 유사).
Subnet | VNet을 세분화한 네트워크 구역.
Network Security Group (NSG) | 서브넷/VM 단위 트래픽 제어 방화벽 규칙.
Azure Load Balancer | L4 기반 로드밸런서.
Application Gateway | L7 기반 로드밸런서 (WAF 포함 가능).
Azure Firewall | 관리형 네트워크 방화벽 서비스.
ExpressRoute | 온프레미스 ↔ Azure 전용 회선 연결.
VPN Gateway | IPsec VPN을 통한 온프레미스 ↔ Azure 연결.

* Virtual Network (VNet) : Azure 내부 네트워크.
* Subnet : VNet을 세분화한 네트워크 범위.
* Network Security Group (NSG) : VNet 내 인/아웃바운드 트래픽 제어 방화벽.
* Application Gateway : L7 로드 밸런서, WAF(Web Application Firewall) 포함 가능.
* Load Balancer : L4 로드밸런싱 (TCP/UDP).
* VPN Gateway : 온프레미스 ↔ Azure 간 VPN 연결.
* ExpressRoute : 전용 회선 연결.
* Front Door : 글로벌 애플리케이션 가속 및 보안 (CDN + WAF 역할).
* Traffic Manager : DNS 기반 트래픽 라우팅.


# 4. 스토리지 서비스
서비스명 | 설명
-- | --
Azure Storage Account | 스토리지 리소스의 상위 컨테이너.
Blob Storage | 대용량 비정형 데이터 저장 (이미지, 동영상, 로그 등).
File Storage | SMB 프로토콜 기반 파일 공유.
Table Storage | NoSQL 키-값 스토리지.
Queue Storage | 메시징 서비스.
Disk Storage | VM용 디스크 (OS/데이터 디스크).

* Blob Storage : 비정형 데이터(이미지, 로그, 백업 등) 저장소.
* File Storage : SMB/NFS 기반 네트워크 파일 공유.
* Queue Storage : 메시지 큐 서비스.
* Table Storage : NoSQL Key-Value 저장소.
* Disk Storage : VM에 연결하는 관리형 디스크.


# 5. 데이터베이스 서비스
서비스명 | 설명
-- | --
Azure SQL Database | PaaS SQL Server. 관리형 DB.
Azure Database for MySQL/PostgreSQL/MariaDB | 오픈소스 DB 관리형 서비스.
Cosmos DB | 글로벌 분산형 NoSQL DB.
Azure Synapse Analytics | 대규모 데이터 분석 플랫폼 (DWH).
Azure Cache for Redis | 인메모리 캐싱 서비스.

* Azure SQL Database : 매니지드 SQL Server.
* Azure Database for MySQL/PostgreSQL : 매니지드 MySQL/Postgres.
* Cosmos DB : 글로벌 분산 NoSQL DB (다중 모델 지원).
* Synapse Analytics : 대규모 데이터 웨어하우스 및 분석.
* Databricks : 빅데이터/AI 분석 플랫폼.


# 6. 보안/계정 관리
서비스명 | 설명
-- | --
Microsoft Entra ID (구 Azure AD) | 사용자 인증/SSO/권한 관리 디렉터리.
Role-Based Access Control (RBAC) | 리소스 접근 권한 제어.
Key Vault | 암호화 키, 비밀값, 인증서 저장.
Defender for Cloud | 보안 상태 모니터링 및 위협 탐지.

* Azure Active Directory (Entra ID) : ID 및 액세스 관리.
* Key Vault : 암호/인증서/비밀값 저장소.
* Security Center (Defender for Cloud) : 보안 모니터링 및 권장사항.
* Azure Policy : 리소스 배포 규칙/표준 강제.
* Azure Monitor : 로그, 메트릭 모니터링.
* Log Analytics : 로그 데이터 분석.
* Application Insights : 애플리케이션 성능 모니터링.


# 7. 모니터링/운영
서비스명 | 설명
-- | --
Azure Monitor | 모니터링 플랫폼 (Metrics, Logs 수집).
Log Analytics Workspace | 로그 저장/분석 공간 (KQL 기반).
Application Insights | 애플리케이션 모니터링.
Azure Advisor | 비용, 보안, 성능 최적화 권장사항 제공.


# 8. 관리/자동화
서비스명 | 설명
-- | --
ARM (Azure Resource Manager) | 리소스 배포 및 관리 API.
Azure Policy | 규정 준수 및 거버넌스 제어.
Azure Automation | 런북/자동화 스크립트 실행.
Bicep / ARM Template | 인프라를 코드(IaC)로 정의하는 템플릿 언어.

* Azure DevOps : CI/CD, 리포지토리, 보드, 파이프라인 제공.
* GitHub Actions : GitHub 기반 CI/CD.
* ARM Template / Bicep : 인프라 자동 배포 템플릿.
* Azure Automation : 런북/작업 자동화.

# 