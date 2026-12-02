# AZ-104 Microsoft Azure Administrator Associate — 모의시험 4 (한국어)

원문: Attempt 1 / Results (세트 4)  
형식: 각 문제 바로 아래에 **정답·해설**.

---

### 문제 1
Windows VM에 Custom Script Extension을 PowerShell로 배포할 때, 확장이 **Microsoft** 출처임을 나타내는 매개 변수는?

- A. ExtensionType
- B. TypeHandlerVersion
- C. Publisher
- D. ExtensionName

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Publisher — (`Microsoft.Compute` 등). Type은 확장 종류, Version은 버전.

---

### 문제 2
ASR 복구 계획에서 SQL → App → Web 순으로 시작하려면?

- A. 그룹 3개(각 VM 하나씩)
- B. VM마다 수동 작업
- C. 단일 그룹에 3대
- D. SQL 한 그룹, App+Web 한 그룹

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** 시작 그룹 순서: Group1→2→3. 티어별 그룹 분리.

---

### 문제 3
SSPR와 MFA 인증 방법을 **한 번의 등록**으로 하려면?

- A. Authentication Policy Administrator 역할
- B. Combined security information registration
- C. Require users to register when signing in
- D. SSPR All users 사용

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** Combined security information registration = MFA+SSPR 통합 등록.

---

### 문제 4
정책 예외: 리스크 수용으로 일시 비준수를 인정하되 준수 보고에 추적. Exemption category는?

- A. Excluded
- B. Mitigated
- C. Disabled
- D. Waiver

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** **Waiver** = 일시적 리스크 수용. Mitigated = 다른 방법으로 의도 충족.

---

### 문제 5
역할 할당 한도: 구독 / 관리 그룹 각각 최대는?

- A. 구독 4000, MG 500
- B. 구독 무제한, MG 500
- C. 구독 2000, MG 500
- D. 구독 4000, MG 4000

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 구독 **4000**, MG **500** (Eligible 등은 한도에 안 잡히는 경우 있음).

---

### 문제 6
LB HTTP 프로브가 전부 unhealthy. 앱은 직접 IP로 접속 가능. NSG가 허용해야 할 프로브 IP는?

- A. 169.254.169.254
- B. LB 프론트엔드 IP
- C. 168.63.129.16
- D. 10.0.0.1

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 프로브 원본 **168.63.129.16**.

---

### 문제 7
Premium SSD P15(256 GiB)를 VM 실행 중 P20으로 올리려면?

- A. 디스크 분리 → P20 → 다시 연결
- B. 512 GiB로 크기 조정
- C. VM 할당 해제 후 변경
- D. VM 할당 해제 없이 성능 계층만 P20으로 변경

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Premium SSD 성능 계층은 **가동 중·분리 없이** 변경 가능.

---

### 문제 8
여러 사용자 지정 도메인이 **같은 IP**를 쓰는 TLS 바인딩은?

- A. Mutual TLS
- B. SNI SSL
- C. Client Certificate
- D. IP based SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **SNI SSL** = 같은 IP에 여러 인증서. IP SSL은 전용 IP·1인증서.

---

### 문제 9
구독 Contributor 역할 보유자가 예산 알림을 **자동**으로 받게 하려면?

- A. Azure Policy 할당
- B. 예산 알림의 Contact Roles
- C. Entra 보안 그룹
- D. Contact Emails + 배포 목록

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 예산 **Contact Roles** (예: Contributor).

---

### 문제 10
Root > Production > Finance. Production MG에 East US deny 정책. Finance에 넣은 새 구독은?

- A. Production의 deny 정책을 상속
- B. 수동 구성 전까지 정책 없음
- C. 구독 소유자가 상속 정책을 재정의 가능
- D. Finance MG 정책만 상속

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** MG 정책은 하위 구독에 **자동 상속**, 구독 소유자가 쉽게 무시 못 함.

---

### 문제 11
ExpressRoute BGP와 같은 접두사의 UDR이 있을 때 Azure가 쓰는 경로는?

- A. User-defined route
- B. 먼저 만든 경로
- C. ExpressRoute BGP 경로
- D. metric이 낮은 경로

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 같은 접두사: **UDR > BGP > System**.

---

### 문제 12
스토리지 키 회전 준수를 Azure Policy로 모니터링. 기본 제공 정책은?

- A. Storage account keys should not be expired
- B. Secure transfer to storage accounts should be enabled
- C. Storage accounts should have SAS policies configured
- D. Storage accounts should use customer-managed key for encryption

**도메인:** Implement and manage storage

**정답:** A

**해설:** `Storage account keys should not be expired`.

---

### 문제 13
ARM 배포 전 **변경 미리 보기**(리소스 생성/수정 없음)는?

- A. `az deployment group create --mode Validation`
- B. `az deployment group validate`
- C. ARM Template Test Toolkit
- D. `az deployment group what-if`

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** . validate는 구문/사전검증, 변경 미리 보기와 다름.

---

### 문제 14
사용자 위임 키의 최대 유효 기간은?

- A. 30일
- B. 7일
- C. 365일
- D. 90일

**도메인:** Implement and manage storage

**정답:** B

**해설:** 사용자 위임 키 최대 **7일**.

---

### 문제 15
구독 Reader. RG2에서만 VM 생성·관리. 최소 권한으로?

- A. RG2에 Contributor
- B. Reader 제거 후 RG2 Owner
- C. RG2에 Virtual Machine Contributor
- D. 구독에 Virtual Machine Contributor

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 구독 Reader 유지 + RG2에 **VM Contributor**만.

---

### 문제 16
정적 SalesGroup을 동적(직함=Sales Representative)으로 바꾸면 기존 멤버는?

- A. 규칙 충족자만 유지, 나머지는 제거
- B. 전부 제거 후 빈 그룹
- C. 미충족 멤버가 있으면 변환 실패
- D. 규칙과 무관하게 전원 유지

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 규칙 충족 멤버 유지, 미충족 제거(+ 규칙 맞는 외부 사용자 자동 추가).

---

### 문제 17
NSG: Rule1(200) Allow 80 Internet, Rule2(300) Deny 80 Internet, Rule3(400) Allow 80 10.0.0.0/24. 인터넷→80 결과는?

- A. Rule2로 거부
- B. Rule3로 허용
- C. 충돌로 거부
- D. Rule1이 먼저 매칭되어 허용

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Priority 200 Allow가 먼저 → Deny(300) 미평가.

---

### 문제 18
Entra Free에서 job title 기반 동적 그룹. **먼저**?

- A. Azure Policy로 멤버십 강제
- B. Assigned 보안 그룹 생성
- C. M365 Dynamic User 그룹 생성
- D. Entra ID P1 또는 P2로 업그레이드

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 동적 그룹 = **P1/P2**.

---

### 문제 19
App Gateway 경로: 포털 순서 `/*`, `/images/*`, `/api/*`. `/api/v1/users`가 기본 풀로 감. 해결은?

- A. `/*`를 URL path map **맨 아래**로
- B. PathBased → Basic으로 변경
- C. URL rewrite로 경로 수정
- D. `/api/*`용 별도 라우팅 규칙(더 높은 우선순위)

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Path 규칙은 **목록 순서**. `/*`를 맨 아래로.

---

### 문제 20
Boot diagnostics 비용 최소화 스토리지는?

- A. Premium 스토리지
- B. 사용자 지정 standard 스토리지
- C. Managed storage account
- D. ZRS 스토리지

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** Managed boot diagnostics = 비용 최소화(관리형 저장은 과금 완화).

---

### 문제 21
Blob + File 둘 다 PE. 최소 PE 개수는?

- A. 2
- B. 3
- C. 4
- D. 1

**도메인:** Implement and manage storage

**정답:** A

**해설:** blob PE + file PE = **2**.

---

### 문제 22
RT1(East US). VNet1(East: Subnet1·2), VNet2(West: Subnet3). RT1을 연결할 수 있는 서브넷은?

- A. Subnet3만
- B. Subnet1과 Subnet2만
- C. Subnet1·2·3
- D. Subnet1만

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 라우트 테이블 = **같은 지역** 서브넷만 (Subnet1·2).

---

### 문제 23
태그 자동 추가 + 기존 비준수 remediation. Policy effect는?

- A. deployIfNotExists
- B. audit
- C. append
- D. modify

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** **modify** = 생성/업데이트 시 태그 추가·수정, 기존 리소스는 remediation 가능.

---

### 문제 24
Action group **알림** 유형 3가지는? (정답에 해당하는 선택)

- A. NSG, Application Gateway, Load Balancer
- B. Email, SMS, Voice call
- C. Azure Backup, Site Recovery, Azure Migrate
- D. Resource lock, Advisor, Policy

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Email / SMS / Voice (푸시도 알림 유형).

---

### 문제 25
여러 웹앱이 같은 Storage에 접근, **배포 전** RBAC 구성. 관리 ID 유형은?

- A. 클라이언트 인증서 SP
- B. User-assigned managed identity
- C. System-assigned managed identity
- D. 시스템+사용자 할당 + 역할 상속

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **User-assigned MI** = 사전 생성·공유·배포 전 RBAC 가능. System-assigned는 리소스와 수명 주기 공유.

---

### 문제 26
구독 Contributor + RG1 Reader. RG1 유효 권한은?

- A. Owner
- B. Reader
- C. Contributor
- D. Contributor + 추가 Reader

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 가산 → 실질 **Contributor**.

---

### 문제 27
모듈 `stgModule`의 `storageId` 출력 참조는?

- A. `stgModule.name.storageId`
- B. `stgModule.outputs.storageId`
- C. `stgModule.properties.storageId`
- D. `reference(stgModule.storageId)`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** `stgModule.outputs.storageId`.

---

### 문제 28
ACI 배치 작업 성공 후 재시작 안 함. Restart policy는?

- A. OnFailure
- B. Never
- C. Always
- D. Terminated

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **Never** = 성공·실패 모두 재시작 안 함. OnFailure는 실패 시에만 재시작.

---

### 문제 29
부모 Firewall Policy TI = Alert. 자식에서 악성 대상을 **차단**하려면 설정 가능한 모드는?

- A. Alert만 (부모와 동일해야 함)
- B. 아무 모드 (자식 독립)
- C. Alert and deny만
- D. Off, Alert, 또는 Alert and deny

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 부모 Alert → 자식은 **같거나 더 엄격** → 차단하려면 **Alert and deny**.

---

### 문제 30
Workbook에서 팀원이 값을 바꿔 필터링. 지원 기능은?

- A. Templates
- B. Parameters
- C. Merge data source
- D. Groups

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** **Parameters** = 소비자가 값을 바꿔 필터링하는 대화형 Workbook 입력.

---

### 문제 31
UDR next hop = Virtual appliance(VM1). Subnet2 트래픽이 NVA를 안 탐. VM1에서 확인할 것은?

- A. NIC에 IP forwarding 사용
- B. 추가 NIC 연결
- C. 가용성 영역 배포
- D. Subnet2 NSG 허용

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** NVA NIC **IP forwarding**.

---

### 문제 32
트래픽 20% → staging. 사용자가 staging으로 간 뒤 브라우저를 닫고 **30분** 후 재접속. 어느 슬롯?

- A. 20% 규칙에 따라 아무 슬롯
- B. 항상 production (staging은 프로덕션 트래픽 불가)
- C. production (세션 종료)
- D. staging (1시간 sticky)

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** sticky **1시간** → 30분 후도 staging.

---

### 문제 33
Firewall RCG 우선순위와 무관하게, 규칙 **유형** 처리 순서는?

- A. RCG2 안 Network → Application → 다른 그룹
- B. Application → Network → DNAT
- C. RCG 우선순위 순으로 전부
- D. DNAT → Network → Application

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 유형 순서: **DNAT → Network → Application** (그다음 RCG 우선순위).

---

### 문제 34
Entra에서 사용자 생성. 최소 권한 역할은?

- A. User Administrator
- B. Global Administrator
- C. Authentication Administrator
- D. Privileged Role Administrator

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** User Administrator

---

### 문제 35
연결 템플릿 `aspDeployment` 출력 `planId`를 App Service `serverFarmId`에?

- A. `[listKeys('aspDeployment', '2023-01-01').planId]`
- B. `[resourceId('Microsoft.Web/serverfarms', 'aspDeployment')]`
- C. `[reference('aspDeployment').outputs.planId.value]`
- D. `[concat('aspDeployment', '/outputs/planId')]`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `[reference('aspDeployment').outputs.planId.value]`.

---

### 문제 36
Entra 가입 기기, DC 연결 없이 Azure Files ID 인증. Identity source는?

- A. Storage account access keys
- B. On-premises AD DS
- C. Microsoft Entra Domain Services
- D. Microsoft Entra Kerberos

**도메인:** Implement and manage storage

**정답:** D

**해설:** Microsoft Entra Kerberos — (Entra 가입·DC 불필요).

---

### 문제 37
Archive 45일째 데이터, 즉시 읽기 + **비용 최소**. 리하이드레이션은?

- A. Lifecycle → Hot
- B. Copy Blob으로 Hot에 새 블로브
- C. Set Blob Tier High → Hot
- D. Set Blob Tier Standard → Cool

**도메인:** Implement and manage storage

**정답:** B

**해설:** Archive 180일 전 Set Tier는 조기 삭제 요금 → **Copy Blob**이 비용에 유리한 경우가 많음.

---

### 문제 38
스왑 전 프로덕션 설정으로 검증·실패 시 취소. 방법은?

- A. Auto swap
- B. Traffic routing
- C. Manual swap + rollback
- D. Swap with preview

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Swap with preview

---

### 문제 39
Stored access policy로 취소 가능한 SAS 유형은?

- A. User delegation SAS만
- B. Service SAS만
- C. Account SAS만
- D. 모든 SAS

**도메인:** Implement and manage storage

**정답:** B

**해설:** stored access policy.

---

### 문제 40
스토리지 방화벽에 VNet/Subnet을 넣었는데도 Subnet1 VM이 접근 못 함. 가능한 원인은?

- A. Private Endpoint 없음
- B. VM에 공인 IP 없음
- C. Subnet1에 Microsoft.Storage **서비스 엔드포인트** 미사용
- D. GRS가 아님

**도메인:** Implement and manage storage

**정답:** C

**해설:** VNet 규칙에는 서브넷 **Microsoft.Storage SE** 필요.

---

### 문제 41
Azure Firewall Threat Intelligence **기본** 모드는?

- A. Alert only
- B. Deny only
- C. 기본 비활성
- D. Alert and deny

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** TI 기본 = **Alert only**.

---

### 문제 42
Deny 정책 할당을 기존 리소스에 테스트하되 배포는 막지 않으려면?

- A. 모든 RG를 Scope에서 제외
- B. Enforcement mode = DoNotEnforce
- C. Enforcement mode = Default
- D. Effect = Disabled

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **DoNotEnforce** = 효과(Deny) 미적용, 준수 평가는 유지.

---

### 문제 43
AS1: FD 3, UD 10, VM 30. 계획 유지보수 시 최대 동시 불가 VM 수는?

- A. 15
- B. 30
- C. 10
- D. 3

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 30÷10 = UD당 3 → 최대 **3**.

---

### 문제 44
루트 도메인 contoso.com 소유 확인 DNS 레코드는?

- A. CNAME asuid → 기본 호스트명
- B. TXT verify → 앱 이름
- C. MX asuid → 구독 ID
- D. TXT asuid → domain verification ID

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** TXT `asuid` + verification ID.

---

### 문제 45
Account SAS(primary로 서명). Primary 키 재생성 시 영향은?

- A. 영향 없음 (SAS는 키와 무관)
- B. Primary로 만든 account SAS 동작 중지
- C. User delegation SAS 중지
- D. Secondary로 만든 SAS도 모두 중지

**도메인:** Implement and manage storage

**정답:** B

**해설:** Primary로 서명한 account/service SAS 무효. User delegation·secondary 서명분은 유지.

---

### 문제 46
Contoso 게스트만 넣는 동적 규칙으로 맞는 것은?

- A. `(user.accountType -eq 'Guest') -and (user.organization -eq 'Contoso')`
- B. `(user.userType -eq 'Guest') -and (user.companyName -eq 'Contoso')`
- C. `(user.userType -eq 'External') -and (user.companyName -eq 'Contoso')`
- D. `(user.guestUser -eq true) -and (user.companyName -eq 'Contoso')`

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** `userType` Guest + `companyName`.

---

### 문제 47
Azure Policy로 VM Insights 활성화 전, 먼저 만들 필수 리소스는?

- A. Application Insights
- B. Diagnostics용 Storage
- C. Azure Monitor workspace
- D. VM Insights **data collection rule (DCR)**

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Policy로 VM Insights → 전제 **VM Insights DCR**.

---

### 문제 48
Join-AzStorageAccount가 AD DS에 **기본**으로 만드는 개체는?

- A. Service logon account
- B. Group managed service account
- C. Computer account
- D. Managed service account

**도메인:** Implement and manage storage

**정답:** C

**해설:** 기본 **computer account**.

---

### 문제 49
Azure SQL **Basic (DTU)** PITR 최대 보존 일수는?

- A. 7일
- B. 14일
- C. 10년
- D. 35일

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Basic DTU PITR 최대 **7일** (다른 티어는 최대 35).

---

### 문제 50
www.contoso.com 쿼리 시 IP 3개를 모두 반환. 구성은?

- A. www A 레코드 집합 3개(IP 하나씩)
- B. www A 레코드 집합 1개에 레코드 3개
- C. www CNAME이 IP 3개
- D. www MX에 IP 3개

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 동일 이름 A **레코드 집합 하나**에 IP 여러 개(최대 20).

---

### 문제 51
East US storage1 파일 공유 백업. RSV 지역은?

- A. East US
- B. East US paired region
- C. West US
- D. 같은 geography 아무 지역

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** RSV = 스토리지와 **같은 지역**.

---

### 문제 52
AKS Spot eviction = Deallocate 후 할당량 문제. 원인은?

- A. spot-max-price와 Deallocate 충돌
- B. Deallocate는 수동 해제가 필요
- C. Autoscaler가 Deallocate 노드를 못 봄
- D. Stopped-deallocated 노드가 **compute quota를 계속 점유**

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Deallocate Spot은 **할당량 계속 점유**. Delete가 할당량 반환에 유리.

---

### 문제 53
CI/CD가 ACR push+pull. 최소 역할은?

- A. AcrPush
- B. Owner
- C. Contributor
- D. AcrPull

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** AcrPush — (push+pull).

---

### 문제 54
Role1: DataActions blobs/*, NotDataActions delete. Role2: DataActions delete. User1이 할 수 있는 것은?

- A. 충돌로 블로브 권한 없음
- B. delete만
- C. read/write만 (delete 불가)
- D. read, write, delete 모두

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** NotDataActions는 **역할 안**에서만 차감(Deny 아님). Role1(읽기/쓰기) + Role2(delete)가 **가산**되어 read/write/delete 모두 가능.

---

### 문제 55
CSE로 IIS 설정을 **VM 시작마다** 자동 실행하려면?

- A. 재시작마다 CSE 재적용
- B. 스크립트에서 **시작 시 실행되는 Scheduled Task** 생성
- C. 재시작 전 timestamp 강제 업데이트
- D. autoUpgradeMinorVersion = true

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** CSE는 기본적으로 한 번 → 스크립트로 **시작 Scheduled Task** 생성.

---

### 문제 56
LB 상태 프로브 원본 IP는?

- A. 백엔드 VM 사설 IP
- B. 10.0.0.1
- C. LB 프론트엔드 IP
- D. 168.63.129.16

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** **168.63.129.16**.

---

### 문제 57
Windows Server가 다른 Storage Sync Service에 등록됨. 새 서비스에 등록하려면 **먼저**?

- A. 에이전트 업데이트로 다중 등록
- B. 새 sync group만 만들면 자동 등록
- C. 에이전트 인스턴스 추가
- D. 현재 Storage Sync Service에서 **등록 해제**

**도메인:** Implement and manage storage

**정답:** D

**해설:** Storage Sync Service는 **서버당 하나** → 먼저 unregister.

---

### 문제 58
Azure File Sync 에이전트 두 구성 요소는?

- A. FileSyncSvc.exe + StorageSync.sys
- B. StorageSyncAgent.dll + CloudTiering.sys
- C. AzureSyncSvc.exe + FileFilter.sys
- D. FileReplication.exe + SyncFilter.sys

**도메인:** Implement and manage storage

**정답:** A

**해설:** FileSyncSvc.exe + StorageSync.sys.

---

### 문제 59
구독 범위 main.bicep에서 모듈을 `StorageRG`에 배포. 올바른 선언은?

- A. `scope: resourceGroup('StorageRG')`
- B. `scope: 'StorageRG'`
- C. `targetScope: resourceGroup('StorageRG')`
- D. `resourceGroup: 'StorageRG'`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** `scope: resourceGroup('StorageRG')`.

---

### 문제 60
Standard VM 백업(일일). Instant restore 스냅샷 보존 유효 범위는?

- A. 2–14일
- B. 1–5일
- C. 7–180일
- D. 1–30일

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Standard 일일 instant restore **1–5일** (기본 2). Enhanced는 1–30.

---

*모의시험 4 한글 정리.*

---

*모의시험 4 한글 정리.*
