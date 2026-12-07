# AZ-104 Microsoft Azure Administrator Associate — 모의시험 3 (한국어)

원문: Attempt 1 / Results (세트 3)  
형식: 각 문제 바로 아래에 **정답·해설**.

---

### 문제 1
Modify effect 정책이 기존 스토리지 계정을 비준수로 표시했습니다. 태그를 기존 리소스에 실제로 넣으려면?

- A. 비준수 리소스에 policy exemption
- B. 구독 on-demand evaluation scan
- C. 정책 할당에 대한 remediation task
- D. deny effect의 새 정책 정의

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** Modify/DINE 기존 리소스 수정 → **remediation task**. 평가는 표시만.

---

### 문제 2
메트릭 경고가 **stateful**입니다. CPU가 임계를 넘고 몇 시간 동안 유지됩니다. Action group은 몇 번 호출됩니까?

- A. 조건이 처음 충족될 때 한 번
- B. 평가 간격마다 여러 번
- C. 0회 (규칙을 다시 켜야 함)
- D. 발생 시 1회 + 해소 시 1회 (이 시나리오에서는 해소 없음)

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Stateful → 조건 충족 시 **한 번** fire, 해소 전까지 재알림 없음.

---

### 문제 3
Application Gateway → App Service(`webapp1.azurewebsites.net`). 백엔드가 올바른 호스트 이름으로 요청을 받으려면?

- A. rewrite로 X-Forwarded-Host 추가
- B. 백엔드 풀에 사용자 지정 도메인만 넣기
- C. Backend HTTP settings에서 **Pick host name from backend target** 사용
- D. HTTPS만 설정하고 호스트 설정은 없음

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** App Service 백엔드 → Backend HTTP settings **Pick host name from backend target**.

---

### 문제 4
가용성 집합 AS1: UD 5개, VM 12대. 계획 유지보수 시 한 UD에서 최대 몇 대가 불가?

- A. 5
- B. 12
- C. 3
- D. 2

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 12÷5 → 일부 UD에 3대. 한 UD씩 → 최대 **3**.

---

### 문제 5
AzFilesHybrid로 스토리지를 온프레 AD DS에 등록할 때, 기본적으로 AD에 만들어지는 개체는?

- A. Group managed service account
- B. Computer account
- C. Managed service account
- D. User account

**도메인:** Implement and manage storage

**정답:** B

**해설:** Join-AzStorageAccount 기본 = **컴퓨터 계정**.

---

### 문제 6
ADE(Azure Disk Encryption) 전 Key Vault에 켜야 하는 액세스 설정은?

- A. Azure Resource Manager for template deployment
- B. Azure Disk Encryption for volume encryption
- C. Azure Virtual Machines for deployment
- D. Purge protection

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Key Vault **Azure Disk Encryption for volume encryption**.

---

### 문제 7
Entra 관리자 역할을 할당할 수 있는 그룹을 만들되, 부서 속성으로 **자동** 멤버십을 쓰려 합니다. 가능합니까?

- A. 예 — M365 + Dynamic User + role assignment
- B. 아니요 — role-assignable 그룹은 Assigned만
- C. 예 — Security + Dynamic User + role assignment
- D. 아니요 — Entra 역할은 사용자에게만 할당 가능

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** `isAssignableToRole` 그룹 = **Assigned만**. 동적 멤버십 불가.

---

### 문제 8
블로브에 위임 액세스를 **가장 안전하게** 주려면 Microsoft가 권장하는 SAS는?

- A. Account SAS (HTTPS만)
- B. Ad hoc service SAS (짧은 만료)
- C. User delegation SAS
- D. Service SAS + stored access policy

**도메인:** Implement and manage storage

**정답:** C

**해설:** 최고 보안 권장 = **User delegation SAS** (Entra).

---

### 문제 9
ACI **다중 컨테이너** 그룹이 지원하는 OS는?

- A. Windows만
- B. Linux만
- C. Linux와 Windows 모두
- D. 둘 다 미지원

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 다중 컨테이너 ACI = **Linux만**.

---

### 문제 10
Staging을 프로덕션 설정으로 검증한 뒤, 실패 시 스왑을 **취소**할 수 있게 하려면?

- A. Traffic routing to staging
- B. Swap with preview
- C. Clone configuration from production
- D. Standard swap

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **Swap with preview** (다단계). 1단계에서 프로덕션 설정 적용·검증 후 커밋/취소.

---

### 문제 11
인터넷 RDP가 NSG에 의해 허용/거부되는지, **어느 규칙인지** 빨리 보려면?

- A. NSG flow logs
- B. Connection troubleshoot
- C. Traffic analytics
- D. IP flow verify

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** **IP flow verify** → 허용/거부 + 규칙 식별.

---

### 문제 12
공유 대시보드를 보고 **로컬 편집만** 하고, 서버에 게시하지 못하게 하려면 역할은?

- A. Contributor
- B. Reader
- C. Owner
- D. Monitoring Contributor

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 공유 대시보드: **Reader** = 보기 + 로컬 사본 편집, 게시 불가.

---

### 문제 13
게스트 초대를 **User Administrator / Guest Inviter**만 하게 하려면 Guest invite 설정은?

- A. Only users assigned to specific admin roles can invite guest users
- B. Anyone in the organization can invite…
- C. No one in the organization can invite…
- D. Member users and users assigned to specific admin roles can invite…

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 특정 관리자 역할만 초대.

---

### 문제 14
PowerShell로 사용자 생성·속성 관리. **최소** Entra 역할은?

- A. Helpdesk Administrator
- B. Global Administrator
- C. User Administrator
- D. Privileged Role Administrator

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 사용자 생성·관리 최소 = **User Administrator**.

---

### 문제 15
컨테이너에 임시 R/W, 키 재생성 없이 빠른 취소. 방법은?

- A. Ad hoc service SAS (짧은 만료)
- B. Service SAS + stored access policy
- C. Account SAS + stored access policy
- D. User delegation SAS + stored access policy

**도메인:** Implement and manage storage

**정답:** B

**해설:** 키 없이 취소 = **서비스 SAS + stored access policy**. 계정/사용자 위임 SAS는 SAP 미지원.

---

### 문제 16
가용성 집합 **기본** FD/UD 개수(관리 디스크 ARM)는?

- A. 3 FD, 20 UD
- B. 5 FD, 10 UD
- C. 2 FD, 20 UD
- D. 3 FD, 5 UD

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 기본 **3 FD, 5 UD** (UD는 최대 20까지 가능).

---

### 문제 17
Blob soft delete(14일) + versioning 사용. `report.pdf`를 덮어쓰면 이전 내용은?

- A. 영구 삭제되어 복구 불가
- B. 원본 내용의 **previous version**이 자동 생성
- C. soft-deleted snapshot이 자동 생성
- D. soft-deleted snapshot과 previous version 둘 다

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** versioning ON이면 덮어쓰기 → **previous version**. (versioning OFF일 때 soft-delete가 스냅샷 쪽.)

---

### 문제 18
RG에 ReadOnly 잠금 → Automation runbook이 scope locked로 실패. 삭제는 막으면서 runbook을 돌리려면?

- A. ReadOnly → CanNotDelete로 변경
- B. Automation을 잠금 없는 RG로 이동
- C. 잠금 제거 후 커스텀 RBAC
- D. 잠금에 Automation 예외 추가

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** ReadOnly는 POST(runbook 시작) 차단 → **CanNotDelete**로 변경.

---

### 문제 19
Entra DS 인증 파일 공유. FileUsers에 SMB R/W. 공유 수준 역할은?

- A. Storage File Data SMB Share Elevated Contributor
- B. Storage File Data SMB Share Contributor
- C. Storage File Data SMB Share Reader
- D. Storage Account Contributor

**도메인:** Implement and manage storage

**정답:** B

**해설:** SMB R/W = **Storage File Data SMB Share Contributor**. Elevated는 ACL 변경까지(과다).

---

### 문제 20
Bastion Standard. Azure 포털 계정 없는 계약자가 VM1에 접속. 구성은?

- A. IP-based connection + Bastion 공인 IP 공유
- B. VM에 공인 IP + JIT
- C. Entra 게스트 계정 생성
- D. Bastion에서 VM1 **shareable link** 생성

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Standard+ **Shareable link** (포털 계정 불필요).

---

### 문제 21
Azure Files **스냅샷 티어** 백업. 삭제된 파일만 **원본 위치**로 복구하려면?

- A. File Recovery + Original Location
- B. Full Share Recovery + Alternate Location
- C. File Recovery + Alternate Location
- D. Full Share Recovery + Original Location

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** 스냅샷 백업 ILR: **File Recovery + Original Location**.

---

### 문제 22
Service endpoint policy의 제한으로 맞는 것은?

- A. 같은 지역 스토리지만
- B. **온프레미스 트래픽에는 적용되지 않음**
- C. 서브넷 최소 /24
- D. 정책당 스토리지 계정 1개만

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** SE Policy는 **서브넷 트래픽**. 온프레→Azure는 NVA/방화벽 등으로 필터.

---

### 문제 23
VM에 관련 확장 존재 여부를 보고, 없으면 비준수만(배포는 막지 않음). Policy effect는?

- A. AuditIfNotExists
- B. Audit
- C. Deny
- D. DeployIfNotExists

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 관련 리소스 존재 검사·비준수만 = **AuditIfNotExists**.

---

### 문제 24
AD DS 파일 공유 + LocalSystem(컴퓨터 계정). 설정 노력을 최소화한 공유 수준 권한은?

- A. ID 인증 끄고 계정 키 사용
- B. 모든 인증된 ID에 **default share-level permission**
- C. 컴퓨터 계정 보안 그룹 + Reader(계정 수준)
- D. 각 컴퓨터 계정에 SMB Share Contributor RBAC

**도메인:** Implement and manage storage

**정답:** B

**해설:** 컴퓨터 계정은 Entra RBAC 불가 → **default share-level permission**.

---

### 문제 25
AKS 시스템 노드 풀에 앱 Pod를 막고 시스템 Pod만 허용. 테인트는?

- A. node-role.kubernetes.io/system:NoExecute
- B. kubernetes.azure.com/mode=system:NoSchedule
- C. SystemOnly=true:PreferNoSchedule
- D. CriticalAddonsOnly=true:NoSchedule

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** `CriticalAddonsOnly=true:NoSchedule`.

---

### 문제 26
Cost Analysis에서 Azure **서비스별** 상위 비용을 보려면 Group by는?

- A. Resource group
- B. Service name
- C. Meter category
- D. Subscription

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** Group by **Service name**.

---

### 문제 27
관리 디스크의 비용 효율적 시점 백업, **이전 이후 변경분만**. 스냅샷 유형은?

- A. Full on Standard HDD
- B. Incremental snapshot
- C. Full on Premium SSD
- D. Azure Backup restore point

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **Incremental snapshot** = 델타만, 보통 Standard HDD.

---

### 문제 28
BGP VPN + NVA. 특정 서브넷이 온프레 경로를 자동으로 받지 않게 라우트 테이블에서?

- A. Virtual network gateway route propagation = Disabled
- B. VPN BGP 설정 삭제
- C. 온프레 접두사 next hop = None UDR
- D. NSG로 VPN 게이트웨이 트래픽 차단

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 라우트 테이블 **gateway route propagation Disabled**.

---

### 문제 29
Azure DNS 레코드 집합에 넣을 수 있는 레코드 최대 개수(A 등)는?

- A. 100
- B. 20
- C. 무제한
- D. 1

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 레코드 집합당 최대 **20** (공용 DNS TXT는 예외적으로 더 클 수 있음).

---

### 문제 30
User1에게 container1 블로브만 읽기. Storage Blob Data Reader 범위는?

- A. 구독
- B. container1
- C. 스토리지 계정
- D. RG

**도메인:** Implement and manage storage

**정답:** B

**해설:** 컨테이너 범위 역할.

---

### 문제 31
VNet1에 VM1·VM2가 있고 ASG-Web에 속합니다. NSG 규칙에서 ASG-DB를 대상으로 쓰려 할 때, ASG-DB에 넣을 수 있는 VM은?

- A. East US 리전의 아무 VM
- B. VNet1의 VM만
- C. VNet2의 VM3만
- D. 구독의 아무 VM

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** ASG에 속하는 NIC는 **모두 같은 VNet**에 있어야 합니다. 그래서 ASG-DB에도 VNet1의 VM만 넣을 수 있습니다.

---

### 문제 32
Bicep 모듈 `stgModule`의 `storageEndpoint` 출력 참조는?

- A. `reference(stgModule).storageEndpoint`
- B. `stgModule.storageEndpoint`
- C. `outputs.stgModule.storageEndpoint`
- D. `stgModule.outputs.storageEndpoint`

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** `stgModule.outputs.storageEndpoint`.

---

### 문제 33
VM 모든 권한 중 **삭제만 제외**하는 커스텀 역할 구성은?

- A. Actions read + write만
- B. DataActions * + NotDataActions delete
- C. Actions * + deny assignment for delete
- D. Actions `virtualMachines/*` + NotActions `virtualMachines/delete`

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Actions `virtualMachines/*`로 VM 관련 작업을 모두 허용한 뒤, NotActions `virtualMachines/delete`로 삭제만 뺍니다. Deny assignment는 사용자가 직접 만드는 기능이 아니므로 이 방법이 아닙니다.

---

### 문제 34
Bastion: 세션 녹화 + Bastion에 공인 IP 없는 private-only. SKU는?

- A. Basic
- B. Premium
- C. Developer
- D. Standard

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 세션 녹화 + private-only Bastion = **Premium**.

---

### 문제 35
트래픽 라우팅으로 staging에 간 사용자 세션 고정 시간은?

- A. 스왑할 때까지 무기한
- B. 브라우저를 닫을 때까지
- C. **1시간** 또는 쿠키 삭제까지
- D. staging 다음 배포까지

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `x-ms-routing-name` 쿠키 **약 1시간**.

---

### 문제 36
30일 임시 읽기, **가장 안전한** SAS는?

- A. User delegation SAS
- B. Service SAS (계정 키)
- C. 만료 없는 Service SAS
- D. Account SAS (계정 키)

**도메인:** Implement and manage storage

**정답:** A

**해설:** User delegation SAS.

---

### 문제 37
RDP/SSH 세션 녹화를 고객 지정 스토리지에 저장. Bastion SKU는?

- A. Developer
- B. Standard
- C. Premium
- D. Basic

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 세션 녹화 = **Premium**.

---

### 문제 38
Bicep에서 `deployStorage`가 true일 때만 스토리지 배포. 올바른 구문은?

- A. `= when (deployStorage == true) { ... }`
- B. `= if (deployStorage) { ... }`
- C. 삼항으로 리소스 전체
- D. 본문에 `condition: deployStorage`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** `resource ... = if (deployStorage) { ... }`.

---

### 문제 39
Cost Management Reader인 User1이 Budget1에 할 수 있는 것은?

- A. 금액만 수정
- B. 생성·수정·삭제
- C. 조회만
- D. 삭제만

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** Cost Management Reader = **예산 조회만**.

---

### 문제 40
ARM 연결 템플릿 출력 `planId`를 App Service `serverFarmId`에 쓰려면?

- A. `[reference('linkedTemplateName').outputs.planId.value]`
- B. `[parameters('linkedTemplateName').outputs.planId]`
- C. `[variables('linkedTemplateName').planId]`
- D. `[resourceId('Microsoft.Resources/deployments', 'linkedTemplateName').planId]`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** ARM: `reference('배포이름').outputs.planId.value`.

---

### 문제 41
Azure File Sync 에이전트의 두 주요 구성 요소는?

- A. SyncAgent.exe + TieringFilter.sys
- B. StorageSyncService.exe + FileSync.sys
- C. FileSyncSvc.exe + StorageSync.sys
- D. AzureFileSync.exe + CloudTiering.sys

**도메인:** Implement and manage storage

**정답:** C

**해설:** **FileSyncSvc.exe** + **StorageSync.sys**.

---

### 문제 42
User1: MG1 Reader + RG1 Contributor. RG1 유효 권한은?

- A. 충돌로 권한 없음
- B. Reader만 (MG 우선)
- C. Owner
- D. Contributor

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 가산 → RG1에서 **Contributor**.

---

### 문제 43
대량 사용자 생성 CSV **필수** 열은?

- A. UPN, Initial password, Department, Job title
- B. Name, UPN, Initial password, Usage location
- C. Name, UPN, Display name, Initial password
- D. Name, UPN, Initial password, Block sign in

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Name, UPN, Initial password, Block sign in.

---

### 문제 44
Basic App Service plan에서 staging 슬롯을 만들려면 **먼저**?

- A. Standard 이상으로 Scale up
- B. Scale out 2인스턴스
- C. 같은 RG에 새 App Service plan
- D. Always On

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 슬롯은 Standard+ → **Scale up**.

---

### 문제 45
DNS zone apex를 Traffic Manager로. 레코드 유형은?

- A. Alias A
- B. NS
- C. CNAME
- D. PTR

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Apex → **Alias A** (CNAME 불가).

---

### 문제 46
Azure Backup으로 백업 가능한 파일 공유는?

- A. SMB와 NFS 모두
- B. 둘 다 불가
- C. NFS만
- D. SMB만

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Azure Backup으로 정식 지원되는 파일 공유는 **SMB 파일 공유**입니다. NFS 파일 공유는 스냅샷 백업이 비공개 미리 보기(private preview) 단계이고, 볼트 백업은 아직 지원되지 않습니다. 시험에서는 SMB만 정답으로 봅니다.

---

### 문제 47
권한 없이 다른 구독에서 storage1 PE를 만들면 초기 Connection state는?

- A. Rejected
- B. Approved
- C. Pending
- D. Disconnected

**도메인:** Implement and manage storage

**정답:** C

**해설:** 권한 없으면 **Pending**.

---

### 문제 48
온디맨드 VM 백업 보존 60일. 이후 정책 보존을 14일로 바꾸면 온디맨드 RP는?

- A. 즉시 삭제
- B. 14일로 단축
- C. 정책 변경 시점부터 14일 후 삭제
- D. **60일 유지**

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** 온디맨드 보존은 **트리거 시 지정값** 유지. 정책 변경과 무관.

---

### 문제 49
Standard ACR을 여러 지역 AKS에서 낮은 지연으로 pull. **먼저**?

- A. Admin user 사용
- B. VNet service endpoint
- C. Premium으로 업그레이드 (geo-replication 전제)
- D. Webhook

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Geo-replication은 **Premium** 전제 → 먼저 업그레이드.

---

### 문제 50
www.contoso.com TLS, 동일 IP에 다중 도메인, 비용 최소화. 바인딩은?

- A. Extended Validation SSL
- B. IP based SSL
- C. SNI SSL
- D. Standard SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** **SNI SSL** (동일 IP 다중 도메인, 추가 비용 없음).

---

### 문제 51
관리 그룹 범위 예산. 기대할 수 있는 것은?

- A. MG에 예산 불가
- B. Action group을 구독과 동일하게 구성 가능
- C. **MG 예산에는 Action group 구성 불가**
- D. MG에서 임계 알림 자체 미지원

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** MG 예산 = Action group **미지원** (이메일은 가능).

---

### 문제 52
Storage Blob Data Contributor만 있으면 포털에서 컨테이너가 안 보입니다. 최소 추가로?

- A. Storage Account Contributor
- B. Shared Key 사용
- C. Storage Blob Data Owner
- D. Reader (스토리지 계정 범위)

**도메인:** Implement and manage storage

**정답:** D

**해설:** 데이터 역할 + 포털 탐색용 **Reader**(ARM).

---

### 문제 53
RG1 Contributor인 User1이 CanNotDelete 잠금을 걸려면?

- A. Contributor를 먼저 제거
- B. 포털 elevated permissions
- C. Virtual Machine Contributor (구독)
- D. User Access Administrator (RG1)

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 잠금 = Owner 또는 **User Access Administrator**.

---

### 문제 54
조건부 스토리지 배포 시, 배포되면 blob endpoint, 아니면 빈 문자열. Bicep 출력은?

- A. `if (deployStorage) storageAccount.properties...`
- B. `deployStorage ? storageAccount.properties.primaryEndpoints.blob : ''`
- C. `storageAccount.properties... ?? ''`
- D. `when (deployStorage) ... else ''`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 출력 조건 = **삼항** `? :`. if는 리소스 배포용.

---

### 문제 55
MG1과 RG1 모두 실수 삭제 방지. 잠금에 대해 맞는 말은?

- A. MG1 잠금이 RG1에 상속
- B. MG1에만 잠금 가능, RG1 불가
- C. 둘 다 Azure Policy만 사용
- D. **RG1에는 잠금 가능, MG1에는 불가**

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 잠금 = 구독/RG/리소스. **MG에는 잠금 불가**.

---

### 문제 56
포털에서 VM Insights 기본 DCR로 사용. 수집되는 데이터는?

- A. 게스트 성능 + 프로세스 + 의존성
- B. 게스트 성능 + Windows 이벤트
- C. 호스트 메트릭 + 게스트 성능 + 이벤트
- D. **게스트 성능만**

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** 기본 DCR = **게스트 성능만** (프로세스/의존성 기본 off).

---

### 문제 57
Archive 블로브를 수명 주기로 자동 Hot 리하이드레이션. 방법은?

- A. enableAutoTierToHotFromCool
- B. tierToHot + daysAfterModification
- C. tierToCool 후 tierToHot
- D. **수명 주기로는 Archive→Hot 불가. 다른 방법 사용**

**도메인:** Implement and manage storage

**정답:** D

**해설:** 수명 주기는 더 차가운 쪽으로만. Archive 리하이드레이션은 Set Blob Tier 등.

---

### 문제 58
Standard LB 상태 프로브 원본 IP는?

- A. 168.63.129.16
- B. VNet 게이트웨이 IP
- C. LB 프론트엔드 IP
- D. 10.0.0.1

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** **168.63.129.16**.

---

### 문제 59
사용자 생성·암호 재설정·라이선스 관리. 최소 Entra 역할은?

- A. License Administrator
- B. Global Administrator
- C. Helpdesk Administrator
- D. User Administrator

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** **User Administrator**.

---

### 문제 60
KQL로 시간별 이벤트 수를 **시간 축 꺾은선**으로 보려면 쿼리 끝에?

- A. `render timechart`
- B. `display linechart`
- C. `visualize as timeline`
- D. `output chart type=line`

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** `| render timechart`.

---

*모의시험 3 한글 정리.*

---

*모의시험 3 한글 정리.*
