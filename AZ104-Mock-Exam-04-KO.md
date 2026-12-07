# AZ-104 Microsoft Azure Administrator Associate — 모의시험 4 (한국어, 중간 길이)

원문: Attempt 1 / Results (세트 4)  
**문제·보기는 중간 길이 한국어입니다.** 지문 1–2문장, 보기는 짧은 구 형식.  
형식: 문제 → 보기 → 도메인 → 정답 → 해설

---

### 문제 1
Windows VM VM1에 Custom Script Extension으로 PowerShell 스크립트를 배포합니다. ARM 템플릿 또는 PowerShell에서 확장 공급자가 **Microsoft**임을 지정하는 매개 변수는?

- A. ExtensionType
- B. TypeHandlerVersion
- C. Publisher
- D. ExtensionName

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** VM 확장에서는 **Publisher**가 공급자(예: `Microsoft.Compute`)를 지정합니다. Type은 확장 종류, TypeHandlerVersion은 핸들러 버전입니다.

---

### 문제 2
Azure Site Recovery 복구 계획으로 온프레미스를 Azure에 장애 조치합니다. SQL → 앱 서버 → 웹 서버 순으로 기동해야 합니다. 시작 순서를 보장하는 구성은?

- A. 시작 그룹 3개를 만들고 VM을 그룹당 1대씩 배치
- B. 각 VM에 Manual action을 넣어 순서대로 기동
- C. VM 세 대를 하나의 시작 그룹에 배치
- D. SQL만 별도 그룹, 앱·웹을 한 그룹에 배치

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** 복구 계획의 시작 그룹은 Group 1 → 2 → 3 순으로 실행됩니다. 계층별로 그룹을 나누면 의존 순서를 맞출 수 있습니다.

---

### 문제 3
Entra 테넌트에서 SSPR과 MFA를 모두 씁니다. 사용자가 두 기능용 인증 방법을 따로 등록하는 부담을 줄이려 합니다. **한 번의 등록**으로 SSPR·MFA 모두에 쓸 방법을 등록하려면?

- A. Authentication Policy Administrator 역할 할당
- B. 통합 보안 정보 등록(Combined security information registration) 구성
- C. 로그인 시 등록 필수만 활성화
- D. SSPR을 All users 범위로 활성화

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **Combined security information registration**은 MFA와 SSPR 인증 방법을 한 흐름에서 등록합니다.

---

### 문제 4
Azure Policy로 준수를 관리합니다. 특정 리소스는 당분간 정책을 따를 수 없지만 리스크를 수용했고, 보고서에는 추적해야 합니다. 맞는 정책 예외 범주는?

- A. Excluded
- B. Mitigated
- C. Disabled
- D. Waiver

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** **Waiver**는 기간 동안 리스크를 수용하며 비준수를 인정할 때 씁니다. Mitigated는 다른 통제로 정책 의도를 충족했을 때 적합합니다.

**Policy exemption(정책 예외)이란?**  
특정 리소스/범위를 정책 평가에서 빼되, 준수 보고에는 **Exempted**로 남겨 **추적**하는 기능입니다. 만들 때 **Exemption category**를 고릅니다. 허용 값은 **두 개뿐**입니다.

| Category | 언제 |
|----------|------|
| **Waiver** | 정책은 못 지키지만 **리스크를 일시 수용** (이 문항) |
| **Mitigated** | 정책 의도는 **다른 방법**으로 이미 충족 |

참고:
- **Excluded / Disabled**는 exemption category가 아님
- 영구·넓은 제외는 할당의 **notScopes**를 쓰는 경우도 있음 (면제와 다름)
- `expiresOn`으로 만료일을 둘 수 있음

---

### 문제 5
구독과 관리 그룹 각각의 RBAC 역할 할당 **최대** 개수는?

- A. 구독 4,000개, 관리 그룹 500개
- B. 구독 무제한, 관리 그룹 500개
- C. 구독 2,000개, 관리 그룹 500개
- D. 구독·관리 그룹 모두 4,000개

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 구독 범위 **4,000개**, 관리 그룹 범위 **500개**가 Azure RBAC 한도입니다.

---

### 문제 6
Standard LB LB1 백엔드 VM 3대, HTTP 80 상태 프로브. 웹은 정상인데 풀 전체가 unhealthy입니다. VM 사설 IP로는 접속됩니다. NSG에서 허용해야 할 IP는?

- A. 169.254.169.254
- B. LB 프론트엔드 IP
- C. 168.63.129.16
- D. 10.0.0.1

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** LB 상태 프로브는 **168.63.129.16**에서 발신합니다. 이 주소의 프로브 트래픽이 NSG에서 막히면 unhealthy로 보입니다.

---

### 문제 7
VM1에 P15, 256 GiB Premium SSD 데이터 디스크가 연결되어 있습니다. VM 가동 중 성능 계층만 P20으로 올려야 합니다. 방법은?

- A. 디스크 분리 후 계층 변경·재연결
- B. 디스크 크기를 512 GiB로 증가
- C. VM 할당 해제 후 계층 변경
- D. VM 할당 해제 없이 성능 계층만 P20으로 변경

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Premium SSD는 크기 변경 없이 **성능 계층만** 바꿀 수 있으며, 보통 가동 중 VM에서도 다운타임 없이 적용됩니다.

---

### 문제 8
한 공용 IP를 쓰는 여러 App Service 웹 앱에 서로 다른 사용자 지정 도메인과 **도메인별** SSL 인증서를 바인딩하려 합니다. 필요한 TLS 유형은?

- A. Mutual TLS
- B. SNI SSL
- C. Client Certificate
- D. IP 기반 SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **SNI SSL**은 동일 IP에서 호스트별로 다른 인증서를 제공합니다. IP 기반 SSL은 전용 공용 IP가 필요합니다.

---

### 문제 9
비용 예산을 만들고, Contributor 역할 사용자가 개별 이메일 없이 임계값 알림을 **자동**으로 받게 하려 합니다. 구성은?

- A. 구독에 Policy 할당으로 알림
- B. 예산 Contact Roles에 Contributor 지정
- C. Entra 보안 그룹에만 이메일
- D. Contact Emails에 배포 목록만 추가

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** Budget **Contact Roles**는 지정 RBAC 역할(예: Contributor) 보유자에게 자동으로 알림을 보냅니다.

---

### 문제 10
관리 그룹: Root → Production → Finance. Production에 East US 리소스 생성 Deny Policy가 있습니다. 새 구독을 Finance로 옮겼습니다. 이 구독의 정책 동작은?

- A. Production Deny를 상속해 East US 생성 차단
- B. 구독 소유자가 수동 설정 전까지 미적용
- C. 구독 소유자가 Production 정책을 쉽게 무시 가능
- D. Finance에 직접 할당된 Policy만 상속

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 관리 그룹 Policy는 하위 MG·구독으로 **상속**됩니다. Finance 아래 구독도 Production Deny 영향을 받을 수 있습니다.

---

### 문제 11
VNet에 ExpressRoute BGP와 **같은 접두사**의 UDR이 있습니다. 해당 접두사 트래픽에 Azure가 우선 쓰는 경로는?

- A. UDR
- B. 먼저 생성된 경로
- C. ExpressRoute BGP
- D. 메트릭이 가장 낮은 경로

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 동일 접두사 겹침 시 **UDR > BGP(ExpressRoute 포함) > 시스템 경로** 순입니다.

---

### 문제 12
스토리지 계정 키가 만료·미회전되지 않도록 Policy로 모니터링합니다. 맞는 기본 제공 정책은?

- A. Storage account keys should not be expired
- B. Secure transfer to storage accounts should be enabled
- C. Storage accounts should have SAS policies configured
- D. Storage accounts should use customer-managed key for encryption

**도메인:** Implement and manage storage

**정답:** A

**해설:** 키 만료 준수에는 **Storage account keys should not be expired**가 해당됩니다.

---

### 문제 13
리소스 그룹에 ARM 템플릿 배포 **전**, 실제 변경 없이 배포 결과를 미리 보려 합니다. Azure CLI 명령은?

- A. `az deployment group create --mode Validation`
- B. `az deployment group validate`
- C. ARM Template Test Toolkit 실행
- D. `az deployment group what-if`

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** **`az deployment group what-if`**가 생성·변경·삭제 예측을 보여 줍니다. `validate`는 구문 검증용입니다.

---

### 문제 14
Blob **사용자 위임 SAS** 발급에 쓰는 사용자 위임 키의 **최대** 유효 기간은?

- A. 30일
- B. 7일
- C. 365일
- D. 90일

**도메인:** Implement and manage storage

**정답:** B

**해설:** 사용자 위임 키는 최대 **7일**입니다. 그 안에서 사용자 위임 SAS를 만듭니다.

---

### 문제 15
구독에 Reader를 User1에게 할당했습니다. User1이 **RG2에서만** VM 생성·관리하도록 최소 권한으로 권한을 줘야 합니다. 방법은?

- A. RG2에 Contributor 할당
- B. 구독 Reader 제거 후 RG2에만 Owner
- C. 구독 Reader 유지, RG2에 Virtual Machine Contributor 추가
- D. 구독 범위 Virtual Machine Contributor

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 구독 Reader로 다른 RG는 읽기만 하고, RG2에 **Virtual Machine Contributor**만 추가하면 VM 작업을 RG2로 한정할 수 있습니다.

---

### 문제 16
**정적** 보안 그룹 SalesGroup을 동적 그룹으로 바꿉니다. 규칙: 직함이 Sales Representative. 변환 후 기존 멤버는?

- A. 규칙 충족 멤버만 남고 나머지 제거
- B. 전원 제거되어 빈 그룹
- C. 규칙 불일치 멤버가 있으면 변환 불가
- D. 규칙과 무관하게 기존 멤버 전원 유지

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** 정적→동적 전환 시 **규칙 충족 멤버만 유지**되고 이후 규칙으로 멤버십이 갱신됩니다.

---

### 문제 17
VM NSG: Rule1(200) 인터넷→80 Allow, Rule2(300) 인터넷→80 Deny, Rule3(400) 10.0.0.0/24→80 Allow. 인터넷에서 VM TCP 80은?

- A. Rule2로 거부
- B. Rule3로 허용
- C. 충돌로 기본 거부
- D. Rule1(우선순위 높음)로 허용

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** NSG는 **숫자가 낮은 규칙부터** 평가하고 일치 시 이후 규칙은 보지 않습니다. 인터넷→80은 Rule1 Allow에 걸립니다.

---

### 문제 18
Entra ID **Free**입니다. 직함 기준 동적 보안 그룹을 만들려 합니다. **먼저** 해야 할 일은?

- A. Azure Policy로 멤버십 강제
- B. Assigned 보안 그룹 먼저 생성
- C. Microsoft 365 Dynamic User 그룹 생성
- D. Entra ID P1 또는 P2로 업그레이드

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 사용자 속성 기반 **동적 그룹**은 **P1/P2** 라이선스가 필요합니다.

---

### 문제 19
Application Gateway v2, 경로 `/api/*`, `/images/*`, 기본. path map 순서(위→아래): `/*`, `/images/*`, `/api/*`. `/api/v1/users`가 API가 아닌 기본 풀로 갑니다. 해결은?

- A. `/*` 규칙을 path map **맨 아래**로 이동
- B. PathBased를 Basic으로 변경
- C. URL rewrite로 경로 수정
- D. `/api/*` 규칙을 더 높은 우선순위로 새로 생성

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 경로 규칙은 **위에서부터** 매칭됩니다. `/*`가 맨 위면 모든 요청이 기본 풀로 가므로 `/*`를 맨 아래로 둡니다.

---

### 문제 20
VM 부트 진단을 쓰면서 스토리지 비용을 최소화하려 합니다. 사용할 스토리지 옵션은?

- A. Premium 스토리지 계정
- B. 사용자 Standard 스토리지 계정
- C. 관리형 스토리지 계정(Managed storage account)
- D. ZRS 스토리지 계정

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** 부트 진단 **관리형 스토리지**는 Microsoft가 백엔드를 관리해 비용·운영 부담이 보통 더 적습니다.

---

### 문제 21
스토리지 계정에 Blob 컨테이너와 Azure Files가 있습니다. VNet에서 둘 다 Private Endpoint로 접근합니다. 필요한 Private Endpoint **최소** 개수는?

- A. 2 (Blob 1, File 1)
- B. 3
- C. 4
- D. 1 (Blob·File 공용)

**도메인:** Implement and manage storage

**정답:** A

**해설:** Blob·File 서비스는 Private Endpoint 대상이 **서비스별로 분리**되어 최소 2개가 필요합니다.

---

### 문제 22
East US 라우트 테이블 RT1. East US VNet1: Subnet1, Subnet2 / West US VNet2: Subnet3. RT1을 연결할 수 있는 서브넷은?

- A. West US Subnet3만
- B. East US Subnet1·Subnet2만
- C. Subnet1·2·3 모두
- D. Subnet1만

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** UDR 테이블은 **같은 리전** 서브넷에만 연결됩니다. RT1은 East US 서브넷에만 가능합니다.

---

### 문제 23
Policy로 새 리소스에 태그를 자동 추가하고, 기존 비준수 리소스에도 remediation으로 태그를 수정하려 합니다. effect는?

- A. deployIfNotExists
- B. audit
- C. append
- D. modify

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** **modify**는 생성·업데이트 시 속성을 바꾸고 remediation으로 기존 리소스에도 적용할 수 있습니다.

---

### 문제 24
Azure Monitor Action group **알림** 채널 유형 세 가지(정답 조합)는?

- A. NSG, Application Gateway, Load Balancer
- B. Email, SMS, Voice call
- C. Azure Backup, Site Recovery, Azure Migrate
- D. Resource lock, Advisor, Policy

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Action group은 **이메일, SMS, 음성 통화** 등으로 알림을 보냅니다(모바일 앱 푸시 포함).

---

### 문제 25
여러 App Service가 같은 스토리지 계정에 접근합니다. 배포 **전에** 관리 ID에 RBAC를 설정하고 **여러 앱이 동일 ID**를 쓰려 합니다. 관리 ID 유형은?

- A. 클라이언트 인증서 서비스 주체
- B. 사용자 할당 관리 ID
- C. 시스템 할당 관리 ID
- D. 시스템·사용자 할당 ID 동시 사용 후 역할 상속

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **사용자 할당 관리 ID**는 미리 만들어 여러 리소스에 연결할 수 있어 배포 전 RBAC 공유에 적합합니다.

---

### 문제 26
User1: 구독 Contributor, RG1 Reader. RG1에서 User1의 **유효** 권한은?

- A. Owner 수준
- B. Reader만
- C. Contributor
- D. Contributor+Reader 복합 역할

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** RBAC 허용은 **가산**됩니다. 구독 Contributor가 RG1 Reader보다 넓어 RG1 유효 권한은 Contributor입니다.

---

### 문제 27
Bicep에서 모듈 `stgModule`이 출력 `storageId`를 내보냅니다. 다른 리소스에서 이 출력을 참조하는 올바른 구문은?

- A. `stgModule.name.storageId`
- B. `stgModule.outputs.storageId`
- C. `stgModule.properties.storageId`
- D. `reference(stgModule.storageId)`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Bicep 모듈 출력은 **`모듈이름.outputs.출력이름`**. ARM JSON이면 `[reference('배포이름').outputs.storageId.value]` 형태입니다.

---

### 문제 28
ACI에서 일회성 배치 작업을 실행합니다. 컨테이너가 **성공 종료 후 재시작되면 안 됩니다**. Restart policy는?

- A. OnFailure
- B. Never
- C. Always
- D. Terminated

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **Never**는 종료 후 재시작하지 않습니다. OnFailure는 실패 시에만 재시작합니다.

---

### 문제 29
Firewall Policy: 부모 TI 모드 **Alert**. 자식 정책에서 악성 IP·도메인 트래픽을 **차단**하려면 TI 모드를 무엇으로 설정해야 합니까?

- A. Alert로 설정(부모와 동일)
- B. Off·Alert·Alert and deny 중 자유롭게 설정
- C. Alert and deny로 설정
- D. Off로 설정

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 자식은 부모보다 **같거나 더 엄격한** TI만 선택합니다. 부모 Alert면 자식은 Alert 또는 **Alert and deny**이며 차단에는 후자가 필요합니다.

---

### 문제 30
Monitor Workbook을 공유합니다. 팀원이 열 때 매개 변수로 데이터를 필터링하게 하려 합니다. 기능은?

- A. Templates
- B. Parameters
- C. Merge data source
- D. Groups

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Workbook **Parameters**는 보는 사람이 값을 바꿔 쿼리·시각화를 필터링하는 입력입니다.

**Azure Workbook이란?**  
Azure Monitor의 **대화형 보고서**입니다. 메트릭, Log Analytics 로그, Resource Graph 등을 한 화면에 차트·표로 모아 두고 팀과 **공유**할 수 있습니다. 대시보드와 비슷하지만 쿼리·레이아웃을 더 자유롭게 꾸밀 수 있습니다.

- **A Templates** — 재사용 가능한 Workbook **시작 템플릿/갤러리**. 공유 보고서에서 필터 입력칸을 만드는 기능이 아님
- **B Parameters** — 드롭다운·텍스트 등 **입력 매개 변수**. 팀원이 값을 바꿔 데이터 범위를 거름 (정답)
- **C Merge data source** — 여러 쿼리/데이터 소스 결과를 **합치거나 조인**. 사용자 필터 UI가 아님
- **D Groups** — Workbook 안 섹션을 **묶고 접기**. 탐색용 구성이지 필터 매개 변수가 아님

---

### 문제 31
Subnet2 UDR 다음 홉이 NVA VM1입니다. 트래픽이 VM1을 거치지 않고 직행하는 것 같습니다. VM1에서 **먼저** 확인할 것은?

- A. NIC **IP forwarding** 사용 여부
- B. 추가 NIC 연결
- C. 가용성 영역 배포
- D. Subnet2 NSG 전체 허용

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** NVA 중계에는 VM NIC **IP forwarding**이 켜져 있어야 합니다. 기본값은 타 목적지 패킷을 전달하지 않습니다.

**상황 정리**
- **UDR**(사용자 정의 경로): Subnet2 트래픽의 **다음 홉**을 VM1로 지정
- **NVA**(Network Virtual Appliance): 방화벽·라우터 역할을 하는 VM. 다른 목적지로 가는 패킷을 받아 다시 전달해야 함

**IP forwarding이란?**  
Azure NIC 기본값: **자기 IP로 온 패킷만** 받음.  
목적지가 자신이 아닌 패킷은 버림.  
NVA가 되려면 NIC에서 **IP forwarding(IP 전달)을 켜야** 그 패킷을 VM으로 넘김.

- **A** — 먼저 확인할 것 (정답)
- **B 추가 NIC** — NVA에 필수는 아님. 단일 NIC로도 중계 가능
- **C 가용성 영역** — HA용. 라우팅/중계와 무관
- **D Subnet2 NSG** — 막히면 증상은 다를 수 있으나, “UDR로 보냈는데 NVA가 안 받는” 1순위는 IP forwarding

한 줄: **UDR로 NVA를 찍어도, NIC IP forwarding이 꺼져 있으면 중계가 안 된다.**

---

### 문제 32
WebApp1에 staging 슬롯, 프로덕션 트래픽 **20%**를 staging으로 라우팅. 사용자가 staging으로 갔다가 브라우저를 닫고 **30분 후** 다시 접속합니다. 어느 슬롯으로 가나요?

- A. 20% 규칙에 따라 무작위
- B. 항상 프로덕션
- C. 세션 종료로 항상 프로덕션
- D. staging(슬롯 고정 약 1시간)

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 슬롯 트래픽 라우팅은 약 **1시간** 슬롯 고정이 있어 30분 후에도 staging일 수 있습니다.

---

### 문제 33
Azure Firewall 정책에 규칙 컬렉션 그룹(**RCG**, Rule Collection Group)이 RCG1(우선순위 200), RCG2(150), RCG3(300) 있습니다. RCG2의 네트워크 규칙과 일치하는 트래픽이 도착했습니다. RCG 우선순위와 무관한 **규칙 유형** 처리 순서는?

- A. RCG2 내 Network → Application → 다른 RCG
- B. Application → Network → DNAT
- C. RCG 우선순위대로 유형 혼합 평가
- D. DNAT → Network → Application

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** **RCG(Rule Collection Group)** = 방화벽 정책 안의 규칙 묶음(폴더). Firewall은 먼저 유형 순 **DNAT → Network → Application**으로 처리한 뒤, 각 유형 안에서 RCG 우선순위(숫자 작을수록 먼저)를 적용합니다. 시험 핵심은 유형 순서입니다.

---

### 문제 34
Entra에서 새 사용자 계정 생성 권한을 **최소 권한**으로 부여합니다. 역할은?

- A. User Administrator
- B. Global Administrator
- C. Authentication Administrator
- D. Privileged Role Administrator

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** **User Administrator**가 사용자·그룹 생성·관리에 필요한 최소에 가까운 Entra 역할입니다.

---

### 문제 35
ARM 템플릿에서 연결(linked) 배포 `aspDeployment`가 출력 `planId`(App Service Plan ID)를 내보냅니다. Web App `serverFarmId`에 넣을 표현은?

- A. `[listKeys('aspDeployment', '2023-01-01').planId]`
- B. `[resourceId('Microsoft.Web/serverfarms', 'aspDeployment')]`
- C. `[reference('aspDeployment').outputs.planId.value]`
- D. `[concat('aspDeployment', '/outputs/planId')]`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** ARM JSON에서 연결 배포 출력은 **`[reference('배포이름').outputs.출력이름.value]`**. Bicep이면 `모듈.outputs.planId` 형태입니다.

---

### 문제 36
Azure Files에 ID 기반 인증을 켭니다. 사용자는 Microsoft Entra에 가입된 장치에서, 온프레미스 도메인 컨트롤러 없이 파일 공유에 접근해야 합니다. ID 원본은?

- A. 스토리지 계정 액세스 키
- B. 온프레미스 AD DS
- C. Microsoft Entra Domain Services
- D. Microsoft Entra Kerberos

**도메인:** Implement and manage storage

**정답:** D

**해설:** Entra 가입 + 온프레미스 도메인 컨트롤러 없음 → **Microsoft Entra Kerberos**(클라우드 Kerberos). AD DS·Entra Domain Services는 도메인(컨트롤러) 연결이 필요하고, 액세스 키는 ID 인증이 아닙니다.

---

### 문제 37
아카이브 계층 데이터 500GB, 45일 전 아카이브로 이동. 아카이브 데이터는 바로 읽을 수 없으므로 **가능한 한 빨리** 읽을 수 있게 하되 **비용을 최소화**하려 합니다. 리하이드레이션 방법은?

- A. 수명 주기 관리 정책으로 Hot 계층 이동
- B. Copy Blob으로 Hot 계층에 새 블롭 만들기
- C. Set Blob Tier로 우선순위(High)를 지정해 Hot 계층 이동
- D. Set Blob Tier로 Cool 계층 먼저 이동

**도메인:** Implement and manage storage

**정답:** B

**해설:** 아카이브 보존(180일) 전 계층만 올리면 조기 삭제 요금이 붙을 수 있어 **Copy Blob**으로 Hot 복사가 유리한 경우가 많습니다.

---

### 문제 38
App Service 프로덕션·staging 슬롯. 스왑 **전** staging을 프로덕션 설정으로 검증하고 문제 시 스왑 취소하려 합니다. 방법은?

- A. Auto swap
- B. Traffic routing만
- C. 수동 스왑 후 롤백만
- D. Swap with preview

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** **Swap with preview**는 프로덕션 구성을 staging에 적용해 검증한 뒤 실제 스왑을 진행·중단할 수 있습니다.

---

### 문제 39
Blob에 여러 SAS를 발급했습니다. **저장된 액세스 정책**으로 나중에 취소할 수 있는 SAS 유형은?

- A. 사용자 위임 SAS만
- B. 서비스 SAS만
- C. 계정 SAS만
- D. 모든 SAS

**도메인:** Implement and manage storage

**정답:** B

**해설:** 저장된 액세스 정책은 컨테이너 등에 연결되며 정책 ID를 쓰는 **서비스 SAS**를 무효화할 수 있습니다.

---

### 문제 40
스토리지 방화벽에 VNet Subnet1을 허용했는데 Subnet1 VM이 접근 못 합니다. 가능한 원인은?

- A. Private Endpoint 없음
- B. VM에 공용 IP 없음
- C. Subnet1에 **Microsoft.Storage** 서비스 엔드포인트 미사용
- D. GRS가 아님

**도메인:** Implement and manage storage

**정답:** C

**해설:** 방화벽 VNet/서브넷 허용에는 해당 서브넷 **Microsoft.Storage 서비스 엔드포인트**가 필요합니다.

스토리지 방화벽(네트워킹) 요약:
- **모든 네트워크** / **선택한 네트워크**(방화벽 ON)
- **선택한 네트워크** 안 두 갈래:
  - **IP 규칙** — 공인 IP/CIDR 허용 (온프레 등)
  - **가상 네트워크 규칙** — 특정 VNet **서브넷** 허용 (보통 그 서브넷에 `Microsoft.Storage` **서비스 엔드포인트** 필요)
- 이 문항: 서브넷은 허용 목록에 넣었지만 **서비스 엔드포인트가 없어** VM이 막힘 → **C**
- PE·VM 공용 IP·GRS는 이 증상의 필수 원인이 아님

---

### 문제 41
Azure Firewall Threat intelligence **기본** 동작 모드는?

- A. Alert only
- B. Deny only
- C. 기본 비활성화
- D. Alert and deny

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** Threat intelligence **기본값**은 **Alert**입니다.

---

### 문제 42
Deny Policy를 할당합니다. **기존** 리소스 영향은 테스트하되 테스트 중 **새 배포는 막지 않아야** 합니다. 할당 설정은?

- A. 모든 리소스 그룹 Scope 제외
- B. Enforcement mode **DoNotEnforce**
- C. Enforcement mode Default 유지
- D. effect를 Disabled로 변경

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **DoNotEnforce**는 Deny를 적용하지 않으면서 준수 평가는 계속합니다.

---

### 문제 43
가용성 집합 AS1에 VM 30대, fault domain 3, update domain 10. **계획 유지관리** 시 동시에 꺼질 수 있는 VM **최대** 대수는?

- A. 15
- B. 30
- C. 10
- D. 3

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 한 번에 하나의 update domain만 재부팅됩니다. 30÷10 = UD당 3대이므로 최대 **3대**입니다.

---

### 문제 44
App Service에 사용자 지정 도메인 `www.contoso.com`을 추가하려 합니다. 도메인 소유권 확인을 위해 DNS에 추가할 레코드는?

- A. 호스트 `asuid` CNAME, 값 App Service 기본 호스트명
- B. 호스트 `verify` TXT, 값 앱 이름
- C. 호스트 `asuid` MX, 값 구독 ID
- D. 호스트 `asuid.www` TXT, 값 Azure 도메인 확인 ID

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** 소유권 확인용 TXT 레코드의 호스트는 **`asuid.<하위 도메인>`**입니다. `www.contoso.com`이면 **`asuid.www`**이고, 값은 포털에 표시된 **domain verification ID**입니다.

---

### 문제 45
**기본 키**로 서명한 계정 SAS를 앱에서 사용 중입니다. 기본 키를 **재생성**하면?

- A. SAS는 키와 무관해 영향 없음
- B. 기본 키로 서명한 계정 SAS 무효
- C. 사용자 위임 SAS만 중단
- D. 보조 키 SAS까지 전부 무효

**도메인:** Implement and manage storage

**정답:** B

**해설:** 계정·서비스 SAS는 서명 키에 묶입니다. **Primary 키 롤테이션** 시 primary로 서명한 SAS는 무효가 됩니다.

---

### 문제 46
Contoso **게스트**만 넣는 Entra 동적 그룹 규칙은?

- A. `(user.accountType -eq 'Guest') -and (user.organization -eq 'Contoso')`
- B. `(user.userType -eq 'Guest') -and (user.companyName -eq 'Contoso')`
- C. `(user.userType -eq 'External') -and (user.companyName -eq 'Contoso')`
- D. `(user.guestUser -eq true) -and (user.companyName -eq 'Contoso')`

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** 게스트는 **`user.userType -eq 'Guest'`**, 회사는 **`user.companyName`** 속성이 일반적입니다.

---

### 문제 47
Policy로 구독 모든 VM에 VM Insights를 켭니다. 이니셔티브 할당 **전에** 먼저 만들어야 할 리소스는?

- A. Application Insights
- B. 진단 Storage 계정
- C. Azure Monitor workspace
- D. VM Insights용 DCR

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** VM Insights Policy 배포에는 대상 구독/리전에 **Data Collection Rule(DCR)** 이 선행되어야 합니다.

---

### 문제 48
Entra Connect 동기화 AD DS에서 `Join-AzStorageAccount`로 Azure Files AD DS 인증을 설정합니다. cmdlet이 AD DS에 기본 생성하는 개체 유형은?

- A. Service logon account
- B. Group managed service account
- C. Computer account
- D. Managed service account

**도메인:** Implement and manage storage

**정답:** C

**해설:** `Join-AzStorageAccount`는 스토리지 계정을 나타내는 **컴퓨터 계정**을 AD DS에 등록합니다.

---

### 문제 49
DTU **Basic** Azure SQL Database. PITR 백업 보존 **최대** 일수는?

- A. 7일
- B. 14일
- C. 10년
- D. 35일

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Basic DTU의 PITR 최대 보존은 **7일**. Standard/Premium(및 일반 vCore) PITR은 **최대 35일**. 선택지 C **10년**은 PITR이 아니라 **장기 보존(LTR)** 상한입니다.

---

### 문제 50
Azure DNS에서 `www.contoso.com` 쿼리 시 **IP 세 개를 모두** 응답하려 합니다. 구성은?

- A. `www`에 A 레코드 집합 세 개(각 IP 1개)
- B. `www` A 레코드 집합 **하나**에 IP 레코드 세 개
- C. `www` CNAME에 IP 세 개 나열
- D. `www` MX에 IP 세 개

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** 동일 이름에 여러 IP는 **하나의 A 레코드 집합**에 여러 A 레코드를 넣습니다.

---

### 문제 51
East US 스토리지 `storage1`의 Azure Files를 Backup으로 보호합니다. Recovery Services vault 리전은?

- A. East US
- B. East US paired region
- C. West US
- D. geography 내 아무 리전

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Azure Files 백업은 스토리지 계정과 **같은 리전**에 vault가 있어야 합니다.

---

### 문제 52
AKS Spot 노드 풀, 회수 시 **Deallocate** 정책. 새 Spot 프로비저닝 실패·할당량 오류. 가장 유력한 원인은?

- A. spot-max-price와 Deallocate 충돌
- B. Deallocate VM은 수동 삭제 필요
- C. 자동 확장기가 Deallocate 노드 미인식
- D. Deallocate Spot 노드가 **컴퓨트 할당량을 계속 점유**

**도메인:** Deploy and manage Azure compute resources

**정답:** D

**해설:** Spot Deallocate 시에도 코어 쿼터를 잡는 경우가 많아 할당량을 돌리려면 **삭제**가 일반적입니다.

---

### 문제 53
CI/CD가 ACR에 이미지 **푸시·풀** 모두 합니다. 필요한 **최소** RBAC 역할은?

- A. AcrPush
- B. Owner
- C. Contributor
- D. AcrPull

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** **AcrPush**는 푸시와 풀 권한을 포함합니다. AcrPull만으로는 푸시할 수 없습니다.

---

### 문제 54
User1에 Role1·Role2. Role1 DataActions: `.../blobs/*`, NotDataActions: `delete`. Role2 DataActions: `delete`만. User1이 Blob에서 할 수 있는 작업은?

- A. 충돌로 권한 없음
- B. delete만
- C. read·write만, delete 불가
- D. read, write, delete 모두

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** NotDataActions는 해당 역할 내 제한일 뿐 다른 역할을 막지 않습니다. Role1+Role2로 read/write/delete가 가산됩니다.

---

### 문제 55
Custom Script Extension으로 IIS 구성 PowerShell을 배포했습니다. VM **시작할 때마다** 같은 스크립트가 실행되어야 합니다. 권장 방법은?

- A. 재시작마다 Custom Script Extension을 다시 배포
- B. 확장 스크립트에서 **부팅 시 실행되는 Scheduled Task**를 생성
- C. 재시작 전 확장 timestamp를 강제로 갱신
- D. autoUpgradeMinorVersion=true

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Custom Script Extension은 기본 **1회** 실행입니다. 부팅마다 돌리려면 스크립트가 시작 트리거 예약 작업(Scheduled Task)을 등록하는 패턴이 일반적입니다.

---

### 문제 56
Load Balancer 상태 프로브가 백엔드 VM으로 보내는 트래픽의 **원본 IP**는?

- A. 백엔드 VM 사설 IP
- B. 10.0.0.1
- C. LB 프론트엔드 IP
- D. 168.63.129.16

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 프로브는 Azure 플랫폼 IP **168.63.129.16**에서 발신합니다.

---

### 문제 57
온프레미스 서버가 이미 다른 Azure File Sync Storage Sync Service에 등록되어 있습니다. **새** 서비스에 등록하려 합니다. **먼저** 할 일은?

- A. 에이전트 업데이트로 다중 등록
- B. 새 sync group만 생성
- C. 에이전트에 새 인스턴스 추가
- D. 현재 서비스에서 서버 **등록 해제(unregister)**

**도메인:** Implement and manage storage

**정답:** D

**해설:** 서버는 **한 Storage Sync Service**에만 동시 등록됩니다. 이동하려면 먼저 unregister합니다.

**Storage Sync Service란?** Azure File Sync의 **최상위 Azure 리소스**(동기화 허브). 파일 공유 자체가 아닙니다.

대략 구조:
- **Storage Sync Service** = 관리 허브 1개
- 그 안에 **Sync Group**을 여러 개 둘 수 있음
- Sync Group마다 **Azure 파일 공유 1개**(클라우드 엔드포인트) + 온프레 폴더(서버 엔드포인트)

정리:
- Windows 서버 ↔ Storage Sync Service = **등록은 하나만**
- Storage Sync Service ↔ 파일 공유 = **여러 개 가능**(Sync Group으로)
- 다른 Sync Service로 옮길 때 → **지금 등록 먼저 해제(D)**

---

### 문제 58
Azure File Sync 에이전트 설치 시 설치되는 두 가지 주요 구성 요소는?

- A. FileSyncSvc.exe, StorageSync.sys
- B. StorageSyncAgent.dll, CloudTiering.sys
- C. AzureSyncSvc.exe, FileFilter.sys
- D. FileReplication.exe, SyncFilter.sys

**도메인:** Implement and manage storage

**정답:** A

**해설:** 핵심은 사용자 모드 **FileSyncSvc.exe**와 커널 **StorageSync.sys**입니다.

---

### 문제 59
구독 수준 `main.bicep`에서 모듈을 `StorageRG` 리소스 그룹에 배포합니다. 올바른 모듈 선언은?

- A. `scope: resourceGroup('StorageRG')`
- B. `scope: 'StorageRG'`
- C. 파일 상단 `targetScope: resourceGroup('StorageRG')`
- D. `resourceGroup: 'StorageRG'`

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 구독 수준 Bicep에서 RG 대상 모듈은 **`scope: resourceGroup('이름')`** 을 지정합니다.

---

### 문제 60
Azure Backup **Standard** 정책 VM, 일일 백업 포함. **Instant restore** 스냅샷 보존 설정 가능 범위는?

- A. 2~14일
- B. 1~5일
- C. 7~180일
- D. 1~30일

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Standard 정책 instant restore는 **1~5일**(기본 2일). Enhanced는 **1~30일**(기본 7일). 선택지 D는 Enhanced 범위입니다.

---

*모의시험 4 — 중간 길이 한국어 (60문항)*