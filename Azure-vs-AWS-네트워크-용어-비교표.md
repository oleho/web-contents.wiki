개념/기능 | Azure 용어 | AWS 용어 | 설명
-- | -- | -- | --
가상 네트워크 | Virtual Network (VNet) | VPC (Virtual Private Cloud) | 가상 네트워크 영역, 서브넷 포함
서브넷 | Subnet | Subnet | IP 범위를 가진 네트워크 구획
IP 주소 | Public IP / Private IP | Elastic IP / Private IP | 고정/동적 IP
네트워크 보안 | Network Security Group (NSG) | Security Group | 인스턴스/서브넷 방화벽 역할
라우팅 | Route Table | Route Table | 트래픽 경로 정의
NAT | NAT Gateway | NAT Gateway | 사설 IP → 공인 IP 변환
VPN | Virtual Network Gateway / VPN Gateway | VPN Gateway / Site-to-Site VPN | 온프레미스 연결
ExpressRoute / 전용회선 | ExpressRoute | Direct Connect | 전용선 연결, 공용 인터넷 우회
로드 밸런서 (L4) | Azure Load Balancer | Network Load Balancer (NLB) | TCP/UDP 기반 부하 분산
애플리케이션 로드 밸런서 (L7) | Azure Application Gateway | Application Load Balancer (ALB) | HTTP/HTTPS 레벨 부하 분산
글로벌 트래픽 | Azure Front Door | Global Accelerator / CloudFront | 전세계 사용자 대상 트래픽 최적화
DNS | Azure DNS | Route 53 | 도메인 네임 서비스
CDN | Azure CDN | CloudFront | 정적 콘텐츠 글로벌 캐싱
방화벽 | Azure Firewall | AWS Network Firewall | 네트워크 레벨 방화벽
DDoS 보호 | Azure DDoS Protection | AWS Shield | DDoS 공격 대응
