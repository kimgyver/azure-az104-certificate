# AZ-104 Microsoft Azure Administrator Associate — 모의시험 5 (한국어, 중간 길이)

원문: Attempt 1 / Results (세트 5)  
**문제·보기는 중간 길이 한국어입니다.** 지문 1–2문장, 보기는 짧은 구 형식.  
형식: 문제 → 보기 → 도메인 → 정답 → 해설

---

### 문제 1
한 사용자에게 구독 범위 **Contributor**와 스토리지 계정 storage1 범위 **Reader**가 동시에 할당되어 있습니다. storage1 리소스에 적용되는 유효 권한은?

- A. Reader만
- B. 충돌로 권한 없음
- C. Reader와 Contributor를 합친 별도 권한
- D. Contributor

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** RBAC는 가산(additive) 방식입니다. 범위가 겹치면 더 넓은 권한이 적용되므로 storage1에는 **Contributor**가 유효합니다.

---

### 문제 2
Bicep 배포에서 부모 파일이 자식 모듈 `stgModule`을 호출했습니다. 자식 모듈이 출력한 `storageEndpoint` 값을 부모에서 참조하는 올바른 구문은?

- A. `reference(stgModule).storageEndpoint`
- B. `stgModule.storageEndpoint`
- C. `output(stgModule.storageEndpoint)`
- D. `stgModule.outputs.storageEndpoint`

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 모듈 출력은 **`모듈이름.outputs.출력이름`** 형식으로 참조합니다.

---

### 문제 3
조건부 배포를 사용해 매개 변수 `deployStorage`가 true일 때만 스토리지 계정을 만듭니다. Bicep에서 리소스 선언에 쓰는 올바른 구문은?

- A. `= if (deployStorage) { ... }`
- B. `when (deployStorage) = { ... }`
- C. 본문에 `condition: deployStorage`
- D. `@condition(deployStorage) resource ...`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** Bicep 조건부 리소스는 **`resource ... = if (조건) { ... }`** 패턴을 사용합니다.

---

### 문제 4
Application Gateway에서 URL 경로가 `/images/*`인 트래픽은 ImagesPool로, 그 외는 DefaultPool로 보내야 합니다. 이에 맞는 라우팅 규칙 유형은?

- A. Redirect
- B. Basic with multiple backend pools
- C. PathBasedRouting
- D. Basic with URL rewrite

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 경로별로 다른 백엔드 풀에 분기하려면 **PathBasedRouting** 규칙과 URL path map이 필요합니다.

---

### 문제 5
Cool 계층에 15일간 보관된 블로브를 Archive 계층으로 옮깁니다. Cool 계층 최소 보관 기간(30일)을 채우지 못했을 때 비용 측면에서 알아둘 점은?

- A. Cool 30일분 조기 삭제 요금 전액
- B. 30일 미만이면 계층 변경 작업 자체가 실패
- C. Cool 계층은 조기 삭제 요금이 없음
- D. 잔여 15일분에 해당하는 Cool 조기 삭제 요금

**도메인:** Implement and manage storage

**정답:** D

**해설:** Cool은 최소 30일 보관이 전제입니다. 15일 후 이동하면 남은 **15일분** 조기 삭제 요금이 부과되며, 작업은 정상 완료됩니다.

---

### 문제 6
관리 ID에 스토리지 계정의 **container1**만 대상으로 **Storage Blob Data Reader**를 할당해야 합니다. 역할 할당 범위로 적절한 것은?

- A. 스토리지 계정 전체
- B. 리소스 그룹
- C. container1
- D. 구독

**도메인:** Implement and manage storage

**정답:** C

**해설:** Blob 데이터 plane 역할은 컨테이너 수준까지 범위를 좁힐 수 있어 **container1**에 직접 할당하는 것이 맞습니다.

---

### 문제 7
구독에 특정 Azure 리전만 허용하는 Deny Policy가 할당되어 있습니다. TestRG는 영구적으로 평가에서 제외하고, 별도 Exemption 없이 구현하려면 할당의 무엇을 설정합니까?

- A. notScopes
- B. enforcementMode
- C. Policy exemption
- D. resourceSelectors

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** Policy 할당의 **notScopes**에 TestRG를 넣으면 해당 RG는 할당 평가에서 제외됩니다. Exemption은 기간·추적이 필요한 예외에 더 적합합니다.

---

### 문제 8
App Service 무료 관리형 인증서(App Service managed certificate)로 사용자 지정 도메인에 HTTPS를 구성할 때 알려진 제한은?

- A. 와일드카드 도메인 미지원
- B. IP 기반 SSL만 가능
- C. 90일마다 수동 갱신 필요
- D. Key Vault에 인증서 저장 필수

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 무료 관리형 인증서(managed certificate)는 **와일드카드(`*`) 도메인을 지원하지 않습니다.** 정답은 A입니다.

- **SNI SSL만 지원:** 무료 관리형 인증서는 SNI SSL 바인딩만 지원합니다. IP 기반 SSL(전용 IP 필요, 추가 비용)은 지원하지 않습니다. 따라서 B는 제한이 아니라 사실과 반대입니다.
- **요금제 제한:** App Service 플랜이 **Basic 이상**(Basic, Standard, Premium, Isolated)이어야 합니다. Free, Shared 플랜에서는 사용할 수 없습니다.
- **기타 제한:** 인증서를 내보낼 수 없고, App Service Environment(ASE)에서는 사용할 수 없습니다. 루트 도메인(apex)은 A 레코드, 서브도메인은 `azurewebsites.net`을 가리키는 CNAME을 설정해야 합니다.
- **C, D가 틀린 이유:** 갱신은 자동으로 이뤄지며, Key Vault에 저장할 필요가 없습니다.

---

### 문제 9
GPv1 스토리지 계정 storage1에 Blob용 Private Endpoint를 만들 계획입니다. **가장 먼저** 수행해야 할 작업은?

- A. General Purpose v2로 업그레이드
- B. Private DNS Zone 생성
- C. VNet에 스토리지 service endpoint 구성
- D. 공용 네트워크 액세스 비활성화

**도메인:** Implement and manage storage

**정답:** A

**해설:** Private Endpoint는 **GPv2**(또는 Blob 전용) 계정에서 지원됩니다. GPv1은 먼저 업그레이드해야 합니다.

---

### 문제 10
가용성 집합에 fault domain 2, update domain 10으로 VM 15대를 배치했습니다. 플랫폼 유지보수 시 동시에 재부팅될 수 있는 VM은 최대 몇 대입니까?

- A. 8
- B. 15
- C. 2
- D. 5

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Update domain은 한 번에 하나씩 갱신됩니다. VM 15대를 UD 10개에 분산하면 한 UD당 최대 2대이므로 동시 불가는 **2대**입니다.

---

### 문제 11
커스텀 RBAC 역할을 만들어 블로브 **데이터 읽기**만 허용하고 스토리지 계정 관리(제어 plane) 작업은 막으려 합니다. 데이터 읽기 권한을 넣을 속성은?

- A. NotActions
- B. Actions
- C. DataActions
- D. AssignableScopes

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 스토리지 데이터 plane 작업은 **DataActions**에 정의합니다. Actions는 계정·컨테이너 관리 같은 제어 plane에 해당합니다.

---

### 문제 12
Application Gateway path 규칙에 `/api/*`, `/web/*`만 등록되어 있습니다. 요청 경로가 `/reports/data`일 때 트래픽이 가는 곳은?

- A. 404 응답
- B. 기본(default) 백엔드 풀
- C. APIPool(첫 번째 규칙)
- D. WebPool(라운드 로빈)

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** Application Gateway의 URL 경로 맵(path map)에는 **기본 백엔드 풀(default backend pool)**이 있습니다. 어떤 경로 규칙에도 맞지 않는 요청은 이 기본 풀로 전달됩니다.

- **기본 백엔드 풀이란?** 특정 경로가 아니라 **서버 묶음(백엔드 풀)** 입니다. 실제 웹 서버 VM이나 App Service 같은 대상들이 모인 그룹이고, 경로 규칙에 맞지 않는 요청을 받을 그룹으로 미리 지정해 둔 것입니다. 예를 들어 `DefaultPool`(VM 2대)이 기본 풀이라면, `/reports/data`는 `DefaultPool`의 서버로 갑니다. 경로(`/api/*` 등)는 규칙 쪽에 있고, 기본 풀에는 경로가 없습니다.
- **A가 틀린 이유:** 404는 Application Gateway가 자동으로 반환하는 응답이 아닙니다. 기본 백엔드 풀을 설정했다면 그쪽으로 요청이 전달됩니다.
- **C가 틀린 이유:** `/api/*`는 `/api`로 시작하는 경로에만 맞습니다. `/reports/data`는 맞지 않습니다.
- **D가 틀린 이유:** 라운드 로빈은 같은 풀 안에서 서버를 나눠 쓰는 방식입니다. 경로가 맞지 않을 때 풀을 고르는 기준이 아닙니다.

---

### 문제 13
스토리지 SAS에 IP 주소 제한을 설정할 때 허용되는 주소 유형은?

- A. IPv4 공인 주소만
- B. VNet 사설 IPv4
- C. IPv6 공인 주소만
- D. IPv4·IPv6 공인 주소 모두

**도메인:** Implement and manage storage

**정답:** A

**해설:** SAS IP 필터는 **IPv4 공인 IP**만 지원합니다. 사설 주소나 IPv6만으로는 제한할 수 없습니다.

---

### 문제 14
Azure File Sync 클라우드 계층화를 쓰며 온프레미스 NTFS 클러스터 크기가 4 KiB입니다. 계층화할 수 있는 **최소** 파일 크기는?

- A. 64 KiB
- B. 4 KiB
- C. 8 KiB
- D. 제한 없음

**도메인:** Implement and manage storage

**정답:** C

**해설:** 계층화되는 최소 파일 크기는 **클러스터 크기의 2배**이며, 최소 8 KiB입니다. 즉 max(2×클러스터 크기, 8 KiB)입니다. 4 KiB 클러스터이면 2×4 = 8 KiB이므로 **8 KiB** 이상 파일이 계층화됩니다.

- **클러스터 크기란?** 디스크에 파일을 저장할 때 할당하는 최소 단위입니다. 파일이 이 단위의 배수가 아니면 다음 배수까지 공간을 차지합니다.
- **8 KiB 최소값이 있는 이유:** 아주 작은 파일(1~4 KiB)은 NTFS가 디스크 클러스터 대신 MFT 레코드 안에 직접 저장하기도 합니다. 계층화하면 파일 자리에 남는 리파스 포인트(reparse point, 계층화된 파일을 가리키는 표식)가 한 클러스터를 차지하므로, 이런 작은 파일을 계층화하면 절약되는 공간이 없습니다.
- **다른 클러스터 크기 예시:** 클러스터 16 KiB면 최소 32 KiB, 클러스터 400 KiB면 최소 800 KiB입니다. (NTFS 기본 클러스터 크기는 2의 거듭제곱이라 400 KiB는 실제로는 쓰지 않는 값이지만, 계산 방식은 같습니다.)

---

### 문제 15
ARM에서 **연결(linked) 템플릿**을 배포할 때 사용할 수 있는 배포 모드는?

- A. Incremental과 Complete 모두
- B. Incremental만
- C. Complete만
- D. Validation만

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Linked 템플릿은 보안·일관성상 **Incremental** 배포만 지원합니다.

---

### 문제 16
NSG에 Rule1(우선순위 200) Allow SSH from 10.0.0.0/24, Rule2(우선순위 100) Deny SSH from Any가 있습니다. 10.0.0.5에서 SSH 시도 시 결과는?

- A. 규칙 충돌로 연결 실패
- B. Rule1이 뒤에서 허용
- C. Rule2가 우선순위가 높아 거부
- D. Allow가 Deny보다 항상 우선해 허용

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 낮은 숫자가 먼저 평가됩니다. 우선순위 **100**인 Deny가 먼저 적용되어 SSH는 **거부**됩니다.

---

### 문제 17
Blob 스토리지 Private Endpoint용으로 연결할 Private DNS Zone 이름은?

- A. blob.core.windows.net
- B. privatelink.vnet1.blob.core.windows.net
- C. privatelink.blob.core.windows.net
- D. privatelink.storage.azure.com

**도메인:** Implement and manage storage

**정답:** C

**해설:** Blob PE의 표준 Private DNS Zone은 **`privatelink.blob.core.windows.net`** 입니다.

---

### 문제 18
Azure Site Recovery에서 장애 조치 후 **커밋(commit)** 을 실행하면 해당 VM에 대해 어떤 일이 일어납니까?

- A. 원본 VM이 자동 삭제됨
- B. 보조→원본 방향 복제가 자동 재개됨
- C. 해당 VM의 Site Recovery 복구 시점이 모두 삭제됨
- D. 같은 대상 지역으로 추가 failover 가능 상태가 됨

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** Failover **commit**은 복구를 확정하며, 해당 VM의 **복구 시점(recovery points)이 삭제**됩니다.

---

### 문제 19
스토리지 수명 주기 정책으로 블로브를 Archive 계층으로 자동 전환합니다. 정책이 적용되는 블로브 유형은?

- A. Page blob만
- B. Block blob만
- C. 둘 다 불가
- D. Page blob과 Block blob 모두

**도메인:** Implement and manage storage

**정답:** B

**해설:** Archive로의 계층 변경(수명 주기)은 **block blob**에만 적용됩니다.

---

### 문제 20
Site Recovery에서 장애 조치된 VM에 **reprotect**(역방향 보호)를 설정하기 전에 확인해야 할 VM 상태는?

- A. Failover committed
- B. Mobility agent 수동 재설치 완료
- C. 보조 지역에 새 Recovery Services Vault 생성
- D. 캐시 스토리지 삭제 후 재생성

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Reprotect 전에는 장애 조치가 **commit**된 상태여야 합니다.

---

### 문제 21
Basic SKU Azure Container Registry를 Premium으로 올려 geo-replication을 쓰려 합니다. 적절한 Azure CLI 명령은?

- A. `az acr update --name ACR1 --sku Premium`
- B. `az acr create --name ACR1 --sku Premium`
- C. `az acr upgrade --name ACR1 --tier Premium`
- D. `az acr config set --name ACR1 --sku Premium`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 기존 레지스트리 SKU 변경은 **`az acr update --sku Premium`** 으로 합니다.

---

### 문제 22
Azure Backup으로 Azure Files 공유를 백업할 때, 하루에 예약할 수 있는 백업 횟수 **최대**는?

- A. 12
- B. 24
- C. 4
- D. 6

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Azure Files 백업은 하루 최대 **6회**까지 스케줄할 수 있습니다.

---

### 문제 23
구독에 RBAC 역할 할당이 3,900개입니다. 50명 사용자에게 Reader를 주되 할당 개수를 최소화하려면 어떻게 합니까?

- A. 보안 그룹에 Reader 한 번 할당
- B. 기존 할당을 먼저 대량 제거
- C. 사용자 50명에게 각각 Reader 할당
- D. Reader와 그룹을 합친 커스텀 역할 생성

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 그룹에 **한 번** 할당하면 할당 1개만 추가됩니다. 구독 한도 4,000개 안에 여유가 있습니다.

---

### 문제 24
Standard Load Balancer에서 여러 LB 규칙이 **같은 백엔드 포트**를 쓰면서, 백엔드 VM이 수신 패킷의 **목적지 IP를 프론트엔드 IP로 유지**해야 합니다. 필요한 설정은?

- A. HA Ports
- B. TCP Reset on idle
- C. Outbound rules
- D. Floating IP

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** **Floating IP**를 켜면 목적지 IP가 프론트엔드 IP로 유지되며, 동일 백엔드 포트를 여러 규칙에서 공유할 수 있습니다.

- **기본 동작:** Floating IP를 끄면 LB는 패킷의 목적지 IP를 프론트엔드 IP에서 백엔드 VM의 IP로 바꿉니다. 그래서 VM은 프론트엔드 IP로 온 패킷을 자기 것으로 인식하지 못할 수 있습니다.
- **Floating IP를 켜면:** 목적지 IP가 프론트엔드 IP 그대로 VM에 도착합니다. VM의 루프백 어댑터에 프론트엔드 IP를 추가해 두면 VM이 이 패킷을 받아 처리할 수 있습니다. 이 방식을 DSR(Direct Server Return)이라고도 합니다.
- **같은 백엔드 포트를 여러 규칙에서 쓸 수 있는 이유:** 규칙마다 **프론트엔드 IP**가 다르면, 백엔드 포트가 같아도 요청이 어떤 IP로 들어왔는지로 규칙을 구분할 수 있습니다. 이때 VM이 목적지 IP를 봐야 구분할 수 있으므로 Floating IP가 필요합니다. 프론트엔드 포트는 규칙마다 같을 수도, 다를 수도 있습니다. 대표 사례는 SQL Server Always On 가용성 그룹 리스너입니다.
- **다른 보기가 틀린 이유:** HA Ports는 모든 포트를 하나의 규칙으로 묶는 기능이며, 목적지 IP 유지 기능이 아닙니다. TCP Reset on idle은 유휴 연결을 정리하는 설정입니다. Outbound rules는 VM이 나갈 때(아웃바운드) 쓰는 SNAT 설정입니다.

---

### 문제 25
Azure Monitor Workbook에서 구독 전체 리소스 인벤토리와 리소스 메타데이터를 조회하는 데이터 소스로 적합한 것은?

- A. JSON
- B. Azure Resource Graph
- C. Azure Monitor Logs
- D. Azure Monitor Metrics

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 대규모 리소스 목록·메타데이터 질의에는 **Azure Resource Graph**가 적합합니다.

---

### 문제 26
Basic 요금제 App Service에 배포 슬롯(blue-green)을 사용하려 합니다. 슬롯을 만들기 **전에** 해야 할 작업은?

- A. 프로덕션 슬롯에 auto swap 설정
- B. Standard 이상으로 Scale up
- C. Traffic routing(가중치) 설정
- D. staging 슬롯 먼저 생성

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 배포 슬롯은 **Standard 이상** App Service에서만 지원되므로 먼저 Scale up이 필요합니다.

---

### 문제 27
Entra ID에서 Windows 11 디바이스를 규칙에 따라 자동으로 멤버십에 넣으려 합니다. 사용할 그룹 유형·멤버십 조합은?

- A. Microsoft 365 + Dynamic Device
- B. Security + Assigned
- C. Microsoft 365 + Dynamic User
- D. Security + Dynamic Device

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 디바이스 기준 동적 멤버십은 **Security 그룹**의 **Dynamic Device** 규칙으로 구성합니다.

---

### 문제 28
단일 ACR에서 Team A만 `team-a/app1` 리포지토리에 push/pull 하게 제한하려 합니다. 적합한 기능은?

- A. Contributor 서비스 주체
- B. 레지스트리 전체 AcrPull
- C. 팀별 별도 ACR 생성
- D. Repository-scoped tokens + scope map

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** **리포지토리 범위 토큰(repository-scoped token)**과 **scope map**으로 저장소 단위 권한을 세밀하게 줄 수 있습니다.

- **문제가 묻는 것:** ACR 하나 안에 `team-a/app1`, `team-b/app2` 같은 리포지토리가 여러 개 있을 때, Team A에게는 `team-a/app1`만 push/pull 하도록 허용하는 방법입니다.
- **Scope map이란?** "어떤 리포지토리에 어떤 작업을 허용하는가"를 적어 둔 권한 목록입니다. 예: `team-a/app1`에 `content/read`(pull), `content/write`(push)를 허용합니다.
- **토큰(token)이란?** scope map에 연결되는 로그인 자격 증명입니다. 토큰 이름과 비밀번호를 만들어 Team A에게 주면, `docker login`으로 로그인한 뒤 scope map에 적힌 리포지토리에만 접근할 수 있습니다. 비밀번호에는 만료일을 설정할 수 있습니다.
- **요금제:** 리포지토리 범위 토큰은 Basic, Standard, Premium 모든 레지스트리에서 쓸 수 있습니다. 다만 토큰과 scope map의 개수 한도는 요금제마다 다릅니다.
- **A가 틀린 이유:** Contributor는 레지스트리 전체를 관리할 수 있는 권한이라 범위가 너무 넓습니다.
- **B가 틀린 이유:** AcrPull은 레지스트리 전체 리포지토리를 pull 할 수 있고, push 권한은 없습니다. 특정 리포지토리만 제한할 수 없습니다.
- **C가 틀린 이유:** 팀별로 ACR을 따로 만들면 목적은 달성되지만 비용과 관리가 늘어납니다. 문제는 **단일 ACR**을 유지하라는 조건입니다.

---

### 문제 29
Azure Service Health의 **Health History**(이미 해결된 서비스 이벤트 기록)를 포털에서 조회할 수 있는 기간은?

- A. 365일
- B. 30일
- C. 180일
- D. 90일

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** Service Health **Health History**는 포털에서 **90일** 동안 조회할 수 있습니다.

---

### 문제 30
Azure Files SMB 공유에서 파일 읽기·쓰기·삭제는 가능하지만 NTFS ACL 변경은 불가하게 하려 합니다. 할당할 역할은?

- A. Storage File Data SMB Share Reader
- B. Storage Account Contributor
- C. Storage File Data SMB Share Elevated Contributor
- D. Storage File Data SMB Share Contributor

**도메인:** Implement and manage storage

**정답:** D

**해설:** **SMB Share Contributor**는 데이터 R/W/D를 허용하고, ACL 변경은 **Elevated Contributor** 권한입니다.

---

### 문제 31
Free(F1) App Service에 사용자 지정 도메인과 SSL을 연결하려 합니다. **가장 먼저** 필요한 작업은?

- A. 최소 Basic 요금제로 Scale up
- B. App Service Certificate 구매
- C. Key Vault 생성
- D. CNAME 레코드만 추가

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 사용자 지정 도메인·SSL 바인딩은 **Basic 이상** 요금제에서 지원됩니다.

---

### 문제 32
NSG 사용자 정의 규칙 중 **가장 먼저 평가**되는 규칙의 우선순위(priority) 숫자는?

- A. 100
- B. 65500
- C. 1
- D. 4096

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 사용자 정의 규칙 priority는 100~4096이며, **100**이 가장 높은 우선순위(먼저 평가)입니다.

---

### 문제 33
ASG-Web에 Subnet1의 NIC가 이미 연결되어 있습니다. **같은 VNet**의 Subnet2에 있는 NIC도 이 ASG에 추가할 수 있습니까?

- A. 아니요 — 같은 서브넷의 NIC만 가능
- B. 예 — 공인 IP가 있을 때만
- C. 예 — 같은 VNet이면 서브넷이 달라도 가능
- D. 아니요 — ASG당 NIC 10개 한도

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** ASG는 **동일 VNet** 안의 여러 서브넷 NIC를 함께 묶을 수 있습니다.

---

### 문제 34
리전 단일(비영역) VM을 **같은 리전의 가용성 영역**으로 옮기되 관리 부담을 최소화하려 합니다. 권장 방법은?

- A. 포털 Availability + scaling에서 AZ로 이동
- B. Azure Resource Mover로 다른 리전 이동
- C. VM 삭제 후 가용성 집합에 재생성
- D. Backup에서 가용성 집합으로 복원

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 지원되는 VM은 포털 **Availability + scaling**에서 동일 리전 **가용성 영역**으로 이동할 수 있습니다.

- **문제가 묻는 것:** 지금 영역 없이 만들어진 VM을, 같은 리전 안의 가용성 영역(Availability Zone)에 배치하려고 합니다. 리전을 바꾸는 것이 아니라 **같은 리전 안에서 영역만 옮기는** 상황입니다. 관리 부담을 줄이라는 조건이 있으므로 직접 다시 만드는 방법보다 기존 VM을 옮기는 방법이 좋습니다.
- **가용성 영역이란?** 같은 리전 안에서 전력과 네트워크가 독립된 데이터센터 묶음입니다. VM을 여러 영역에 나눠 두면 한 데이터센터에 장애가 나도 다른 영역의 VM은 살아 있습니다.
- **정답 A가 맞는 이유:** VM의 **Availability + scaling** 메뉴에서 지원되는 VM을 같은 리전의 영역으로 옮길 수 있습니다. 포털에서 클릭 몇 번으로 처리되므로 관리 부담이 가장 적습니다.
- **B가 틀린 이유:** Azure Resource Mover는 VM을 **다른 리전**으로 옮길 때 씁니다. 같은 리전 안의 영역 이동에는 쓰지 않습니다.
- **C가 틀린 이유:** VM을 삭제하고 다시 만드는 방법은 설정과 디스크를 다시 맞춰야 해서 관리 부담이 큽니다. 또한 가용성 집합(Availability Set)은 영역이 아니라 같은 데이터센터 안의 장애 도메인을 나누는 기능입니다. 영역 배치와는 다릅니다.
- **D가 틀린 이유:** Backup은 데이터를 복원하는 기능입니다. 복원 대상에 가용성 집합을 고르는 방식은 영역 이동 방법이 아닙니다.

---

### 문제 35
스토리지 계정에 **Storage Blob Data Contributor**만 있어 Azure Portal에서 컨테이너 목록이 보이지 않습니다. 포털 탐색까지 가능하게 추가할 역할은?

- A. Shared Key로 직접 액세스
- B. 구독 범위 Storage Account Contributor
- C. 컨테이너 범위 Storage Blob Data Owner
- D. 스토리지 계정 범위 Reader

**도메인:** Implement and manage storage

**정답:** D

**해설:** 데이터 plane 역할만으로는 ARM 리소스 트리가 보이지 않습니다. **Reader**(관리 plane 조회)를 추가하면 포털에서 계정·컨테이너를 탐색할 수 있습니다.

---

### 문제 36
테넌트의 모든 구독·리소스 그룹에 공통 태그를 강제하는 Policy **정의**를 한곳에 두려 합니다. 정의를 저장하기 적합한 범위는?

- A. Azure AD 테넌트 루트
- B. Management group
- C. 단일 Resource group
- D. 구독마다 동일 정의를 개별 생성

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 여러 구독에 재사용할 Policy 정의는 **관리 그룹**(또는 구독)에 저장하고 하위로 할당하는 것이 일반적입니다.

---

### 문제 37
동적 그룹 멤버가 사용자 계정 2,000명입니다. 멤버십이 동작하려면 라이선스 측면에서 필요한 것은?

- A. 전원 Microsoft Entra ID Free
- B. 전원 P2
- C. 멤버 사용자마다 P1 **2,000개**
- D. 관리자 한 명만 P1

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 사용자 기준 동적 그룹의 **멤버 사용자**마다 **Entra ID P1**(이상) 라이선스가 필요합니다.

---

### 문제 38
스토리지 계정 키 대신 Microsoft Entra ID 자격 증명으로 만드는 SAS 형태는?

- A. Service SAS
- B. User delegation SAS
- C. Service SAS + stored access policy
- D. Account SAS

**도메인:** Implement and manage storage

**정답:** B

**해설:** **User delegation SAS**는 Entra ID 기반 서명으로 키 노출 없이 제한된 Blob 액세스를 줄 수 있습니다.

---

### 문제 39
태그를 지원하지 않는 리소스 유형은 Policy 평가에서 제외하고 싶습니다. Policy 정의의 **mode**는?

- A. Indexed
- B. Disabled
- C. All
- D. None

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** **Indexed** 모드는 태그·위치를 지원하는 리소스 유형만 평가 대상으로 합니다.

---

### 문제 40
한 서브넷에 App Service **VNet 통합(서브넷 위임)** 과 **SQL Private Endpoint**를 같이 두려 합니다. 권장 구성은?

- A. PE 전용 **별도 서브넷** 생성
- B. PE 생성 후 위임 제거
- C. Service endpoint로 위임 대체
- D. 위임 서브넷에서 PE network policies만 사용

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 위임된 서브넷에는 PE를 함께 두기 어렵습니다. PE는 **별도 비위임 서브넷**에 배치합니다.

---

### 문제 41
스토리지 계정에서 키 회전 알림(리마인더) 버튼이 비활성(회색)입니다. 버튼을 쓰려면 **먼저** 해야 할 일은?

- A. 액세스 키를 key1·key2 **각각 최소 한 번** 재생성
- B. Premium 성능 계층으로 업그레이드
- C. Shared Key 액세스 비활성화
- D. Key Vault 통합 구성

**도메인:** Implement and manage storage

**정답:** A

**해설:** 회전 알림은 **keyCreationTime**이 있어야 동작합니다. 각 키를 한 번씩 재생성해 타임스탬프를 만듭니다.

---

### 문제 42
동적 그룹 규칙에서 부서 속성이 Sales, Marketing, Finance 중 하나인 사용자를 포함하려 합니다. 가장 효율적인 연산자는?

- A. `-like`
- B. `-match`
- C. `-in`
- D. `-contains`

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 여러 값 중 하나와 일치할 때는 **`user.department -in ['Sales','Marketing','Finance']`** 형태가 간결합니다.

---

### 문제 43
관리 ID가 리소스 속성과 RBAC 역할 할당을 **조회만** 하고 변경은 하지 못하게 하려 합니다. 할당할 역할은?

- A. Contributor
- B. RBAC Administrator
- C. Reader
- D. User Access Administrator

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **Reader**는 리소스 메타데이터와 역할 할당을 읽기만 하며 쓰기 권한이 없습니다.

---

### 문제 44
Azure Monitor 메트릭 경고의 심각도(severity) 중 **가장 높은** 수준은?

- A. Sev0
- B. Critical
- C. Sev4
- D. Sev1

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** 메트릭 경고 심각도는 Sev0이 **가장 높고**, Sev4가 가장 낮습니다.

---

### 문제 45
SQL Server VM의 **트랜잭션 로그 전용** 데이터 디스크에 권장하는 host caching 설정은?

- A. ReadWrite
- B. WriteOnly
- C. None
- D. ReadOnly

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** SQL 트랜잭션 로그 디스크에는 캐싱을 끈 **None**이 권장됩니다.

---

### 문제 46
Bicep 배포에서 같은 리소스 그룹에 **이미 존재하는** 스토리지 계정을 참조하려 합니다. 올바른 선언은?

- A. `= { existing: true name: '...' }`
- B. `existing = { name: '...' }`
- C. `var stg = resourceId(...)`
- D. `reference = { name: '...' }`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 기존 리소스는 **`resource ... existing = { name: '...' }`** 로 선언합니다.

---

### 문제 47
ACR에서 이미지 push·pull은 가능하지만 이미지 삭제나 레지스트리 설정 변경은 막으려 합니다. 할당할 역할은?

- A. AcrPush
- B. AcrDelete
- C. Contributor
- D. AcrPull

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** **AcrPush**는 push와 pull을 허용하지만 삭제·레지스트리 관리 권한은 포함하지 않습니다.

---

### 문제 48
Microsoft Graph로 B2B 초대를 보냈는데 아직 수락하지 않은 게스트 사용자입니다. 초대 대기 상태를 나타내는 속성은?

- A. identities
- B. externalUserState
- C. onPremisesSyncEnabled
- D. userType

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **`externalUserState`**(예: PendingAcceptance)로 외부 사용자 초대·수락 상태를 확인합니다.

---

### 문제 49
여러 Policy 정의를 한 세트로 묶고, 공통 매개 변수를 한 번에 전달해 할당하려 합니다. 만들 것은?

- A. 규칙 여러 개가 들어 있는 단일 Policy 정의만
- B. MG inheritance 설정만
- C. Policy initiative + initiative parameters
- D. 동일 매개 변수로 Policy 할당을 여러 번

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **Policy initiative(정책 이니셔티브)** 에 정의를 묶고 **initiative parameters**로 공통 값을 전달합니다.

---

### 문제 50
VM NIC에 NSG2가, NIC가 속한 서브넷에 NSG1이 연결되어 있습니다. 인터넷에서 VM의 HTTPS(443)로 접속하려면?

- A. NSG2만 443 허용이면 됨
- B. NSG1과 NSG2 **둘 다** 인바운드에서 443 허용
- C. 둘 중 하나만 허용하면 됨
- D. NSG1만 443 허용이면 됨

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 인바운드는 **서브넷 NSG → NIC NSG** 순으로 평가되며, **둘 다** 해당 트래픽을 허용해야 합니다.

---

### 문제 51
Global Administrator 역할 사용자가 셀프 서비스 암호 재설정(SSPR)을 할 때 **사용할 수 없는** 인증 방법은?

- A. Mobile phone
- B. Microsoft Authenticator
- C. Email
- D. Security questions

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 관리자 계정의 SSPR에서는 **보안 질문(security questions)** 을 인증 방법으로 쓸 수 없습니다.

---

### 문제 52
Blob 컨테이너 soft delete가 켜져 있습니다. 삭제된 컨테이너와 **같은 이름**으로 새 컨테이너를 만든 뒤, soft-deleted 원본을 복구하려면?

- A. soft-deleted가 새 컨테이너를 자동 덮어씀
- B. **새 컨테이너를 삭제한 뒤** 원본 이름으로 복구
- C. blob soft delete로 개별 복구
- D. 다른 이름으로만 soft-deleted 복구 가능

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 이름이 충돌하면 먼저 **새 컨테이너를 삭제**해야 soft-deleted 컨테이너를 원래 이름으로 복구할 수 있습니다.

---

### 문제 53
VNet 시스템 경로 10.0.0.0/16, UDR 10.0.0.0/24 → Virtual appliance, BGP 10.0.0.0/24 → Virtual network gateway가 있습니다. 목적지 10.0.0.50의 next hop은?

- A. Virtual network gateway
- B. Virtual network
- C. Internet
- D. Virtual appliance

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 목적지 10.0.0.50은 `10.0.0.0/16`, `10.0.0.0/24` 두 경로에 모두 포함됩니다. Azure는 더 구체적인(prefix가 긴) 경로를 먼저 쓰므로 `/24`가 선택되고, 같은 `/24`에서는 **UDR이 BGP보다 우선**하므로 **Virtual appliance**로 갑니다.

- **CIDR 표기 읽는 법:** `10.0.0.0/16`에서 `/16`은 앞의 16비트가 고정이라는 뜻입니다. 나머지 비트가 주소를 나타냅니다. 숫자가 작을수록 주소 범위가 넓습니다.
  - `10.0.0.0/16`: 앞 16비트(10.0)가 고정 → 10.0.0.0 ~ 10.0.255.255 (약 65,536개 주소)
  - `10.0.0.0/24`: 앞 24비트(10.0.0)가 고정 → 10.0.0.0 ~ 10.0.0.255 (256개 주소)
  - `10.0.0.0/32`: 주소 전체가 고정 → 10.0.0.0 한 개뿐
- **포함 관계:** `/24` 범위(10.0.0.0~10.0.0.255)는 `/16` 범위 안에 들어 있습니다. 그래서 10.0.0.50은 두 경로에 모두 속합니다.
- **longest prefix match:** 여러 경로에 맞으면 prefix가 가장 긴 경로(가장 좁은 범위)를 고릅니다. 여기서는 `/24`입니다.
- **UDR과 BGP가 같은 `/24`일 때:** 우선순위는 **UDR > BGP > 시스템 경로**입니다. 그래서 BGP가 `/24`를 Virtual network gateway로 알려 줘도 UDR의 Virtual appliance가 선택됩니다.
- **보기별 정리:**
  - A. Virtual network gateway: BGP 경로의 next hop입니다. 같은 `/24`에서 UDR에 밀립니다.
  - B. Virtual network: 시스템 경로(`/16`)의 next hop입니다. 더 구체적인 `/24` 경로가 있으므로 선택되지 않습니다.
  - C. Internet: 이 문제에 나온 경로에는 없습니다.
  - D. Virtual appliance: UDR의 next hop이며 정답입니다.

---

### 문제 54
구독 Sub1은 MG-Finance 아래에 있으며, Sub1의 **Owner** 권한은 MG-Finance에서 **상속**받은 것입니다. Sub1을 MG-IT로 옮기려고 합니다. 이때 **MG-IT**에 대해 나에게 필요한 권한은 무엇입니까?

- A. MG-IT에 대한 Contributor 권한만 있으면 된다
- B. MG-IT에 대한 권한은 필요 없고, Sub1의 Owner 권한만 있으면 된다
- C. MG-IT가 루트 관리 그룹(Root MG)이어야 한다
- D. MG-IT에 대한 Owner 권한이 있어야 한다

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 구독을 옮기려면 **어딘가에 Owner가 있어야** 합니다. Owner를 MG-Finance에서 **상속**받았으므로, 대상 MG(MG-IT)에도 **Owner**가 있어야 합니다.

- **규칙 요약:**
  - Owner가 **구독에 직접** 있으면 → 대상 MG는 **Contributor**여도 됩니다.
  - Owner가 **원본 MG 상속**뿐이면 → 대상 MG에도 **Owner**가 있어야 합니다. (이동하면 상속이 끊김)
- **A:** Contributor만 있으면 이동 후 Owner를 잃으므로 틀립니다.
- **B:** 대상 MG에 대한 권한도 필요하므로 틀립니다.
- **C:** MG-IT가 루트일 필요는 없으므로 틀립니다.

---

### 문제 55
Azure Container Instances를 VNet의 Subnet1에 배포하려 합니다. 배포 **전에** 서브넷에서 필수로 해야 할 구성은?

- A. Subnet1을 `Microsoft.ContainerInstance/containerGroups`에 **위임**
- B. NSG 인바운드 규칙만 추가
- C. Container Instance service endpoint
- D. VNet private endpoint 생성

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** VNet에 ACI를 넣으려면 서브넷을 **`Microsoft.ContainerInstance/containerGroups`에 위임**해야 합니다.

---

### 문제 56
Azure Service Health 알림에 연결하는 Action group의 **지역(location)** 은?

- A. Global
- B. 리소스가 있는 아무 지역
- C. 구독 기본 지역
- D. 모니터 대상 리소스와 동일 지역

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Service Health용 Action group은 **Global** 리전에 만들어야 합니다.

---

### 문제 57
Azure Firewall에서 Network rule collection(우선순위 100)과 Application rule collection(우선순위 200)이 모두 TCP 443 트래픽과 매칭됩니다. 실제 평가 순서는?

- A. Application이 443이라 먼저
- B. **규칙 유형상 Network가 Application보다 먼저** (숫자 우선순위와 무관)
- C. 두 규칙을 동시에 적용
- D. priority 100인 Network만 적용

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** Azure Firewall은 **DNAT → Network → Application** 순서로 유형별로 먼저 평가합니다. 이 순서는 숫자 priority와 상관없이 고정입니다. 숫자 priority는 같은 유형 안에서만 순서를 정합니다.

- **이 문제에서 일어나는 일:** Network 규칙(100)이 먼저 평가되고, TCP 443과 맞으면 바로 허용됩니다. 규칙은 맞는 것을 찾으면 멈추므로(terminating), Application 규칙(200)은 평가되지 않습니다.
- **A가 틀린 이유:** 443이라고 Application 규칙이 먼저 평가되지 않습니다. Application 규칙은 Network 규칙에 맞지 않을 때 평가됩니다.
- **C가 틀린 이유:** 규칙은 동시에 적용되지 않습니다. 처음 맞는 규칙에서 멈춥니다.
- **D가 틀린 이유:** 결과만 보면 Network 규칙이 적용되는 것은 맞습니다. 하지만 이유는 priority 100이어서가 아니라 Network 유형이 Application보다 먼저이기 때문입니다.

---

### 문제 58
App Service에 여러 사용자 지정 도메인을 **같은 공용 IP**에 바인딩하고 도메인마다 다른 SSL 인증서를 씁니다. 필요한 TLS 바인딩 유형은?

- A. IP-based SSL
- B. Client certificate authentication
- C. Mutual TLS
- D. SNI SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 동일 IP에서 호스트별 인증서를 쓰려면 **SNI SSL**이 필요합니다.

---

### 문제 59
커스텀 역할에 Actions `Microsoft.CostManagement/*`, NotActions `Microsoft.CostManagement/exports/delete`가 있습니다. 이 역할 사용자가 할 수 있는 작업은?

- A. exports/delete만 가능
- B. Cost Management 전반 가능, exports 삭제만 제외
- C. exports 삭제 포함 Cost Management 전부
- D. NotActions 때문에 Cost Management 전부 불가

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **Actions에서 NotActions를 뺀** 권한이 적용되므로 exports **삭제**만 제외한 Cost Management 작업이 가능합니다.

---

### 문제 60
Application Gateway에서 `/images/*`와 `/videos/*`를 서로 다른 백엔드 풀로 보내려 합니다. 적합한 구성은?

- A. Path-based routing + URL path map
- B. Multi-site listener만
- C. Redirect + path rewrite만
- D. Basic rule + 다중 백엔드 풀

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 경로별 백엔드 분기는 **Path-based routing**과 **URL path map**으로 구성합니다.

---

*모의시험 5 한글 정리.*