# AZ-104 Microsoft Azure Administrator Associate — 모의시험 1 (한국어)

원문: Attempt 1 / Results  
형식: 각 문제 바로 아래에 **정답·해설**.

---

### 문제 1
Azure 구독에 VM1이 있습니다. 사용자가 인터넷에서 VM1에 연결하지 못한다고 보고합니다. **어느 NSG 규칙이 트래픽을 차단하는지** 진단해야 합니다. Azure Network Watcher의 어떤 기능을 사용해야 합니까?

- A. Packet capture
- B. IP flow verify
- C. Connection troubleshoot
- D. Next hop

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 특정 5-tuple에 대해 허용/거부와 **어느 NSG 규칙**인지 바로 보여 준다. Packet capture는 패킷 내용, Connection troubleshoot는 경로 진단, Next hop은 라우팅용.

---

### 문제 2
Enhanced 백업 정책으로 보호되는 Azure VM이 있습니다. 정책의 Consistency type이 **Only crash consistent snapshot**입니다. 이 구성의 특징으로 맞는 것은?

- A. 백업은 에이전트 없이 동작하며 VM agent 또는 snapshot 확장이 필요 없다
- B. 먼저 앱 일치 스냅샷을 시도하고 실패 시 crash-consistent로 폴백한다
- C. VM에 pre-script / post-script 구성이 필요하다
- D. VSS를 사용해 스냅샷을 만든다

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Only crash consistent = **에이전트리스**. VM agent/snapshot 확장·VSS·스크립트 없이 디스크 시점만 캡처. 앱 일치 시도 후 폴백은 이 옵션을 끈 기본 동작에 가깝다.

---

### 문제 3
storage1에 Blob 컨테이너와 Azure 파일 공유가 있습니다. VNet에서 둘 다 Private Endpoint로 안전하게 접근하려 합니다. 최소 몇 개의 Private Endpoint가 필요합니까?

- A. 3
- B. 2
- C. 4
- D. 1

**도메인:** Implement and manage storage

**정답:** B

**해설:** 스토리지 **하위 리소스(blob / file …)마다** PE 1개. blob+file → 최소 2개.

---

### 문제 4
Archive 계층 블로브(10GB 미만)를 긴급히 리하이드레이션해야 합니다. 가능한 한 빨리 사용 가능해야 합니다. 어떤 우선순위를 선택해야 합니까?

- A. High priority
- B. Express priority
- C. Immediate priority
- D. Standard priority

**도메인:** Implement and manage storage

**정답:** A

**해설:** 10GB 미만은 보통 1시간 이내. Standard는 최대 약 15시간. Express/Immediate는 없음.

---

### 문제 5
앱이 storage1에 **기본(primary) 액세스 키**로 연결합니다. 키가 유출된 것으로 의심됩니다. **가동 중단 없이** 새 키를 쓰게 하려면 **먼저** 무엇을 해야 합니까?

- A. 앱을 보조(secondary) 액세스 키를 사용하도록 업데이트한다
- B. 기본 액세스 키를 재생성한다
- C. 보조 액세스 키를 재생성한다
- D. 스토리지 계정의 공유 키 인증을 비활성화한다

**도메인:** Implement and manage storage

**정답:** A

**해설:** 먼저 앱을 **secondary**로 바꾼 뒤 primary를 재생성. primary를 먼저 돌리면 즉시 끊김.

---

### 문제 6
여러 스토리지 계정의 리소스 로그를 Log Analytics로 보내며, 진단 설정에서 **범주 그룹**을 쓰려 합니다. 사용 가능한 범주 그룹 두 개를 모두 고른 보기는?

- A. operational 및 administrative
- B. security 및 performance
- C. metrics 및 traces
- D. allLogs 및 audit

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** 진단 설정의 범주 그룹은 **`allLogs`**와 **`audit`**입니다. 나머지 보기의 이름은 진단 설정의 범주 그룹이 아닙니다.

---

### 문제 7
키 만료 정책을 만들려 하는데 포털의 **Set rotation reminder** 버튼이 비활성(회색)입니다. 활성화하려면?

- A. 스토리지 계정 액세스 키를 각각 최소 한 번 회전(재생성)한다
- B. 본인에게 Storage Account Contributor를 할당한다
- C. 블로브 soft delete를 켠다
- D. Defender for Storage를 켠다

**도메인:** Implement and manage storage

**정답:** A

**해설:** `keyCreationTime`이 비어 있으면 회전 알림 버튼이 비활성. 키를 **각각 한 번** 재생성해야 함.

---

### 문제 8
관리 그룹 MG1에 Sub1, Sub2가 있습니다. 사용자에게 MG1 범위로 **Contributor**를 할당했습니다. 역할이 적용되는 범위는?

- A. MG1, Sub1, Sub2 및 두 구독의 모든 RG·리소스
- B. MG1, Sub1, Sub2만 (개별 RG·리소스 제외)
- C. Sub1과 Sub2만 (관리 그룹은 액세스 제어에 쓰이지 않음)
- D. MG1만 (구독으로 상속되지 않음)

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** MG 역할은 하위 **구독·RG·리소스까지** 상속.

---

### 문제 9
SSPR에서 암호 재설정 시 **서로 다른 인증 방법 두 개**로 신원을 확인해야 합니다. **Number of methods required to reset** 값은?

- A. 2
- B. All
- C. 3
- D. 1

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 재설정에 필요한 방법 수는 **1 또는 2**만. 2.

---

### 문제 10
사용자 위임 SAS의 만료를 현재부터 14일로 지정했습니다. 이 토큰의 **최대 유효 기간**은?

- A. 최대 유효 제한 없음
- B. 30일
- C. 14일
- D. 7일

**도메인:** Implement and manage storage

**정답:** D

**해설:** 사용자 위임 키 최대 **7일**. SAS에 14일을 넣어도 키 만료와 함께 무효.

---

### 문제 11
Entra 관리 센터에서 CSV로 사용자를 대량 생성합니다. CSV에 **필수**인 값은?

- A. Name, User principal name, Mail, Department
- B. Object ID, User principal name, Initial password, Account enabled
- C. User principal name, Initial password, Usage location, License assignment
- D. Name, User principal name, Initial password, Block sign in (Yes/No)

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 대량 생성 CSV 필수: **Name, UPN, Initial password, Block sign in**.

---

### 문제 12
Windows Server 2022 VM에서 Custom Script Extension이 실패했습니다. **실행 상세 로그**는 어디에 있습니까?

- A. `C:\Packages\Plugins\Microsoft.Compute.CustomScriptExtension\Downloads\`
- B. `C:\Windows\Temp\CustomScriptExtension\`
- C. `/var/log/azure/Microsoft.Compute.CustomScriptExtension/`
- D. `C:\WindowsAzure\Logs\Plugins\Microsoft.Compute.CustomScriptExtension\`

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Windows CSE **로그**: `C:\WindowsAzure\Logs\Plugins\Microsoft.Compute.CustomScriptExtension\`. Packages 경로는 다운로드/바이너리. Linux는 `/var/log/azure/...`.

---

### 문제 13
외부 파트너에게 컨테이너에 시간 제한 액세스를 주되, **스토리지 계정 키를 재생성하지 않고** 취소할 수 있어야 합니다. 어떤 SAS를 사용해야 합니까?

- A. 저장된 액세스 정책과 연결된 사용자 위임 SAS
- B. 만료가 긴 ad hoc 계정 SAS
- C. 저장된 액세스 정책과 연결된 계정 SAS
- D. 저장된 액세스 정책과 연결된 서비스 SAS

**도메인:** Implement and manage storage

**정답:** D

**해설:** 키 재생성 없이 취소 → **서비스 SAS + 저장된 액세스 정책**. 사용자 위임/계정 SAS는 stored access policy 미지원.

---

### 문제 14
앱이 Entra ID로만 권한 부여하도록 하고, storage1의 **액세스 키 사용을 막되** 사용자 위임 SAS는 허용해야 합니다. 무엇을 해야 합니까?

- A. Allow storage account key access를 Disabled로 설정한다
- B. 키 기반 액세스를 거부하는 Azure Policy를 만든다
- C. 방화벽으로 키 기반 요청을 차단한다
- D. 두 액세스 키를 삭제한다

**도메인:** Implement and manage storage

**정답:** A

**해설:** **Allow storage account key access = Disabled**(Shared Key 비활성). 사용자 위임 SAS(Entra)는 유지. 키 삭제는 불가.

---

### 문제 15
Linux App Service 계획의 App1에 staging 슬롯이 있습니다. staging 배포 후 워밍업되면 **자동으로 프로덕션과 스왑**되게 하려면?

- A. staging을 감시해 스왑을 트리거하는 Logic App을 만든다
- B. Azure Pipelines 또는 GitHub Actions에 배포 후 스왑 단계를 넣는다
- C. staging 슬롯 Configuration → General settings에서 auto swap을 켠다
- D. Premium으로 올려 Linux auto swap을 사용한다

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Linux **auto swap 미지원**. CI/CD에 스왑 단계. 포털 General settings auto swap은 Windows용.

---

### 문제 16
Custom Script Extension으로 약 **75분** 걸리는 PowerShell을 실행합니다. 실행 시간에 대해 맞는 설명은?

- A. 최대 60분이라 실패한다
- B. 확장당 30분이라 스크립트를 나눠야 한다
- C. 최대 90분이므로 성공적으로 완료될 수 있다
- D. 모든 VM 확장은 최대 20분이라 실패한다

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** CSE 타임아웃 **약 90분**(일반 확장 20분 예외). 75분은 OK.

---

### 문제 17
Azure Firewall Premium + Firewall Policy로 아웃바운드 HTTP/S를 특정 FQDN만 허용합니다. **같은 IP로 해석되는 서로 다른 FQDN**을 구별해야 합니다. 어떤 규칙을 사용해야 합니까?

- A. Application rules
- B. FQDN 필터링이 있는 DNAT 규칙
- C. 서비스 태그가 있는 Network rules
- D. FQDN 대상이 있는 Network rules

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 애플리케이션 규칙은 **FQDN/SNI** 기준이라 같은 IP의 다른 이름을 구분. 네트워크 규칙의 FQDN은 해석된 IP 기준이라 구분 못 함. (더 깊은 HTTP Host 검사는 Premium TLS 검사 맥락.)

---

### 문제 18
Windows VM의 **임시 디스크와 디스크 캐시**를 저장 시 암호화해야 하며, **VM CPU를 쓰지 않아야** 합니다. 어떤 암호화를 사용해야 합니까?

- A. 고객 관리 키를 쓰는 서버 쪽 암호화(SSE)
- B. 플랫폼 관리 키를 쓰는 서버 쪽 암호화(SSE)
- C. Azure Disk Encryption (ADE)
- D. Encryption at host (호스트에서의 암호화)

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 임시 디스크·캐시까지, **하이퍼바이저 수준·VM CPU 미사용**. ADE는 OS/BitLocker로 CPU 사용. SSE만으로는 temp/cache 미포함.

---

### 문제 19
AKS에 시스템 노드 풀 하나가 있습니다. 배치 작업용 **Spot 노드 풀**을 추가할 때 요구사항은?

- A. Spot 풀은 System 모드여야 한다
- B. Spot 풀은 최소 3노드여야 한다
- C. Spot 풀은 User 모드여야 한다
- D. Spot 풀은 managed OS 디스크여야 한다

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Spot은 **User** 노드 풀만. System Spot 불가.

---

### 문제 20
루트 관리 그룹에 대한 설명으로 맞는 것은?

- A. 표시 이름은 Global Administrator만 변경할 수 있다
- B. 관리 그룹 사용 전에 수동으로 만들어야 한다
- C. ID가 무작위로 생성된다
- D. 이동하거나 삭제할 수 없다

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 루트 MG는 **이동·삭제 불가**. ID는 테넌트 ID와 동일. 자동 생성.

---

### 문제 21
예산이 **3개월마다** 자동 리셋되어야 합니다. Time Grain 값은?

- A. Annually
- B. Quarterly
- C. BillingMonth
- D. Monthly

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 3개월 리셋.

---

### 문제 22
PowerShell로 새 커스텀 역할을 만들 때, JSON에서 **null로 두어야** 하는 속성은?

- A. Name
- B. IsCustom
- C. AssignableScopes
- D. Id

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 생성 시 Azure가 GUID 발급. AssignableScopes는 필수(null 아님).

---

### 문제 23
부모 Firewall Policy의 위협 인텔리전스가 **Alert and deny**입니다. 자식 정책에서 설정 가능한 TI 모드는?

- A. Off 또는 Alert and deny
- B. Alert only 또는 Alert and deny
- C. Alert and deny만
- D. Off, Alert only, 또는 Alert and deny

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 자식 TI는 부모와 **같거나 더 엄격**. 부모가 Alert and deny면 자식도 그것만.

---

### 문제 24
Azure Service Health **Health History**에서 비활성 이벤트는 얼마나 보관됩니까?

- A. 90일
- B. 180일
- C. 30일
- D. 14일

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Service Health History **90일**.

---

### 문제 25
관리 그룹 계층의 최대 깊이는? (**루트와 구독 레벨은 제외**)

- A. 8
- B. 10
- C. 6
- D. 4

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** MG 깊이 최대 **6**(루트·구독 제외).

---

### 문제 26
회사 소유 Windows **디바이스만** 자동 포함하는 동적 그룹을 만들려면?

- A. Security + Assigned
- B. Microsoft 365 + Dynamic User
- C. Microsoft 365 + Dynamic Device
- D. Security + Dynamic Device

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 디바이스 동적 멤버십 → **Security + Dynamic Device**. M365 그룹은 사용자만.

---

### 문제 27
Standard LB 상태 프로브가 모두 unhealthy입니다. 앱은 정상이고 포트도 맞습니다. NSG가 허용해야 하는 **프로브 원본 IP**는?

- A. 10.0.0.0/8
- B. Internet 서비스 태그
- C. 168.63.129.16
- D. LB 프론트엔드 IP

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 상태 프로브의 원본 IP는 **168.63.129.16**입니다. 이 IP를 NSG에서 허용해야 합니다. (`AzureLoadBalancer` 서비스 태그도 같은 대상을 가리키지만, 이 문항은 IP를 묻습니다.)

---

### 문제 28
East US의 storage1 / share1을 **스냅샷 기반** Azure Backup으로 보호합니다. Recovery Services vault는 어느 지역에 만들어야 합니까?

- A. Azure Files 백업을 지원하는 아무 지역
- B. Central US
- C. East US
- D. West US

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** RSV는 보호 대상과 **같은 지역**(East US).

---

### 문제 29
웹앱이 포트 80에서 동작합니다. 사용자는 앱에 접근하지만 응답을 못 받는다고 합니다. 인바운드 80 허용 NSG는 있습니다. 응답을 위해 아웃바운드 규칙이 필요합니까?

- A. 필요 없다. NSG는 stateful이다
- B. ephemeral 포트 범위 아웃바운드 규칙이 필요하다
- C. AllowInternetOutbound 기본 규칙을 수정해 80을 포함해야 한다
- D. 응답용 포트 80 아웃바운드 규칙이 필요하다

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** NSG는 **stateful**. 허용된 인바운드의 응답은 별도 아웃바운드 불필요.

---

### 문제 30
커스텀 역할: Actions `Microsoft.Storage/*`, NotActions `Microsoft.Storage/storageAccounts/delete`. 같은 범위에 **Storage Account Contributor**도 있습니다. 스토리지 계정을 삭제할 수 있습니까?

- A. 아니요. NotActions가 삭제를 거부한다
- B. 아니요. 커스텀 역할이 먼저 할당되어서
- C. 예. Azure RBAC는 가산(합집합) 모델이다
- D. 아니요. NotActions가 Actions보다 우선한다

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** RBAC **가산**. NotActions는 **그 역할 안에서만** 차감. Contributor가 delete를 주면 삭제 가능. NotActions ≠ Deny.

---

### 문제 31
VNet1(East US) Subnet1에 Microsoft.Sql 서비스 엔드포인트, sqlserver1(West US)에 해당 VNet 규칙이 있습니다. Subnet1 앱이 SQL에 연결되지 않습니다. 가장 유력한 원인은?

- A. Microsoft.Sql SE는 위임된 전용 서브넷이 필요하다
- B. Azure SQL의 서비스 엔드포인트는 **동일 지역** 트래픽에만 적용된다
- C. VNet 규칙에 스토리지 방화벽 설정이 필요하다
- D. SQL용 서비스 엔드포인트 정책이 필요하다

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** Azure SQL SE는 **동일 지역** VNet↔SQL만. East US VNet → West US SQL 불가.

---

### 문제 32
커스텀 역할 JSON `customrole.json`으로 **새** 역할을 만들 CLI 명령은?

- A. `az role definition update --role-definition customrole.json`
- B. `az ad role definition create --role-definition customrole.json`
- C. `az role assignment create --role-definition customrole.json`
- D. `az role definition create --role-definition customrole.json`

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** `az role definition create --role-definition ...`

---

### 문제 33
커스텀 역할 “Storage Data Manager”가 스토리지 계정 **속성 읽기**와 블로브 **데이터 읽기/쓰기**를 모두 허용해야 합니다. 구성할 두 속성은?

- A. Actions와 NotDataActions
- B. DataActions와 NotActions
- C. Actions와 DataActions
- D. NotActions와 NotDataActions

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 계정 속성 = **Actions**(관리 평면), 블로브 데이터 = **DataActions**.

---

### 문제 34
Cost Analysis에서 Azure **서비스별** 상위 비용 기여자를 보려면?

- A. 서비스마다 예산을 만든다
- B. 서비스마다 비용 할당 규칙을 만든다
- C. 비용을 스토리지로 보낸 뒤 Excel에서 분석한다
- D. Group by에서 Service name을 선택한다

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** Cost Analysis **Group by → Service name**.

---

### 문제 35
수명 주기 규칙에 같은 블로브에 대해 `tierToCool`(수정 후 30일)과 `delete`(수정 후 30일)가 있습니다. 30일 미수정 블로브에 적용되는 작업은?

- A. tierToCool
- B. delete
- C. 둘 다 순서대로 적용
- D. 정책에 먼저 정의된 작업

**도메인:** Implement and manage storage

**정답:** B

**해설:** 조건이 동시에 맞으면 **가장 저렴한** 작업. delete < archive < cool → **delete**.

---

### 문제 36
새 구독이 루트 대신 **MG-Onboarding**에 들어가게 기본 관리 그룹을 설정하려 합니다. 최소 권한으로 필요한 기본 제공 역할은?

- A. Hierarchy Settings Administrator
- B. Microsoft Entra Global Administrator
- C. Management Group Contributor
- D. 루트 관리 그룹의 Owner

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** `managementgroups/settings/write`. Owner는 과다, MG Contributor는 settings 없음.

---

### 문제 37
NSG1에 기본 규칙만 있습니다. 인터넷 인바운드는 **443만** 허용하고 나머지는 막으려면?

- A. DenyAllInbound를 삭제하고 443 제외 전부 deny를 만든다
- B. AllowVnetInBound를 수정해 인터넷 443을 포함한다
- C. 우선순위 65500보다 **큰** 숫자로 인터넷→443 allow를 만든다
- D. 우선순위 65000보다 **작은** 숫자로 Internet 서비스 태그→443 allow를 만든다

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 기본 DenyAllInbound(65500)보다 **우선순위 숫자 작은**(먼저 평가) 443 allow. 기본 규칙은 삭제·수정 불가.

NSG를 만들면 Azure가 **기본 규칙**을 자동으로 넣습니다(직접 만들지 않아도 있음). 인바운드 예: `AllowVnetInBound`(65000, VNet→VNet **모든 포트 허용**), `AllowAzureLoadBalancerInBound`(65001), `DenyAllInbound`(65500). 기본 규칙은 삭제·수정 불가.

`AllowVnetInBound`는 막는 규칙이 아니라 VNet 내부 트래픽을 포트 가리지 않고 **허용**하는 규칙입니다. 인터넷→VM은 이 규칙에 안 걸립니다.

`DenyAllInbound`는 443만 막는 규칙이 **아닙니다**. 앞에서 Allow에 안 걸린 인바운드 **전부** 거부입니다(443·80·22 등 인터넷에서 오면 같이 막힘). 그래서 인터넷 443을 쓰려면 우선순위가 더 높은(숫자 작은) **Allow 443**을 추가하고, 나머지는 기본 Deny에 맡깁니다.

---

### 문제 38
내부 Standard LB로 NVA에 **모든 TCP/UDP·모든 포트**를 부하 분산합니다. Protocol과 Port는?

- A. Protocol: All, Port: 0
- B. Protocol: TCP, Port: 443
- C. Protocol: UDP, Port: 0
- D. Protocol: All, Port: 65535

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** HA Ports: **Protocol All + Port 0** (내부 Standard LB → NVA).

---

### 문제 39
수명 주기에서 **마지막 액세스** 기준으로 Cool 전환하려면, 정책 생성 전에 무엇을 해야 합니까?

- A. 블로브 인벤토리 보고서 만들기
- B. 진단 설정 구성
- C. 스토리지 계정에서 last access time tracking 사용
- D. 블로브 버전 관리 사용

**도메인:** Implement and manage storage

**정답:** C

**해설:** `daysAfterLastAccessTimeGreaterThan` 쓰려면 **last access time tracking** 필수.

---

### 문제 40
`az deployment group create` 전에 **리소스 생성 없이** 템플릿 구문만 검증하려면?

- A. `az deployment group validate`
- B. `az deployment group what-if`
- C. `az deployment group create --mode Validation`
- D. `az deployment group show`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** `validate` = 구문/API 검증, 배포 없음. what-if는 변경 미리 보기(다른 목적).

---

### 문제 41
메트릭 경고: CPU > 90% **AND** Available Memory < 1GB. 언제 경고가 발생합니까?

- A. 평가 기간 중 두 조건이 서로 다른 시점에라도 참이었을 때
- B. 두 조건이 **동시에** 참일 때
- C. 둘 중 하나만 참일 때
- D. 첫 번째 조건이 참이 되는 즉시

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 다중 조건은 **동시에 AND**. “기간 중 각각 한 번씩”이 아님.

---

### 문제 42
East US storage1 방화벽에 온프레 공인 IP만 추가했습니다. 같은 East US VNet의 VM이 접근하지 못합니다. VM 접근을 열려면?

- A. trusted services 예외를 켠다
- B. VM 서브넷에 대한 **가상 네트워크 규칙**을 추가한다
- C. VM 공인 IP를 IP 규칙에 추가한다
- D. 스토리지 계정을 다른 지역으로 옮긴다

**도메인:** Implement and manage storage

**정답:** B

**해설:** **같은 지역** Azure→Storage는 사설 IP라 **IP 방화벽 규칙이 효과 없음**. **VNet 규칙**(+ 보통 SE) 필요.

**묻는 것:** 방화벽에 온프레 **공인 IP만** 열어 둔 상태에서, 같은 East US VNet VM은 왜 못 들어가고 어떻게 열어 주느냐.

- 온프레 공인 IP → **IP 규칙**으로 허용됨
- 같은 지역 VNet VM → Storage가 보는 출발지는 보통 **공인 IP가 아님** → 온프레용 IP 규칙에 안 걸림
- 해결: VM 서브넷을 **가상 네트워크 규칙**에 추가(+ 보통 서브넷에 Microsoft.Storage **서비스 엔드포인트**)

**용어:** “스토리지 방화벽”은 넓은 이름이고, 포털 **네트워킹 / 방화벽 및 가상 네트워크** 안에 **IP 규칙**과 **가상 네트워크 규칙**이 함께 있다. VNet 규칙 = 그 방화벽 기능 중 서브넷 허용 목록.

| 선택지 | 왜 아닌가 |
|--------|-----------|
| A trusted services | Backup 등 신뢰 Azure 서비스용. 일반 VM용이 아님 |
| C VM 공인 IP | 같은 지역이면 공인 IP로 안 잡히는 경우가 많음 |
| D 다른 지역 | 문제와 무관 |

한 줄: **온프레는 IP 규칙, 같은 VNet VM은 VNet(서브넷) 규칙.**

---

### 문제 43
api / portal / admin.contoso.com을 **무료 App Service managed certificate** 하나로 보호하려 합니다. 어떻게 해야 합니까?

- A. managed 인증서 하나를 SAN(다중 도메인)으로 구성한다
- B. 유료 wildcard App Service Certificate를 산다
- C. 서브도메인마다 **별도** managed 인증서를 만든다
- D. `*.contoso.com`용 wildcard managed 인증서 하나를 만든다

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 무료 managed 인증서는 **와일드카드/다중 도메인 불가**. 서브도메인마다 하나씩.

---

### 문제 44
ACI 컨테이너 그룹 CG1이 약 10분 작업을 하고 종료됩니다. 성공 후 **재시작하지 않고** 멈추게 하려면 restart policy는?

- A. Never
- B. Always
- C. Automatic
- D. OnFailure

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 배치/일회성 작업은 **Never**. 성공·실패 모두 재시작하지 않음. OnFailure는 실패 시에만 재시작.

---

### 문제 45
WebApp1(시스템 할당 MI)이 RBAC 권한 모델의 KV1에서 Key Vault 참조로 비밀을 읽습니다. MI에 줄 최소 역할은?

- A. Key Vault Reader
- B. Key Vault Secrets User
- C. Key Vault Administrator
- D. Key Vault Contributor

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 비밀 **값** Get. Reader/Contributor는 메타·관리 평면. Administrator는 과다.

---

### 문제 46
Bicep에서 `deployStorage`가 true일 때만 스토리지 계정을 배포하는 올바른 구문은?

- A. `= when (deployStorage) { ... }`
- B. `= if (deployStorage) { ... }`
- C. `@condition(deployStorage) resource ...`
- D. 리소스 본문의 `condition: deployStorage`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Bicep: `resource ... = if (조건) { ... }`

---

### 문제 47
Application Gateway에서 같은 사용자 세션의 후속 요청을 **같은 백엔드**로 보내려면?

- A. 백엔드 HTTP 설정에서 cookie-based affinity 사용
- B. 세션 추적이 있는 사용자 지정 상태 프로브
- C. 라우팅 규칙에서 source IP affinity
- D. 클라이언트 IP 조건의 라우팅 규칙을 여러 개

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** App Gateway는 **쿠키 기반 선호도**(백엔드 HTTP 설정). 원본 IP 선호도는 LB(L4) 쪽.

---

### 문제 48
Firewall 애플리케이션 규칙에서 Windows Update 등 Microsoft 서비스 FQDN을 단순화하고, Microsoft가 엔드포인트를 바꿔도 자동 반영되게 하려면?

- A. IP groups
- B. Service tags
- C. FQDN tags
- D. Web categories

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** WindowsUpdate 등 Microsoft 관리 FQDN 묶음, 자동 갱신. Service tag는 네트워크 규칙(IP).

---

### 문제 49
ASR로 보호되는 VM들의 **재해 복구 드릴**을 하되, 진행 중 복제와 프로덕션에 영향을 주지 않으려면?

- A. Unplanned failover
- B. Planned failover
- C. Test failover
- D. Full failover

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** 복제·프로덕션 영향 없는 드릴.

---

### 문제 50
Azure File Sync 클라우드 계층화: 30일 미접근 파일 계층화 + 로컬 볼륨 **최소 25% 여유**. 구성할 두 정책은?

- A. Volume free space 25% + date policy 30일
- B. date policy 30일만 (free space 끔)
- C. Volume free space 75% + date policy 30일
- D. Volume free space 25%만 (date 끔)

**도메인:** Implement and manage storage

**정답:** A

**해설:** 여유 공간 정책 **25%**(비울 비율) + 날짜 정책 **30일**. 75%는 “75%를 비움”이라 과도.

---

### 문제 51
제한적 NSG 때문에 Custom Script Extension이 실패합니다. VM Agent는 정상입니다. 확장이 쓰려면 VM에서 접근 가능해야 하는 IP는?

- A. 169.254.169.254
- B. 168.63.129.16
- C. 10.0.0.1
- D. 192.168.1.1

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 확장·에이전트 플랫폼 통신. IMDS(169.254.169.254)와 별개.

---

### 문제 52
웹 앱 + 로깅 사이드카 등 **다중 컨테이너** ACI 그룹을 배포합니다. OS 유형은?

- A. Linux 또는 Windows
- B. Linux
- C. Windows
- D. Windows Server 2019

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** ACI **다중 컨테이너 그룹은 Linux만**.

---

### 문제 53
서브넷에 Microsoft.Storage SE가 있습니다. **특정 스토리지 계정 2개만** 접근하고 다른 계정으로의 유출을 막으려면?

- A. 구독 수준 Azure Policy
- B. 각 스토리지 방화벽에 해당 VNet만 허용
- C. 허용 계정 2개가 나열된 **service endpoint policy**
- D. Storage 서비스 태그 deny NSG

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 서브넷 **아웃바운드**를 허용 스토리지 계정으로만. 스토리지 방화벽은 **인바운드(그 계정)** 제어라 유출 방지와 다름.

---

### 문제 54
Workbook 차트를 Dashboard에 고정하고, **대시보드 시간 범위에 맞춰 자동 새로 고침**되게 하려면 고정 전 무엇을 해야 합니까?

- A. 차트에 merge 데이터 소스 구성
- B. 차트 쿼리에 **time range parameter** 사용
- C. 쿼리에 Last 24 hours를 명시적으로 고정
- D. workbook autosave 사용

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** 대시보드 시간 연동·자동 새로 고침 → 쿼리에 **time range parameter**. 고정 시간 범위는 대시보드와 무관.

---

### 문제 55
Free(F1) 웹앱에 사용자 지정 도메인 + TLS/SSL이 필요합니다. 비용을 최소화하는 최소 계층은?

- A. Free
- B. Standard
- C. Premium
- D. Basic

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 사용자 지정 SSL의 **최소** 유료 계층. Free/Shared는 커스텀 SSL 불가.

---

### 문제 56
Azure SQL(vCore, GP)에서 실수로 삭제한 데이터를 **10분 전**으로, 관리 노력을 최소화해 복구하려면?

- A. PITR로 **같은 서버**에 새 DB 만들기
- B. LTR로 삭제 직전 시각 복구
- C. geo-restore로 쌍 지역에 새 DB
- D. PITR로 **다른 서버**(같은 지역)에 새 DB

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** PITR → **같은 논리 서버**에 **새 DB**. LTR은 임의 시점 아님. 교차 서버 PITR 불가.

---

### 문제 57
SSPR에서 인증 정보 재확인 주기(일)의 **유효 범위**는?

- A. 30–180일
- B. 0–730일
- C. 1–365일
- D. 14–90일

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 0 = 재확인 안 함. (권장 구간은 별개.)

---

### 문제 58
연결된(linked) 템플릿의 배포 모드로 사용 가능한 것은?

- A. Complete만
- B. Incremental만
- C. Incremental 또는 Complete
- D. Validation만

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 연결/중첩 템플릿은 **Incremental만**. Complete 불가.

---

### 문제 59
SSPR: 재설정에 방법 2개 필요. User1은 방법 1개만 등록. 암호를 잊고 SSPR을 시도하면?

- A. 등록된 한 방법으로 재설정 가능
- B. 추가 방법 등록이 자동으로 요청됨
- C. 보안 질문으로 재설정 가능
- D. 관리자에게 연락해 재설정하라는 안내가 나옴

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 필요 방법 수 미달 → SSPR 불가, **관리자 문의**.

---

### 문제 60
배포 전 환경에 **어떤 변경이 생길지 미리 보기**하고, 리소스는 만들거나 바꾸지 않으려면?

- A. ARM template test toolkit
- B. what-if 작업
- C. Validation 배포 모드
- D. Incremental 배포 모드

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 생성/수정/삭제 미리 보기, 실제 변경 없음. validate는 구문 위주, test toolkit은 모범 사례 검사.

---

*모의시험 1 한글 정리. 해설은 공식 문서·시험 포인트에 맞게 일부 다듬음.*

---

*모의시험 1 한글 정리.*
