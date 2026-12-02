# AZ-104 Microsoft Azure Administrator Associate — 모의시험 5 (한국어)

원문: Attempt 1 / Results (세트 5)  
형식: 각 문제 바로 아래에 **정답·해설**.

---

### 문제 1
구독 Contributor + storage1 Reader. storage1 유효 권한은?

- A. Reader만
- B. 충돌로 권한 없음
- C. Reader와 Contributor 합친 별도 권한
- D. Contributor

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 가산 → 실질 **Contributor**.

---

### 문제 2
모듈 `stgModule`의 `storageEndpoint` 출력 참조는?

- A. `reference(stgModule).storageEndpoint`
- B. `stgModule.storageEndpoint`
- C. `output(stgModule.storageEndpoint)`
- D. `stgModule.outputs.storageEndpoint`

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** `stgModule.outputs.storageEndpoint`.

---

### 문제 3
`deployStorage`가 true일 때만 스토리지 배포. Bicep 구문은?

- A. `= if (deployStorage) { ... }`
- B. `when (deployStorage) = { ... }`
- C. 본문에 `condition: deployStorage`
- D. `@condition(deployStorage) resource ...`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** `resource ... = if (deployStorage) { ... }`.

---

### 문제 4
App Gateway: `/images/*` → ImagesPool, 나머지 → DefaultPool. 라우팅 규칙 유형은?

- A. Redirect
- B. Basic with multiple backend pools
- C. PathBasedRouting
- D. Basic with URL rewrite

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** **PathBasedRouting** = URL 경로별로 다른 백엔드 풀.

---

### 문제 5
Cool 계층 15일째인 블로브를 Archive로 옮길 때 비용 고려사항은?

- A. Cool 30일분 조기 삭제 요금
- B. 30일 미만이면 작업 실패
- C. Cool은 조기 삭제 요금 없음
- D. Cool **15일분** 조기 삭제 요금 (잔여 일수)

**도메인:** Implement and manage storage

**정답:** D

**해설:** Cool 최소 30일. 15일 후 이동 → 잔여 **15일** 조기 삭제 요금. 작업은 실패하지 않음.

---

### 문제 6
MI에 container1만 Blob 읽기. Storage Blob Data Reader 범위는?

- A. 스토리지 계정
- B. RG
- C. container1
- D. 구독

**도메인:** Implement and manage storage

**정답:** C

**해설:** 컨테이너 범위.

---

### 문제 7
구독 Deny(지역 제한). TestRG만 **영구** 평가 제외, 추가 할당 없이. 할당에서 무엇을?

- A. notScopes
- B. enforcementMode
- C. Policy exemption
- D. resourceSelectors

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** **notScopes** = 할당에서 영구·넓은 제외. Exemption은 추적·기간성 시나리오에 더 적합.

---

### 문제 8
무료 App Service managed certificate 제한은?

- A. Wildcard 미지원
- B. IP-based SSL만 가능
- C. 90일마다 수동 갱신
- D. Key Vault 저장 필수

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** Managed cert = **와일드카드 불가**, 자동 갱신, Key Vault 불필요.

---

### 문제 9
GPv1 storage1에 PE를 만들려면 **먼저**?

- A. General Purpose v2로 업그레이드
- B. Private DNS Zone 생성
- C. VNet에 service endpoint
- D. 공용 네트워크 액세스 비활성

**도메인:** Implement and manage storage

**정답:** A

**해설:** PE는 **GPv2** 필요. GPv1은 먼저 업그레이드.

---

### 문제 10
AVSet: FD 2, UD 10, VM 15. 계획 유지보수 시 최대 동시 불가 VM은?

- A. 8
- B. 15
- C. 2
- D. 5

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** UD 10에 VM 15 → UD당 최대 2 → 최대 **2**.

---

### 문제 11
커스텀 역할: 블로브 **데이터** 읽기만 (계정 관리 아님). 구성할 속성은?

- A. NotActions
- B. Actions
- C. DataActions
- D. AssignableScopes

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** DataActions — (데이터 평면).

---

### 문제 12
Path 규칙 `/api/*`, `/web/*`. 요청 `/reports/data`는?

- A. 404
- B. 기본(default) 백엔드 풀
- C. APIPool (첫 규칙)
- D. WebPool (라운드 로빈)

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 미매칭 → **default backend pool**.

---

### 문제 13
SAS IP 제한에 지원되는 주소 유형은?

- A. IPv4 공인만
- B. VNet 사설 IPv4
- C. IPv6 공인만
- D. IPv4와 IPv6 공인

**도메인:** Implement and manage storage

**정답:** A

**해설:** SAS IP 제한 = **IPv4 공인**만.

---

### 문제 14
File Sync 클라우드 계층화. NTFS 클러스터 4 KiB. 최소 계층화 가능 파일 크기는?

- A. 64 KiB
- B. 4 KiB
- C. 8 KiB
- D. 아무 크기

**도메인:** Implement and manage storage

**정답:** C

**해설:** min = max(2×클러스터, 8 KiB) → 4 KiB 클러스터면 **8 KiB**.

---

### 문제 15
연결(linked) 템플릿 배포 모드는?

- A. Incremental과 Complete 모두
- B. Incremental만
- C. Complete만
- D. Validation만

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Linked = **Incremental만**.

---

### 문제 16
NSG: Rule1(200) Allow SSH 10.0.0.0/24, Rule2(100) Deny SSH Any. 10.0.0.5 → SSH 결과는?

- A. 충돌로 실패
- B. Rule1로 허용
- C. Rule2가 우선순위 높아 거부
- D. Allow가 Deny보다 우선해 허용

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** Priority 100 Deny가 먼저 → 거부.

---

### 문제 17
Blob PE DNS Zone 이름은?

- A. blob.core.windows.net
- B. privatelink.vnet1.blob.core.windows.net
- C. privatelink.blob.core.windows.net
- D. privatelink.storage.azure.com

**도메인:** Implement and manage storage

**정답:** C

**해설:** `privatelink.blob.core.windows.net`.

---

### 문제 18
ASR 장애 조치 **commit** 시 일어나는 일은?

- A. 원본 VM 자동 삭제
- B. 보조→원본 복제 자동 재개
- C. 해당 VM의 Site Recovery **복구 시점 전부 삭제**
- D. 동일 대상 지역으로 추가 failover 가능 상태

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** Commit → **복구 시점 삭제**.

---

### 문제 19
수명 주기로 Archive 전환. 적용되는 블로브는?

- A. Page만
- B. Block만
- C. 둘 다 불가
- D. Page와 Block 모두

**도메인:** Implement and manage storage

**정답:** B

**해설:** Archive 계층화 = **block blob만**.

---

### 문제 20
ASR reprotect 전에 확인할 VM 상태는?

- A. Failover committed
- B. Mobility agent 수동 재설치
- C. 보조 지역에 새 RSV
- D. 캐시 스토리지 삭제·재생성

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Reprotect 전 **Failover committed**.

---

### 문제 21
Basic ACR → Premium (geo-replication). CLI는?

- A. `az acr update --name ACR1 --sku Premium`
- B. `az acr create --name ACR1 --sku Premium`
- C. `az acr upgrade --name ACR1 --tier Premium`
- D. `az acr config set --name ACR1 --sku Premium`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** `az acr update --sku Premium`.

---

### 문제 22
Azure Files 백업, 하루 최대 예약 백업 횟수는?

- A. 12
- B. 24
- C. 4
- D. 6

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Files 백업 하루 최대 **6회**.

---

### 문제 23
역할 할당 3900개. 사용자 50명 보안 그룹에 Reader. 최소 노력으로?

- A. 그룹에 Reader 한 번 할당
- B. 기존 할당을 먼저 제거
- C. 사용자 50명에게 개별 할당
- D. Reader+그룹을 합친 커스텀 역할

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 그룹 1할당 = 1개. 한도 4000 여유.

---

### 문제 24
여러 LB 규칙이 **같은 백엔드 포트**를 쓰고, 백엔드에 **원본 목적지 IP(프론트엔드)**를 유지하려면?

- A. HA Ports
- B. TCP Reset on idle
- C. Outbound rules
- D. Floating IP

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Floating IP — (백엔드 포트 재사용 + 목적지 IP 유지).

---

### 문제 25
Workbook에서 리소스 인벤토리/메타데이터 쿼리 데이터 소스는?

- A. JSON
- B. Azure Resource Graph
- C. Azure Monitor Logs
- D. Azure Monitor Metrics

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Azure Resource Graph

---

### 문제 26
Basic App Service에 배포 슬롯(blue-green). **먼저**?

- A. production에 auto swap
- B. Standard 이상으로 Scale up
- C. Traffic routing 설정
- D. staging 슬롯 생성

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 슬롯 = Standard+ → **Scale up**.

---

### 문제 27
Windows 11 디바이스를 자동으로 넣는 그룹은?

- A. M365 + Dynamic Device
- B. Security + Assigned
- C. M365 + Dynamic User
- D. Security + Dynamic Device

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Security + Dynamic Device.

---

### 문제 28
ACR에서 Team A만 `team-a/app1` 리포지토리. 기능은?

- A. Contributor SP
- B. 레지스트리 범위 AcrPull
- C. 팀별 별도 ACR
- D. Repository-scoped tokens + scope map

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Repository-scoped token + scope map.

---

### 문제 29
Service Health **Health History** 포털 보관(비활성 후)은?

- A. 365일
- B. 30일
- C. 180일
- D. 90일

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Health History 포털 **90일**.

---

### 문제 30
SMB 파일 공유: 읽기·쓰기·삭제, ACL 변경은 불가. 역할은?

- A. Storage File Data SMB Share Reader
- B. Storage Account Contributor
- C. Storage File Data SMB Share Elevated Contributor
- D. Storage File Data SMB Share Contributor

**도메인:** Implement and manage storage

**정답:** D

**해설:** SMB Contributor (Elevated는 ACL까지).

---

### 문제 31
Free(F1)에 사용자 지정 도메인+SSL. **먼저**?

- A. 최소 Basic으로 Scale up
- B. App Service Certificate 구매
- C. Key Vault 생성
- D. CNAME 추가

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 커스텀 SSL = 최소 **Basic**.

---

### 문제 32
NSG 커스텀 규칙 **최고 우선순위**(가장 먼저 평가) 숫자는?

- A. 100
- B. 65500
- C. 1
- D. 4096

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 커스텀 우선순위 최소(최고) **100**.

---

### 문제 33
ASG-Web에 Subnet1 NIC가 있음. Subnet2(같은 VNet) NIC를 추가할 수 있나?

- A. 아니요 — 같은 서브넷만
- B. 예 — 공인 IP 있을 때
- C. 예 — Subnet2가 같은 VNet이면
- D. 아니요 — ASG당 NIC 10개 한도

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** ASG = **같은 VNet** 내 서브넷 가능.

---

### 문제 34
지역 단일 VM을 **같은 지역 AZ**로, 관리 노력 최소화?

- A. Availability + scaling에서 AZ로 이동
- B. Resource Mover로 다른 지역
- C. 삭제 후 availability set에 재생성
- D. Backup으로 availability set에 복원

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 포털 Availability + scaling으로 **지역→영역** 이동.

---

### 문제 35
Blob Data Contributor만 있고 포털에서 컨테이너 탐색 불가. 추가할 역할은?

- A. Shared Key 사용
- B. Storage Account Contributor (구독)
- C. Storage Blob Data Owner (컨테이너)
- D. Reader (스토리지 계정)

**도메인:** Implement and manage storage

**정답:** D

**해설:** 데이터 역할 + 포털 탐색용 **Reader**.

---

### 문제 36
테넌트 전 구독 RG에 쓸 태그 Policy 정의 저장 위치는?

- A. Azure AD tenant
- B. Management group
- C. Resource group
- D. 구독마다 개별

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 정의 위치 = **MG**(또는 구독). 다중 구독이면 MG.

---

### 문제 37
동적 그룹 멤버 사용자 2000명. 라이선스 요구는?

- A. Free로 전원
- B. P2로 전원
- C. P1 **2000개**
- D. 관리자 P1 하나

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 동적 그룹 멤버 사용자마다 **P1**.

---

### 문제 38
Entra 자격 증명으로 서명하는 가장 안전한 SAS는?

- A. Service SAS
- B. User delegation SAS
- C. Service SAS + stored access policy
- D. Account SAS

**도메인:** Implement and manage storage

**정답:** B

**해설:** User delegation SAS

---

### 문제 39
태그를 지원하지 않는 리소스는 평가하지 않는 Policy **mode**는?

- A. Indexed
- B. Disabled
- C. All
- D. None

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** **Indexed** = 태그/위치를 지원하는 리소스 유형만 평가.

---

### 문제 40
Subnet에 App Service VNet 통합(위임) + 같은 서브넷에 SQL PE. 어떻게?

- A. PE용 **별도 서브넷** 생성
- B. PE 만든 뒤 위임 제거
- C. SE로 위임 대체
- D. 위임 서브넷에서 PE network policies 사용

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 위임 서브넷 ≠ PE. **별도 비위임 서브넷**.

---

### 문제 41
키 회전 리마인더 버튼이 회색. 먼저?

- A. 액세스 키를 **각각 최소 한 번** 재생성
- B. Premium 성능으로 업그레이드
- C. Shared Key 비활성
- D. Key Vault 통합

**도메인:** Implement and manage storage

**정답:** A

**해설:** keyCreationTime 위해 키 **각 1회** 회전.

---

### 문제 42
부서 Sales/Marketing/Finance. 효율적인 동적 연산자는?

- A. -like
- B. -match
- C. -in
- D. -contains

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** `['Sales','Marketing','Finance']`.

---

### 문제 43
리소스 속성·역할 할당 조회만, 변경 불가. MI에 줄 역할은?

- A. Contributor
- B. RBAC Administrator
- C. Reader
- D. User Access Administrator

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **Reader** = 리소스·역할 할당 조회만, 변경 불가.

---

### 문제 44
메트릭 경고 **최고** 심각도는?

- A. Sev0
- B. Critical
- C. Sev4
- D. Sev1

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Sev0 — (최고).

---

### 문제 45
SQL 트랜잭션 로그 디스크 host caching은?

- A. ReadWrite
- B. WriteOnly
- C. None
- D. ReadOnly

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 트랜잭션 로그 디스크 = **None**.

---

### 문제 46
같은 RG에 이미 있는 스토리지를 Bicep에서 참조. 구문은?

- A. `= { existing: true name: '...' }`
- B. `existing = { name: '...' }`
- C. `var stg = resourceId(...)`
- D. `reference = { name: '...' }`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** `resource ... existing = { name: '...' }`.

---

### 문제 47
ACR push+pull, 이미지 삭제·레지스트리 설정 관리 불가. 역할은?

- A. AcrPush
- B. AcrDelete
- C. Contributor
- D. AcrPull

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** **AcrPush** = push+pull. 삭제/레지스트리 관리 권한 없음.

---

### 문제 48
B2B 초대 미수락. Graph에서 초대 상태 속성은?

- A. identities
- B. externalUserState
- C. onPremisesSyncEnabled
- D. userType

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** externalUserState — (PendingAcceptance 등).

---

### 문제 49
여러 Policy 정의를 묶고 공통 매개변수 전달. 만들 것은?

- A. 규칙 여러 개의 단일 정의
- B. MG inheritance만
- C. Policy initiative + initiative parameters
- D. 동일 매개변수의 개별 할당 여러 개

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** + initiative parameters.

---

### 문제 50
Subnet NSG1 + NIC NSG2. 인터넷→443 성공 조건은?

- A. NSG2만 허용하면 됨
- B. NSG1과 NSG2 **둘 다** 인바운드 허용
- C. 둘 중 하나만 허용
- D. NSG1만 허용하면 됨

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 인바운드: 서브넷 NSG → NIC NSG, **둘 다 허용**.

---

### 문제 51
Global Administrator의 SSPR에 **금지**된 인증 방법은?

- A. Mobile phone
- B. Microsoft Authenticator
- C. Email
- D. Security questions

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 관리자 SSPR에 **보안 질문 금지**.

---

### 문제 52
컨테이너 soft delete. 같은 이름으로 새 컨테이너 만든 뒤 원본 복구하려면?

- A. soft-deleted가 새 컨테이너를 덮어씀
- B. **새 컨테이너 삭제 후** 원본 이름으로 복구
- C. blob soft delete로 개별 복구
- D. 다른 이름으로 soft-deleted 복구

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 원본 이름 복구 → 새 컨테이너 **먼저 삭제**.

---

### 문제 53
경로: System 10.0.0.0/16 VNet, UDR 10.0.0.0/24 Virtual appliance, BGP 10.0.0.0/24 Gateway. 대상 10.0.0.50 next hop은?

- A. Virtual network gateway
- B. Virtual network
- C. Internet
- D. Virtual appliance

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** LPM으로 /24 선택 → 같은 접두사면 **UDR > BGP** → Virtual appliance.

---

### 문제 54
Sub1 Owner가 MG-Finance에서 상속. MG-IT(Owner)로 옮기려면?

- A. Contributor만 있는 아무 MG
- B. 테넌트 아무 MG
- C. 루트만
- D. **Owner가 있는 MG만**

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Owner가 상속이면 이동 대상도 **Owner 있는 MG**.

---

### 문제 55
ACI를 Subnet1에 VNet 배포. 배포 전 필수 작업은?

- A. Subnet1을 `Microsoft.ContainerInstance/containerGroups`에 **위임**
- B. NSG 인바운드만
- C. ContainerInstance SE
- D. VNet private endpoint

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** ACI VNet = 서브넷 **위임** 필수.

---

### 문제 56
Service Health 알림용 Action group **지역**은?

- A. Global
- B. 리소스가 있는 아무 지역
- C. 구독 기본 지역
- D. 모니터 대상과 같은 지역

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Service Health AG = **Global**.

---

### 문제 57
Firewall: Network RC priority 100, Application RC priority 200. 443이 둘 다 매칭. 처리 순서는?

- A. Application이 먼저 (443이라서)
- B. **유형상 Network가 Application보다 먼저** (우선순위 숫자와 무관)
- C. 동시 처리
- D. priority 100만 먼저 (유형 무시)

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 유형 순서: Network before Application (숫자 우선순위와 별개).

---

### 문제 58
여러 사용자 지정 도메인, **같은 IP**에 여러 인증서. 바인딩은?

- A. IP-based SSL
- B. Client certificate authentication
- C. Mutual TLS
- D. SNI SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** **SNI SSL** = 같은 IP에 여러 인증서.

---

### 문제 59
커스텀 역할: Actions `Microsoft.CostManagement/*`, NotActions `exports/delete`. 사용자 가능 작업은?

- A. exports/delete만
- B. Cost Management 전부 except exports 삭제
- C. exports 삭제 포함 전부
- D. NotActions 때문에 Cost Management 전부 불가

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** Actions − NotActions → exports 삭제만 제외한 Cost Management.

---

### 문제 60
AppGW: `/images/*`와 `/videos/*`를 다른 서버 집합으로. 구성은?

- A. Path-based routing + URL path map
- B. Multi-site listener
- C. Redirect + path rewrite
- D. Basic rule + 다중 백엔드 풀

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Path-based + URL path map.

---

*모의시험 5 한글 정리.*

---

*모의시험 5 한글 정리.*
