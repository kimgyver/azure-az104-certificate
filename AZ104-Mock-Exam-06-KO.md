# AZ-104 Microsoft Azure Administrator Associate — 모의시험 6 (한국어)

원문: Attempt 1 / Results (세트 6)  
형식: 각 문제 바로 아래에 **정답·해설**.

---

### 문제 1
예산이 임계값을 넘으면 Logic App을 호출. Action group을 붙일 수 있는 예산 범위는?

- A. MG, 구독, RG
- B. MG만
- C. Billing account / billing profile만
- D. 구독과 RG만

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Budget action group = **구독·RG만** (MG는 예산은 되나 AG 연동 없음).

---

### 문제 2
VNet에 배포된 ACI 아웃바운드 인터넷. 구성은?

- A. Subnet에 service endpoint
- B. ACI 앞 Load Balancer
- C. Subnet에 NAT gateway
- D. Container group에 공인 IP

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** VNet ACI 아웃바운드 = **NAT gateway** (+공인 IP). VNet ACI는 공인 IP 미지원.

---

### 문제 3
부서 Sales/Marketing/Finance. 처리 시간 최적화 동적 규칙은?

- A. `user.department -match "Sales|Marketing|Finance"`
- B. `user.department -contains "Sales, Marketing, Finance"`
- C. `(eq Sales) -or (eq Marketing) -or (eq Finance)`
- D. `user.department -in ["Sales", "Marketing", "Finance"]`

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** `-in [...]`가 `-or`/`-match`보다 효율적.

---

### 문제 4
새 구독이 루트 대신 Onboarding MG에 자동 배치되게 하려면?

- A. 각 구독의 parent MG 속성
- B. Policy로 구독 이동
- C. Onboarding MG에서 default collection
- D. 루트 MG 설정에서 default management group

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 루트 MG **default management group** = Onboarding.

---

### 문제 5
Azure Files **Vault-Standard** 복구 지점. 지원 복원은?

- A. Full share → alternate location만
- B. Item-level → original location
- C. Full + item-level 어디든
- D. Full share → original location

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Vault-Standard = **전체 공유 → 대체 위치만** (OLR·파일 단위 불가).

---

### 문제 6
구독 Contributor인 User1이 다른 사용자에게 VM Contributor 할당 가능?

- A. 예 — MG 상속
- B. 예 — Contributor가 전부 관리
- C. 아니요 — Contributor NotActions에 Authorization/*/Write
- D. 아니요 — VM Contributor가 특권 역할이라서

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **Contributor** = 리소스 관리 가능, 역할 할당(Authorization write) 불가. NotActions에 `Microsoft.Authorization/*/Write` → 역할 할당 불가.

---

### 문제 7
태그 Policy, 태그 미지원 리소스는 평가하지 않음. mode는?

- A. Microsoft.Storage
- B. Indexed
- C. Enabled
- D. All

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **Indexed** = 태그/위치 지원 유형만 평가.

---

### 문제 8
Premium SSD OS/데이터 디스크 **기본** host caching은?

- A. OS None / Data ReadWrite
- B. OS ReadOnly / Data None
- C. OS ReadWrite / Data ReadOnly
- D. OS ReadWrite / Data ReadWrite

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 기본: OS **ReadWrite**, Premium 데이터 **ReadOnly**.

---

### 문제 9
ACI: C1 요청 1CPU/2GB, C2 요청 2CPU/4GB, limit 미설정. C1 최대 사용량은?

- A. 3 CPU / 6 GB
- B. 2 CPU / 4 GB
- C. 1 CPU / 2 GB
- D. 지역 상한까지 무제한

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** limit 없으면 max = request → C1은 **1/2GB**.

---

### 문제 10
HA + VM 간 저지연, 데이터센터급 장애 보호는 불필요. 옵션은?

- A. Availability zones
- B. Availability set
- C. 가용성 설정 없는 지역 배포
- D. Proximity placement group만 (AS 없음)

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Availability set — (저지연·랙/유지보수 HA, AZ급 DC 보호는 아님).

---

### 문제 11
`/images/*`가 DefaultPool로만 감. ImagesRule이 **basic**. 해결은?

- A. ImageServerPool용 basic 규칙 추가
- B. ImageServerPool health probe 수정
- C. Listener를 multi-site로
- D. ImagesRule을 **path-based**로 변경

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Basic → **Path-based**로 변경.

---

### 문제 12
SQL LTR: 매월 첫 백업 12개월, 연간 백업 5년(20주차). PowerShell은?

- A. `Set-AzSqlDatabaseBackupShortTermRetentionPolicy -MonthlyRetention P12M -YearlyRetention P5Y -WeekOfYear 20`
- B. `Set-AzSqlDatabaseBackupLongTermRetentionPolicy ... -DayOfYear 140`
- C. `...LongTerm... -MonthlyRetention 12 -YearlyRetention 5 -WeekOfYear 20`
- D. `Set-AzSqlDatabaseBackupLongTermRetentionPolicy -MonthlyRetention P12M -YearlyRetention P5Y -WeekOfYear 20`

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** `Set-AzSqlDatabaseBackupLongTermRetentionPolicy` + ISO `P12M`/`P5Y` + `WeekOfYear 20`.

---

### 문제 13
8 VM HA 웹앱. 지역 내 DC 장애 최대 보호 + SLA 99.99%. 구성은?

- A. AS + proximity placement
- B. AS FD3 UD20
- C. Availability Zones **최소 2개**
- D. 단일 AZ + 여러 FD

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 99.99% = **AZ ≥2**.

---

### 문제 14
Workspace1 로그 쿼리만, access key/설정 변경 불가. 역할은?

- A. Reader
- B. Log Analytics Reader
- C. Monitoring Reader
- D. Log Analytics Contributor

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Log Analytics Reader — (쿼리 가능, shared keys는 NotActions로 제외).

---

### 문제 15
커스텀 도메인 TLS. 같은 IP에 여러 인증서, 비용 최소. 바인딩은?

- A. App Service Managed Certificate
- B. SNI SSL
- C. Key Vault certificate
- D. IP based SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** SNI SSL — (같은 IP·다인증서·추가 비용 적음). IP SSL은 전용 IP·추가 비용.

---

### 문제 16
루트 MG 이미 있음. 구독 제외, 루트 아래 추가 MG 레벨 최대는?

- A. 4
- B. 8
- C. 10
- D. 6

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 루트·구독 제외 MG 깊이 **6**.

---

### 문제 17
Blob 데이터 읽기(계정 설정 관리 아님). 역할 정의 속성은?

- A. DataActions
- B. Actions
- C. NotDataActions
- D. NotActions

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** **DataActions** = 데이터 평면(블로브 읽기 등). Actions는 제어 평면.

---

### 문제 18
AKS에 Windows user node pool 추가. 클러스터 선행 조건은?

- A. Premium SSD storage class
- B. Kubernetes ≤1.16
- C. Standard SKU load balancer
- D. AZ 최소 3개

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 다중 node pool = **Standard LB** (Basic LB 불가). Windows는 Azure CNI 등도 필요하나 선택지는 Standard LB.

---

### 문제 19
Entra 대량 사용자 생성 CSV **필수** 열은?

- A. Name, UPN, Email
- B. UPN, Initial password, Usage location, Department
- C. Name, UPN, Initial password, Block sign in
- D. Name, First/Last name, UPN

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** Name, UPN, Initial password, Block sign in.

---

### 문제 20
서브넷 위임 제한으로 맞는 것은?

- A. 위임 서브넷에 PE 배포 불가
- B. SE 사용 불가
- C. NSG 연결 불가
- D. UDR 적용 불가

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 위임 서브넷에 **PE 불가**.

---

### 문제 21
같은 SA에 Entra DS 인증 켜진 상태에서 on-prem AD DS로 바꾸려면 **먼저**?

- A. Entra DS ↔ AD DS forest trust
- B. AD DS용 새 파일 공유
- C. Entra DS 인증 **비활성**
- D. AllowMultipleIdentitySources 플래그

**도메인:** Implement and manage storage

**정답:** C

**해설:** SA당 identity source **하나** → 기존 Entra DS **먼저 끄기**.

---

### 문제 22
아웃바운드 인터넷(포트 80): NIC NSG1 + Subnet NSG-Subnet1. 평가 순서는?

- A. NSG-Subnet1만
- B. NSG-Subnet1 → NSG1
- C. NSG1만
- D. NSG1 → NSG-Subnet1

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Outbound: **NIC NSG → Subnet NSG**.

---

### 문제 23
역할 할당 3500개. 100명 그룹에 VM Contributor. 결과는?

- A. 그룹에 RBAC 불가 → 실패
- B. 4000 한도 초과 → 실패
- C. 할당 1개, 총 3501
- D. 할당 100개, 총 3600

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 그룹 1할당 → **3501**.

---

### 문제 24
App Service Key Vault 참조(버전 미지정). 시크릿 회전 후 자동 반영 최대 시간은?

- A. 5분
- B. 24시간
- C. 1시간
- D. 즉시

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Key Vault 참조 캐시 최대 **24시간** (버전 미지정 시 최신).

---

### 문제 25
조건부 스토리지 배포. 배포 시 blob endpoint, 아니면 `''`. output 구문은?

- A. `if(deployStorage) storageAccount... else ''`
- B. `storageAccount... ?? ''`
- C. `deployStorage ? storageAccount.properties.primaryEndpoints.blob : ''`
- D. `deployStorage && storageAccount...`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 삼항: `condition ? value : ''`.

---

### 문제 26
Workbook에서 VM 목록·location·tags. 데이터 소스는?

- A. Azure Monitor Metrics
- B. Azure Monitor Logs
- C. Azure Resource Graph
- D. Custom Endpoint

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** Azure Resource Graph

---

### 문제 27
모듈 `storageModule`의 `storageEndpoint`를 변수에. 구문은?

- A. `outputs.storageModule.storageEndpoint`
- B. `storageModule.outputs.storageEndpoint`
- C. `storageModule.storageEndpoint`
- D. `reference(storageModule).storageEndpoint`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** `storageModule.outputs.storageEndpoint`.

---

### 문제 28
ASG-Web에 Subnet1의 VM1 NIC. Subnet2의 VM2 NIC 추가 조건은?

- A. 같은 서브넷
- B. ASG와 같은 RG
- C. NIC에 NSG 필수
- D. VM1과 **같은 VNet**

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** ASG = **같은 VNet**.

---

### 문제 29
CI/CD가 ACR push+pull, 최소 권한. SP 역할은?

- A. AcrPush
- B. Owner
- C. AcrPull
- D. Contributor

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** **AcrPush** = push+pull, 관리/삭제 권한 없음.

---

### 문제 30
File Sync + cloud tiering. C: 시스템 NTFS, D: NTFS, E: ReFS. 가능 볼륨은?

- A. D와 E
- B. 세 볼륨 모두
- C. D만
- D. C와 D

**도메인:** Implement and manage storage

**정답:** C

**해설:** Cloud tiering = **비시스템 NTFS만** → D. ReFS·시스템 볼륨 제외.

---

### 문제 31
VPN BGP. 특정 서브넷 VM이 on-prem BGP 경로를 배우지 않게. Route table에서?

- A. Virtual network gateway route propagation = Disabled
- B. on-prem 접두사마다 UDR next hop None
- C. VPN gateway에서 BGP 끄기
- D. 서브넷에서 route table 제거

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Route table의 **VNet gateway route propagation = Disabled**.

---

### 문제 32
서드파티에 container1 읽기, 시간 제한, 보안·최소 권한. SAS 유형은?

- A. User delegation SAS
- B. Service SAS + stored access policy
- C. Service SAS
- D. Account SAS

**도메인:** Implement and manage storage

**정답:** A

**해설:** User delegation SAS

---

### 문제 33
GPv1 storage1, GPv2 storage2. PE 가능한 계정은?

- A. 둘 다 불가
- B. storage1만
- C. 둘 다
- D. storage2만

**도메인:** Implement and manage storage

**정답:** D

**해설:** PE = **GPv2만** → storage2.

---

### 문제 34
Lifecycle: 30일 후 cool, archive, delete 전부 조건 충족. 적용되는 동작은?

- A. tierToCool
- B. tierToArchive
- C. 세 동작 순차
- D. delete

**도메인:** Implement and manage storage

**정답:** D

**해설:** 동시 충족 시 **가장 저렴한 동작 = delete**.

---

### 문제 35
AppGW: `/images/*`→ImagePool, `/video/*`→VideoPool. 구성은?

- A. path-based rule + URL path map
- B. basic + 다중 백엔드
- C. rewrite rule set
- D. multi-site listeners (다른 포트)

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Path-based + URL path map.

---

### 문제 36
Firewall threat intelligence 기본(Alert only) → 경고+차단. 할 일은?

- A. TI allowlist에 악성 IP 추가
- B. IDPS Alert and Deny
- C. TI 모드를 **Alert and deny**
- D. 수동 network deny 규칙

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** TI 모드 **Alert and deny** (기본은 Alert only).

---

### 문제 37
RG1에 SA·VNet 있음. ARM이 VM만 정의, **Complete** 모드. 결과는?

- A. SA·VNet 유지, VM 생성
- B. 템플릿에 전부 없어 배포 실패
- C. SA·VNet **삭제**, VM 생성
- D. SA·VNet이 기본값으로 갱신

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** **Complete** 모드 = 템플릿에 없는 RG 리소스 **삭제**, 정의된 VM만 생성/갱신.

---

### 문제 38
미접근 30일 → cool, 접근 시 다시 hot. Policy 전에 켤 것은?

- A. Blob soft delete
- B. Blob versioning
- C. Access time tracking
- D. Hierarchical namespace

**도메인:** Implement and manage storage

**정답:** C

**해설:** access time tracking**.

---

### 문제 39
MG 계층 최대 깊이(루트·구독 제외)는?

- A. 4
- B. 10
- C. 8
- D. 6

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** (16과 동일) **6 levels**.

---

### 문제 40
App Service → Key Vault 참조(RBAC). MI에 최소 권한 역할은?

- A. Key Vault Secrets User
- B. Key Vault Administrator
- C. Key Vault Reader
- D. Key Vault Contributor

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** Key Vault Secrets User — (시크릿 Get). Reader는 값 못 읽음.

---

### 문제 41
RG1에 CanNotDelete. VM들에 미치는 영향은?

- A. 수정·시작 불가
- B. VM마다 개별 잠금 필요
- C. 잠금 상속 → **삭제 불가**
- D. RG만 잠기고 VM은 삭제 가능

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** CanNotDelete **상속** → VM 삭제 불가 (수정·시작은 가능).

---

### 문제 42
Entra DS 인증 파일 공유. 읽기·쓰기·삭제, ACL 변경 불가. 역할은?

- A. SMB Share Elevated Contributor
- B. SMB Share Reader
- C. Storage Account Contributor
- D. SMB Share Contributor

**도메인:** Implement and manage storage

**정답:** D

**해설:** SMB Share Contributor (Elevated는 ACL까지).

---

### 문제 43
Graph PowerShell로 사용자 생성·속성 업데이트. Connect-MgGraph 스코프는?

- A. User.ReadBasic.All
- B. Group.ReadWrite.All
- C. User.Read.All
- D. User.ReadWrite.All

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** User.ReadWrite.All

---

### 문제 44
구독 리소스 전부 관리, 역할 할당은 불가. 역할은?

- A. Owner
- B. User Access Administrator
- C. Reader
- D. Contributor

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Contributor

---

### 문제 45
Listener 80. `/images/*`·`/video/*`·기본 풀. 규칙 유형은?

- A. Basic + 다중 listener
- B. Path-based routing
- C. Basic 규칙 3개
- D. Basic + URL rewrite

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** Path-based routing

---

### 문제 46
Cool → Cold 이동 시 조기 삭제 요금 없이. Cool 최소 보관일은?

- A. 30일
- B. 180일
- C. 60일
- D. 90일

**도메인:** Implement and manage storage

**정답:** A

**해설:** Cool 최소 **30일** (Cold 90, Archive 180).

---

### 문제 47
Blob PE + Private DNS Zone 생성됨. VNet VM이 private IP로 해석 안 됨. 원인은?

- A. Storage firewall
- B. PE가 다른 지역
- C. Versioning 미사용
- D. Private DNS Zone이 VNet1에 **링크 안 됨**

**도메인:** Implement and manage storage

**정답:** D

**해설:** Private DNS Zone **VNet link** 필요.

---

### 문제 48
공유 Workbook 편집·저장. Monitoring Reader에 추가로?

- A. Monitoring Contributor
- B. Workbook Contributor
- C. Reader
- D. Log Analytics Reader

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Workbook Contributor — (최소 권한).

---

### 문제 49
VM Insights 성능 데이터 저장 위치는?

- A. Event Hubs
- B. Storage blob
- C. Azure Monitor Metrics (Guest)
- D. Log Analytics `InsightsMetrics`

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Log Analytics **InsightsMetrics**.

---

### 문제 50
VNet 안 nslookup → privatelink + private IP. **인터넷**에서 같은 FQDN 조회 결과는?

- A. NXDOMAIN
- B. private IP 10.0.0.5
- C. storage1 **공인 IP**
- D. privatelink FQDN + 10.0.0.5

**도메인:** Implement and manage storage

**정답:** C

**해설:** 인터넷 = **공인 IP**. privatelink는 링크된 VNet에서만.

---

### 문제 51
SSPR+MFA Combined registration, SSPR 전원·방법 2개. 첫 로그인 경험은?

- A. MFA 먼저, 24시간 후 SSPR
- B. SSPR만 먼저
- C. **한 번 등록으로 MFA·SSPR 둘 다**
- D. MFA·SSPR 별도 마법사

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** Combined registration = **한 번 등록**.

---

### 문제 52
Firewall DNAT + Network + Application. HTTPS 처리 순서는?

- A. 우선순위 숫자만
- B. Network → Application → DNAT
- C. Application → DNAT → Network
- D. DNAT → Network → Application

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** DNAT → Network → Application.

---

### 문제 53
Blob soft delete 30일, versioning 없음. 삭제된 file1.txt 복구는?

- A. Undelete Blob
- B. Container soft delete
- C. 이전 버전 Promote
- D. Archive → Hot 복사

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Undelete Blob — (versioning 없을 때).

---

### 문제 54
같은 NTFS 볼륨에 File Sync 엔드포인트 3개, free space 15%/20%/30%. 유효 정책은?

- A. 30%
- B. 엔드포인트별 독립
- C. 15%
- D. 평균 약 21.67%

**도메인:** Implement and manage storage

**정답:** A

**해설:** 같은 볼륨 = **최대 %**가 유효 → 30%.

---

### 문제 55
Bastion 커스텀 포트(3389/22 외). 최소 SKU는?

- A. Standard
- B. Premium
- C. Developer
- D. Basic

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 커스텀 포트는 최소 **Standard** SKU.

---

### 문제 56
Azure Files 백업이 갑자기 실패. SA·공유는 존재. 가장 유력한 원인은?

- A. Access tier 변경
- B. 파일 공유 스냅샷 **200개** 한도
- C. RSV RG 이동
- D. Soft delete 비활성

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Azure Files 스냅샷 **200** 한도.

---

### 문제 57
메인 ARM에서 URL linked template 호출. 리소스 유형은?

- A. Microsoft.Resources/links
- B. Microsoft.Resources/deployments
- C. Microsoft.Web/serverfarms
- D. Microsoft.Resources/templateSpecs

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Microsoft — (+ templateLink).

---

### 문제 58
Entra Free. 부서 기반 자동 멤버십 그룹. **먼저**?

- A. Assigned security group
- B. Groups Administrator
- C. Entra Connect 동기화
- D. P1 또는 P2로 업그레이드

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Dynamic group → **P1/P2**.

---

### 문제 59
staging에 프로덕션 트래픽 15%. CLI는?

- A. `az webapp deployment slot swap ...`
- B. `az webapp config set ... trafficPercentage`
- C. `az webapp traffic-routing set --distribution staging=15 ...`
- D. `az webapp deployment slot auto-swap ...`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `az webapp traffic-routing set --distribution staging=15`.

---

### 문제 60
공용 DNS apex(contoso.com) → Traffic Manager. CNAME 오류. 해결은?

- A. Apex의 NS/SOA 삭제 후 CNAME
- B. Apex에 MX → TM
- C. Apex에 **alias A** → Traffic Manager
- D. www CNAME + URL redirect

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** Apex에 CNAME 불가 → **alias A** → Traffic Manager.

---

*모의시험 6 한글 정리.*

---

*모의시험 6 한글 정리.*
