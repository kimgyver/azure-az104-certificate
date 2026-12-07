# AZ-104 Microsoft Azure Administrator Associate — 모의시험 2 (한국어)

원문: Attempt 1 / Results (세트 2)  
형식: 각 문제 바로 아래에 **정답·해설**.

---

### 문제 1
Linux VM의 Custom Script Extension이 실패했습니다. 확장 로그는 어디에 있습니까?

- A. `C:\WindowsAzure\Logs\Plugins\<extensionName>`
- B. `/var/log/azure/<extensionName>`
- C. `/etc/azure/extensions/<extensionName>`
- D. `/opt/microsoft/extensions/<extensionName>`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Linux 확장 로그: `/var/log/azure/<이름>`. Windows는 `C:\WindowsAzure\Logs\Plugins\...`.

---

### 문제 2
Accounting 부서 사용자의 usage location을 France로 바꾸려 합니다. **Microsoft Graph PowerShell**에서 쓸 명령 조합은?

- A. Find-MgUser 및 Set-MgUserProperty
- B. Get-MgUser 및 Update-MgUser
- C. Get-EntraUser 및 Update-EntraUser
- D. Get-MgUser 및 Set-MgUser

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** Graph PowerShell: `Get-MgUser` + `Update-MgUser` (`UsageLocation`). Set-MgUser / Find-MgUser는 없음. Entra 모듈은 별개.

---

### 문제 3
태그가 없으면 자동으로 태그를 붙이고, 기존 비준수 리소스도 수정(remediation)할 수 있는 Policy effect는?

- A. DeployIfNotExists
- B. Modify
- C. Append
- D. Audit

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 태그/속성 추가·변경 + remediation. Append는 기존 리소스 remediation 약함. DINE는 관련 리소스 배포용.

---

### 문제 4
VM Insights에서 Map으로 프로세스·의존성을 보려면 VM에 추가로 무엇을 설치해야 합니까?

- A. Dependency Agent
- B. Diagnostics Extension
- C. Network Watcher Agent
- D. Application Insights Agent

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Map(프로세스·의존성). 성능만이면 AMA+LAW로 충분.

---

### 문제 5
NSG 인바운드: Rule1(100) Allow TCP 443 from 10.0.0.0/8, Rule2(200) Deny TCP 443 from Any, Rule3(300) Allow TCP 443 from Internet. 공인 IP 52.168.1.50에서 443 접속 결과는?

- A. Rule1로 허용
- B. Rule3로 허용
- C. Rule2로 거부
- D. DenyAllInBound 기본 규칙으로 거부

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 우선순위 낮은 숫자 먼저. 52.x는 10.0.0.0/8 아님 → Rule1 비매칭 → Rule2 Deny Any가 Rule3보다 먼저.

---

### 문제 6
Admin1은 RG1의 Contributor입니다. RG1에 있는 VM1에 CanNotDelete 잠금을 걸려면?

- A. RG1에 Owner를 할당한다
- B. RG1에 CanNotDelete 잠금을 만든다
- C. Resource Policy Contributor를 할당한다
- D. Security Admin을 할당한다

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 잠금은 `Microsoft.Authorization/locks/*`. 기본 제공은 **Owner** 또는 **User Access Administrator**. Contributor로는 불가.

---

### 문제 7
Standard ILB 상태 프로브가 실패합니다. 백엔드 VM이 허용해야 하는 원본 IP는?

- A. LB 프론트엔드 IP
- B. 10.0.0.1
- C. 168.63.129.16
- D. 169.254.169.254

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** LB 프로브 원본 **168.63.129.16**.

---

### 문제 8
ASR로 장애 조치·커밋 후, 보조 지역 VM이 다시 원본 지역으로 복제되게 하려면 **먼저**?

- A. Reprotect
- B. 다시 test failover
- C. Failback
- D. 새 복제 정책 만들기

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** 먼저 역방향 복제. Failback은 reprotect 이후.

---

### 문제 9
Entra 포털 CSV 대량 사용자 생성의 **필수** 값은?

- A. Name, UPN, Initial password, Block sign in
- B. UPN, Display name, Department, Job title
- C. UPN, Password, Mail nickname, First name
- D. Name, UPN, Initial password, Usage location

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** Name, UPN, Initial password, Block sign in.

---

### 문제 10
Action group 이메일 알림에서, 주소당 **시간당** 최대 발송 수는? (서비스 한도)

- A. 100
- B. 50
- C. 무제한
- D. 200

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** 이메일 주소당 **100통/시간**.

---

### 문제 11
다른 구독에서 storage1을 대상으로 PE를 만들었고 Connection state가 **Pending**입니다. 연결을 허용하려면?

- A. storage1의 Private endpoints에서 연결을 승인한다
- B. Private DNS Zone에 VNet link를 만든다
- C. Pending 연결을 삭제하고 PE를 다시 만든다
- D. 네트워크 관리자에게 Owner를 준다

**도메인:** Implement and manage storage

**정답:** A

**해설:** 대상 리소스 소유자가 PE 연결 **승인**. DNS link ≠ 승인.

---

### 문제 12
가용성 집합 AS1: FD 2, UD 5, VM 10대. 계획 유지보수 시 동시에 최대 몇 대가 불가합니까?

- A. 2
- B. 10
- C. 1
- D. 5

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** UD 5개에 VM 10 → UD당 2대. 유지보수는 UD 하나씩 → 최대 2대.

---

### 문제 13
수명 주기 **계층 전환(tiering)**이 적용되는 블로브 유형은?

- A. Block blobs만
- B. Block, append, page 모두
- C. 계정의 모든 블로브 유형
- D. Block과 append

**도메인:** Implement and manage storage

**정답:** A

**해설:** tierToCool/Archive 등은 **block blob만**. Append는 주로 delete.

---

### 문제 14
Staging의 `DatabaseConnection` 앱 설정이 스왑 시에도 staging에 남게 하려면?

- A. 프로덕션에 같은 설정을 복제한다
- B. connection string으로 바꾼다
- C. Deployment slot setting 체크박스를 켠다
- D. Always On을 켠다

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Deployment slot setting = sticky. 스왑 시 슬롯에 남음.

---

### 문제 15
NSG: Rule1(100) Allow 80, Rule2(200) Deny 80, Rule3(300) Allow 80-443. 포트 80 접속 결과는?

- A. Rule2로 거부
- B. Rule3로 허용
- C. 규칙 충돌로 실패
- D. Rule1로 허용

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Rule1(100) Allow가 먼저 매칭 → 이후 Deny 미평가.

---

### 문제 16
blob 하위 리소스 PE 생성 시 Private DNS Zone 통합을 켰습니다. 생성되는 Zone 이름은?

- A. blob.core.windows.net
- B. privatelink.blob.core.windows.net
- C. privatelink.storage.azure.com
- D. storage1.privatelink.blob.core.windows.net

**도메인:** Implement and manage storage

**정답:** B

**해설:** Private DNS Zone 이름: `privatelink.blob.core.windows.net` (계정명 없음, VNet link 아님).

---

### 문제 17
Azure Files 스냅샷 백업에서 파일 공유당 스냅샷 최대 개수는?

- A. 1000
- B. 200
- C. 500
- D. 100

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 파일 공유 스냅샷 최대 **200**(수동+백업 포함).

---

### 문제 18
관리 그룹 트리 최대 깊이(루트·구독 제외)는?

- A. 10
- B. 6
- C. 4
- D. 3

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** MG 깊이 최대 **6**(루트·구독 제외).

---

### 문제 19
Windows App Service 웹앱에서 staging 슬롯에 배포하면 워밍업 후 **자동으로 production과 스왑**되게 하려면?

- A. Auto swap, target = staging
- B. Auto swap, target = production
- C. Local Git, auto swap off
- D. Continuous deployment, source = production

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Staging에서 auto swap, **target = production**. (Linux는 auto swap 미지원인 점이 다른 문항과 혼동 주의.)

---

### 문제 20
User1은 RG1 Contributor입니다. RG1의 스토리지 계정 storage1에 CanNotDelete 잠금을 걸려면?

- A. 구독에 Contributor를 더 준다
- B. Storage Account Contributor를 준다
- C. User Access Administrator를 준다
- D. 구독에 Reader를 준다

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 잠금 → Owner 또는 **User Access Administrator**.

---

### 문제 21
경고는 발생하는데 이메일이 **가끔** 안 옵니다. 가장 유력한 원인은?

- A. Action group 이메일 액션 개수 초과
- B. Stateful alert 설정
- C. Common alert schema 미사용
- D. 이메일 **rate limiting**

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** 이메일 rate limit(100/시간)으로 간헐적 미수신.

---

### 문제 22
Azure Files 인증을 Entra Domain Services에서 **온프레 AD DS**로 바꾸려면 **먼저**?

- A. 파일 공유를 삭제 후 다시 만든다
- B. Entra DS가 켜진 채로 Join-AzStorageAccount 실행
- C. 새 스토리지 계정을 만든다
- D. 스토리지에서 Entra Domain Services 인증을 끈다

**도메인:** Implement and manage storage

**정답:** D

**해설:** ID 원본은 **한 번에 하나**. Entra DS를 끈 뒤 온프레 AD DS.

---

### 문제 23
포털에서 Azure 파일 공유에 직접 올린 변경이 온프레에 **24시간 이상** 안 보입니다. 동기화를 앞당기려면?

- A. 서버를 Storage Sync Service에 다시 등록
- B. `Invoke-AzStorageSyncChangeDetection` 실행
- C. Volume free space 정책 %를 올린다
- D. Storage Sync Agent 서비스를 재시작

**도메인:** Implement and manage storage

**정답:** B

**해설:** 클라우드 직접 변경 감지 주기는 약 24시간 → `Invoke-AzStorageSyncChangeDetection`.

---

### 문제 24
서비스 SAS가 stored access policy `policy1`과 연결됨. 키 재생성 없이 즉시 취소하려면?

- A. 공용 블로브 액세스를 끈다
- B. primary 키를 재생성한다
- C. policy1을 삭제한다
- D. SAS의 만료 시각을 바꾼다

**도메인:** Implement and manage storage

**정답:** C

**해설:** stored access policy 삭제/만료 변경으로 SAS 즉시 무효. 키 재생성 불필요.

---

### 문제 25
RG1에 CanNotDelete 잠금. 구독 Owner가 RG1의 VM을 삭제하면?

- A. Owner라서 삭제 성공
- B. 잠금은 RG에만 적용되어 삭제 성공
- C. pending 상태로 성공
- D. 잠금이 VM에 상속되어 삭제 실패

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** RG 잠금은 하위에 상속. Owner도 잠금 제거 전 삭제 불가.

---

### 문제 26
Bicep에서 루프 + `createStorage` 조건으로 스토리지를 배포하는 올바른 구문은?

- A. `[for ... where createStorage: { ... }]`
- B. `if(createStorage) [for ...: { ... }]`
- C. `[for ...: if(createStorage) { ... }]`
- D. 루프 본문에 `condition: createStorage`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `[for ...: if(조건) { ... }]`. if가 for 앞이면 오류. where/condition 속성 아님.

---

### 문제 27
요구에 맞지 않는 리소스 **배포를 막는** Policy effect는?

- A. auditIfNotExists
- B. audit
- C. deny
- D. modify

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 비준수 생성·변경 차단.

---

### 문제 28
관리 디스크 VM용 가용성 집합 ARM에서 설정할 속성은?

- A. sku.name = Classic
- B. platformUpdateDomainCount = 20
- C. sku.name = Aligned
- D. platformFaultDomainCount = 5

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 관리 디스크를 쓰는 가용성 집합은 `sku.name`을 **Aligned**로 설정합니다. Classic은 비관리 디스크용입니다.

---

### 문제 29
여러 사용자 지정 도메인이 **같은 IP**를 공유하는 TLS 바인딩 유형은?

- A. IP-based SSL
- B. SNI SSL
- C. App Service Managed Certificate
- D. Client Certificate Authentication

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 동일 IP에 다중 인증서/도메인. IP SSL은 전용 IP.

---

### 문제 30
RG의 Environment=Production 태그를 리소스에 상속하되, **기존 Environment 값은 덮어쓰지 않으려면** Modify 연산은?

- A. remove
- B. addOrReplace
- C. add
- D. replace

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 없을 때만 추가, 기존 값 유지. addOrReplace는 덮어씀.

---

### 문제 31
NSG에 443 Allow(우선순위 200)가 있습니다. 특정 IP만 443을 거부하면서 나머지는 허용하려면, deny 규칙 우선순위는?

- A. 4096
- B. 200
- C. 300
- D. 100

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 특정 IP deny는 Allow(200)보다 **작은** 우선순위(예: 100).

---

### 문제 32
Application Gateway 커스텀 상태 프로브는 어디에 연결합니까?

- A. Listener
- B. Backend pool 직접
- C. Request routing rule
- D. Backend HTTP settings

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 커스텀 프로브 → **Backend HTTP settings**.

---

### 문제 33
VM Insights **성능** 모니터링에 필요한 최소 구성 요소 두 개는?

- A. Storage account + Diagnostics extension
- B. Event Hub + Log Analytics agent
- C. Azure Monitor workspace + App Insights Agent
- D. Log Analytics workspace + Azure Monitor Agent

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** VM Insights 최소: **LAW + Azure Monitor Agent**. Map은 Dependency Agent 추가.

---

### 문제 34
Enhanced VM 백업 정책. Instant recovery 스냅샷 **기본** 보존은?

- A. 7일
- B. 2일
- C. 5일
- D. 22일

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Enhanced instant restore 기본 **7일**(Standard 기본 2일과 구분).

---

### 문제 35
App Gateway에서 contoso / fabrikam / adatum을 각각 443으로, **호스트별 백엔드 풀**로 보내려면 리스너 유형은?

- A. 단일 basic + path-based
- B. 단일 multi-site + wildcard hostname
- C. Multi-site listeners
- D. 포트가 다른 basic 리스너 3개

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 호스트명별 라우팅 → **multi-site listener** 각각.

---

### 문제 36
하이브리드 SSPR + **password writeback**의 최소 Entra 라이선스는?

- A. Microsoft 365 Apps for enterprise
- B. Microsoft Entra ID Free
- C. Microsoft Entra ID P1
- D. Microsoft 365 Business Basic

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** Password writeback 최소 **Entra ID P1**.

---

### 문제 37
Subnet NSG에 Internet→80 Allow(우선순위 200)를 넣었는데도 HTTP가 막힙니다. 가장 유력한 원인은?

- A. DenyAllInbound 기본 규칙이 삭제됨
- B. 우선순위 **200보다 작은** deny 규칙이 있음
- C. 우선순위 **200보다 큰** deny 규칙이 있음
- D. Protocol을 UDP로 해야 함

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 더 높은 우선순위(더 작은 숫자)의 deny가 먼저 막음.

---

### 문제 38
블로브 컨테이너에 둘 수 있는 stored access policy 최대 개수는?

- A. 15
- B. 무제한
- C. 5
- D. 10

**도메인:** Implement and manage storage

**정답:** C

**해설:** 컨테이너/큐/테이블/공유당 stored access policy 최대 **5**.

---

### 문제 39
대량 사용자 생성 CSV **최소 필수** 필드는?

- A. AccountEnabled, DisplayName, MailNickname, UPN
- B. Name, UPN, Initial password, Block sign in (Yes/No)
- C. Name, UPN, Initial password, Block sign in, Usage location
- D. Name, UPN, Initial password, Department

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 필수 4필드(Usage location·Department 아님).

---

### 문제 40
SyncGroup1에 Server1(D:\Data)이 있습니다. Server2를 같은 동기화 그룹에 추가할 **유효** 엔드포인트는?

- A. Server2, E:\SharedData
- B. Server1, D:\Archive (같은 서버 두 번째 엔드포인트)
- C. Server2, 매핑된 네트워크 드라이브
- D. Server2, C: + cloud tiering 사용

**도메인:** Implement and manage storage

**정답:** A

**해설:** 동기화 그룹당 **서버당 엔드포인트 1개**. 다른 서버·로컬 경로 OK. NAS/매핑 드라이브 불가. 시스템 볼륨+계층화 불가.

---

### 문제 41
로컬 ARM 템플릿 구문·사전 검증(배포 전) CLI는?

- A. `az deployment group create ... --mode Validation`
- B. `az deployment group show ...`
- C. `az deployment group validate --resource-group RG1 --template-file vm.json`
- D. `az deployment group what-if ...`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `az deployment group validate`.

---

### 문제 42
MG1에 Sub1·Sub2. User1이 두 구독 리소스를 읽게 **최소 할당 수**로 주려면?

- A. 각 구독에 Reader
- B. MG1에 Contributor
- C. 각 RG에 Reader
- D. MG1에 Reader

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** MG에 Reader 한 번 → 하위 구독 전부.

---

### 문제 43
서브넷에 Storage SE가 있고 여러 스토리지에 접근합니다. **특정 계정 하나만** 허용하려면?

- A. Service endpoint policy
- B. NSG 규칙
- C. 스토리지마다 추가 SE
- D. Storage 방화벽만

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** SE Policy로 서브넷→허용 스토리지 화이트리스트. 방화벽은 인바운드(계정 쪽).

---

### 문제 44
Bicep에서 `createNewStorage`가 true일 때만 루프로 스토리지를 만들려면, for 식에 어떤 형태를 써야 합니까?

- A. `if(createNewStorage) [for i in range(...): { ... }]`
- B. `[for ...: { condition: createNewStorage ... }]`
- C. `[for i in range(0, storageCount): if(createNewStorage) { ... }]`
- D. `[for ... where createNewStorage: { ... }]`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `[for i in range(...): if (createNewStorage) { ... }]` — 루프 항목에 `if` 조건을 붙인다.

---

### 문제 45
deny effect 할당을, 생성/업데이트는 막지 않고 **준수만 평가**하려면?

- A. enforcement mode = DoNotEnforce
- B. 모든 리소스를 notScopes에 추가
- C. effect를 Disabled로 변경
- D. effect를 Audit로 변경

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 효과 미적용·준수 평가는 유지. Disabled는 평가 자체 안 함.

---

### 문제 46
스토리지 액세스 키 회전 **알림/리마인더**를 받으려면?

- A. Lifecycle management policy
- B. Action group
- C. Key expiration policy
- D. Azure Policy 할당

**도메인:** Implement and manage storage

**정답:** C

**해설:** Key expiration policy — (회전 리마인더). 키를 한 번 이상 돌려야 버튼 활성.

---

### 문제 47
모듈 `storageModule`의 출력 `storageEndpoint`를 부모에서 참조하는 구문은?

- A. `reference(storageModule.name).storageEndpoint`
- B. `storageModule.properties.storageEndpoint`
- C. `storageModule.outputs.storageEndpoint`
- D. `output.storageModule.storageEndpoint`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** `moduleName.outputs.outputName` (Bicep에 `.value` 없음).

---

### 문제 48
Private DNS Zone `private.contoso.com`. VNet1은 **자동 등록**, VNet2는 **조회만**(자동 등록 없음). 구성은?

- A. VNet2에 DNS forwarder만, VNet link 불필요
- B. 두 VNet link 모두 autoregistration 사용
- C. VNet1만 autoregistration link, VNet2는 설정 불필요
- D. VNet1 link(autoreg ON) + VNet2 link(autoreg OFF)

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** VNet1: link + autoreg ON. VNet2: link + autoreg OFF. link 없으면 조회 불가.

---

### 문제 49
ASR 장애 조치 후 **commit**하면 복구 시점은?

- A. Cold 스토리지로 보관
- B. 7일 보존
- C. 원본 지역으로 이동
- D. 해당 VM의 복구 시점이 **모두 삭제**

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Commit 시 해당 VM **복구 시점 삭제**.

---

### 문제 50
수명 주기에 동일 조건으로 tierToCool(30일)과 delete(30일). 적용되는 작업은?

- A. delete (더 저렴)
- B. 순서대로 tier 후 delete
- C. tierToCool 우선
- D. 충돌로 오류

**도메인:** Implement and manage storage

**정답:** A

**해설:** 동시 조건 → **가장 저렴** → delete.

---

### 문제 51
App Service MI가 RBAC Key Vault에서 비밀을 읽는 **최소** 역할은?

- A. Key Vault Contributor
- B. Key Vault Reader
- C. Key Vault Administrator
- D. Key Vault Secrets User

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Key Vault Secrets User

---

### 문제 52
User1에 Storage Account Contributor가 있습니다. 포털에서 블로브 데이터에 접근할 때 쓰는 인증은?

- A. Shared Key(계정 키)
- B. 사용자 위임 SAS
- C. 포털이 만든 서비스 SAS
- D. Entra ID OAuth

**도메인:** Implement and manage storage

**정답:** A

**해설:** listKeys 권한이 있으면 포털은 **계정 키(Shared Key)** 우선. Contributor에 listKeys 포함.

---

### 문제 53
Firewall에서 Windows Update를 **최소 유지보수**로 허용하려면?

- A. Application rule + WindowsUpdate FQDN tag
- B. DNAT + WindowsUpdate service tag
- C. Application rule + microsoft.com 와일드카드
- D. Network rule + Windows Update IP 목록

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Application rule + **WindowsUpdate FQDN tag**.

---

### 문제 54
RouteTable1은 West US, Subnet1(VNet East US)에 연결하려 합니다. **먼저**?

- A. RouteTable에 cross-region association 설정
- B. East–West VNet peering
- C. RouteTable1을 삭제하고 East US에 새로 만든다
- D. Resource Mover로 VNet을 West US로 이동

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 라우트 테이블은 **같은 지역·구독**의 서브넷에만. East용으로 다시 생성.

---

### 문제 55
Entra Free에서 부서 기준 동적 그룹을 만들려면 **먼저**?

- A. Groups Administrator 할당
- B. Microsoft Entra ID P1로 업그레이드
- C. Entra Connect sync 사용
- D. Assigned 보안 그룹 만들기

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 동적 그룹 → **P1** 이상.

---

### 문제 56
User1: 구독 Contributor + RG1 Reader. RG1 리소스에 대한 유효 권한은?

- A. 충돌로 권한 없음
- B. Contributor
- C. Reader만
- D. RG1의 Reader 할당이 구독 권한을 덮어써서 Reader만

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 가산 → 구독 Contributor가 RG1에도 유효 → **Contributor**.

---

### 문제 57
Windows VM에 ADE를 켤 때, VM과 **같은 지역**이어야 하는 리소스는?

- A. Recovery Services vault
- B. 진단 로그용 Storage
- C. Disk encryption set (CMK SSE용)
- D. 암호화 키를 담은 Key Vault

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** ADE는 **Key Vault와 VM 동일 지역**(및 구독).

---

### 문제 58
ACI 그룹: Container1(80 외부 노출), Container2(8080). Container1→Container2 통신은?

- A. Container2 사설 IP:8080
- B. 8080이 외부에 없어 불가
- C. localhost:8080
- D. 그룹 공인 IP:8080

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 같은 컨테이너 그룹 = **localhost:포트**. 외부 노출과 무관.

---

### 문제 59
AKS Spot 노드 풀의 모드(mode)는?

- A. Gateway
- B. System
- C. User
- D. ManagedSystem

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Spot = **User** 모드만.

---

### 문제 60
VNet 서브넷에 ACI 컨테이너 그룹을 넣고 **인터넷 아웃바운드**를 쓰려면?

- A. 서브넷에 NAT Gateway
- B. VNet의 Azure Firewall만
- C. 아웃바운드 허용 NSG만
- D. 컨테이너 그룹에 공인 IP

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** VNet ACI 아웃바운드 → **NAT Gateway**. VNet ACI에 직접 공인 IP 불가.

---

*모의시험 2 한글 정리. 해설은 학습 포인트에 맞게 다듬음.*

---

*모의시험 2 한글 정리.*
