# AZ-104 Microsoft Azure Administrator Associate — 모의시험 6 (한국어, 중간 길이)

원문: Attempt 1 / Results (세트 6)  
**문제·보기는 중간 길이 한국어입니다.** 지문 1–2문장, 보기는 짧은 구 형식.  
형식: 문제 → 보기 → 도메인 → 정답 → 해설

---

### 문제 1
비용 예산이 임계값을 넘으면 Logic App을 호출해 자동 조치를 실행하려 합니다. 예산에 **Action group**을 연결할 수 있는 범위는?

- A. MG, 구독, RG
- B. 관리 그룹만
- C. Billing account / billing profile만
- D. 구독과 리소스 그룹만

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 예산은 MG·구독·RG에 만들 수 있으나, **Action group 연동은 구독·RG 범위**에서만 지원됩니다.

---

### 문제 2
가상 네트워크 서브넷에 배포한 Azure Container Instances 그룹이 아웃바운드로 인터넷에 접속해야 합니다. ACI에 공용 IP를 붙일 수 없을 때 적절한 구성은?

- A. Subnet에 service endpoint
- B. ACI 앞에 Load Balancer
- C. Subnet에 NAT gateway
- D. Container group에 공인 IP

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** VNet에 배치된 ACI의 아웃바운드 인터넷은 **NAT gateway(및 공용 IP)** 로 나갑니다. VNet ACI에는 컨테이너 그룹 단위 공인 IP가 없습니다.

---

### 문제 3
Entra 동적 그룹 규칙에서 부서가 Sales, Marketing, Finance인 사용자만 멤버로 넣으려 합니다. 규칙 평가 처리 시간을 줄이는 표현은?

- A. `user.department -match "Sales|Marketing|Finance"`
- B. `user.department -contains "Sales, Marketing, Finance"`
- C. `(eq Sales) -or (eq Marketing) -or (eq Finance)`
- D. `user.department -in ["Sales", "Marketing", "Finance"]`

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 목록에 포함 여부는 **`-in`** 이 여러 `-or`나 `-match`보다 효율적으로 평가됩니다.

---

### 문제 4
새로 만든 구독이 항상 루트 대신 **Onboarding** 관리 그룹 아래로 들어가게 하려 합니다. 필요한 설정은?

- A. 각 구독의 parent MG 속성
- B. Policy로 구독 이동
- C. Onboarding MG에서 default collection
- D. 루트 MG 설정의 default management group

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 신규 구독의 기본 배치는 **루트 관리 그룹의 default management group** 으로 지정합니다.

---

### 문제 5
Azure Backup으로 Azure Files **Vault-Standard** 복구 계층을 씁니다. 이 계층에서 지원하는 복원 방식은?

- A. Full share → alternate location만
- B. Item-level → original location
- C. Full + item-level 어디든
- D. Full share → original location

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** Vault-Standard는 **전체 파일 공유를 대체 위치로만** 복원합니다. 원본 위치 복원·파일 단위 복원은 지원하지 않습니다.

---

### 문제 6
User1에게 구독 **Contributor**가 할당되어 있습니다. User1이 다른 사용자에게 VM에 대한 Contributor 역할을 부여할 수 있습니까?

- A. 예 — MG에서 상속됨
- B. 예 — Contributor가 모든 리소스 관리 가능
- C. 아니요 — NotActions에 Authorization write 포함
- D. 아니요 — VM Contributor가 특권 역할

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **Contributor**는 리소스는 관리하지만 `Microsoft.Authorization/*/Write`가 **NotActions**에 있어 역할 할당은 할 수 없습니다.

---

### 문제 7
태그를 요구하는 Azure Policy를 배포합니다. 태그를 지원하지 않는 리소스 유형은 평가에서 제외하려 합니다. Policy **mode**는?

- A. Microsoft.Storage
- B. Indexed
- C. Enabled
- D. All

**도메인:** Manage Azure identities and governance

**정답:** B

**해설:** **Indexed** 모드는 태그·위치를 지원하는 리소스 유형만 정책 평가 대상에 포함합니다.

---

### 문제 8
Premium SSD로 OS 디스크와 데이터 디스크를 연결했습니다. Azure가 적용하는 **기본** host caching 조합은?

- A. OS None / Data ReadWrite
- B. OS ReadOnly / Data None
- C. OS ReadWrite / Data ReadOnly
- D. OS ReadWrite / Data ReadWrite

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** Premium SSD 기본값은 OS 디스크 **ReadWrite**, 데이터 디스크 **ReadOnly** 입니다.

---

### 문제 9
같은 container group에 C1(요청 1 vCPU·2 GiB), C2(요청 2 vCPU·4 GiB)를 두고 limit를 지정하지 않았습니다. C1이 사용할 수 있는 최대 CPU·메모리는?

- A. 3 CPU / 6 GB
- B. 2 CPU / 4 GB
- C. 1 CPU / 2 GB
- D. 지역 상한까지 무제한

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** limit가 없으면 컨테이너 최대 사용량은 **request와 동일**하므로 C1은 1 vCPU·2 GiB입니다.

---

### 문제 10
VM 간 통신 지연을 줄이면서 랙·유지보수 단위 장애에는 격리하고 싶습니다. 데이터센터 전체 장애까지 맞출 필요는 없습니다. 적합한 가용성 구성은?

- A. Availability zones
- B. Availability set
- C. 가용성 구성 없이 지역 배포
- D. Proximity placement group만(AS 없음)

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **Availability set**은 업데이트·장애 도메인으로 VM을 나누며, AZ 수준의 데이터센터 격리 SLA는 제공하지 않습니다.

---

### 문제 11
Application Gateway에서 `/images/*` 경로가 기본 풀로만 가고, **ImagesRule**이 basic 유형입니다. Image 전용 백엔드로 보내려면?

- A. ImageServerPool용 basic 규칙 추가
- B. ImageServerPool health probe 수정
- C. Listener를 multi-site로 변경
- D. ImagesRule을 path-based로 변경

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** URL 경로별 라우팅에는 **path-based** 규칙과 URL path map이 필요합니다. Basic 규칙만으로는 경로 분기가 되지 않습니다.

---

### 문제 12
Azure SQL LTR 정책: 매월 첫 주 백업 12개월 보관, 연간 백업은 5년(매년 20주차). PowerShell로 설정할 cmdlet·매개 변수 조합은?

- A. `Set-AzSqlDatabaseBackupShortTermRetentionPolicy -MonthlyRetention P12M -YearlyRetention P5Y -WeekOfYear 20`
- B. `Set-AzSqlDatabaseBackupLongTermRetentionPolicy ... -DayOfYear 140`
- C. `...LongTerm... -MonthlyRetention 12 -YearlyRetention 5 -WeekOfYear 20`
- D. `Set-AzSqlDatabaseBackupLongTermRetentionPolicy -MonthlyRetention P12M -YearlyRetention P5Y -WeekOfYear 20`

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** LTR은 **Set-AzSqlDatabaseBackupLongTermRetentionPolicy** 이고, 보관 기간은 ISO 기간 **P12M**·**P5Y**, 연간 백업 주는 **WeekOfYear** 로 지정합니다.

---

### 문제 13
지역 내 8대 VM으로 웹 앱을 운영하며, 데이터센터 단위 장애에 최대한 격리하고 SLA **99.99%** 를 목표로 합니다. 권장 구성은?

- A. AS + proximity placement group
- B. Availability set, FD 3·UD 20
- C. Availability Zones 최소 2개
- D. 단일 AZ + 여러 fault domain

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** VM SLA **99.99%** 는 **가용성 영역을 2개 이상**에 분산할 때 해당 티어에 맞습니다.

---

### 문제 14
Log Analytics workspace **Workspace1**에서 User1이 로그만 조회하고, workspace 키나 설정은 바꿀 수 없어야 합니다. 할당할 역할은?

- A. Reader
- B. Log Analytics Reader
- C. Monitoring Reader
- D. Log Analytics Contributor

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** **Log Analytics Reader**는 쿼리·읽기는 가능하고, shared key 등 민감 작업은 NotActions로 막습니다.

---

### 문제 15
App Service에 커스텀 도메인과 TLS를 붙입니다. **같은 공용 IP**에 도메인마다 다른 인증서를 쓰고 비용을 줄이려 합니다. 바인딩 유형은?

- A. App Service Managed Certificate
- B. SNI SSL
- C. Key Vault certificate
- D. IP 기반 SSL

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** **SNI SSL**은 한 IP에서 호스트별로 다른 인증서를 제공합니다. IP 기반 SSL은 전용 공용 IP가 필요해 비용이 큽니다.

---

### 문제 16
테넌트에 루트 관리 그룹이 이미 있습니다. 구독을 계층 깊이에 포함하지 않을 때, 루트 아래에 만들 수 있는 **추가** MG 레벨 최대는?

- A. 4
- B. 8
- C. 10
- D. 6

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 루트와 구독을 제외한 관리 그룹 **계층 깊이 상한은 6** 입니다.

---

### 문제 17
커스텀 역할에서 스토리지 **데이터 평면**으로 Blob 읽기만 허용하고, 계정 설정 관리 권한은 넣지 않습니다. 정의에 쓸 속성은?

- A. DataActions
- B. Actions
- C. NotDataActions
- D. NotActions

**도메인:** Manage Azure identities and governance

**정답:** A

**해설:** Blob 읽기 등 데이터 평면 권한은 **DataActions**에 정의합니다. Actions는 제어 평면 작업입니다.

---

### 문제 18
기존 AKS 클러스터에 **Windows user node pool**을 추가하려 합니다. 다중 풀을 지원하도록 먼저 갖춰야 할 구성은?

- A. Premium SSD storage class
- B. Kubernetes 1.16 이하
- C. Standard SKU load balancer
- D. 가용성 영역 최소 3개

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 다중 node pool은 **Standard Load Balancer**가 필요합니다. Basic LB 클러스터에는 풀을 추가할 수 없습니다.

---

### 문제 19
Microsoft Entra 관리 센터에서 CSV로 사용자를 대량 생성합니다. 업로드 파일에 **반드시** 포함해야 하는 열 조합은?

- A. Name, UPN, Email
- B. UPN, Initial password, Usage location, Department
- C. Name, UPN, Initial password, Block sign in
- D. Name, First/Last name, UPN

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 대량 추가 CSV 필수 열은 **Name, user name(UPN), Initial password, Block sign in** 입니다.

---

### 문제 20
서브넷을 App Service 등에 **위임**했습니다. 위임으로 인해 적용되는 제한으로 맞는 것은?

- A. 위임 서브넷에 private endpoint 배포 불가
- B. Service endpoint 사용 불가
- C. NSG 연결 불가
- D. UDR 적용 불가

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 위임된 서브넷에는 **private endpoint를 배포할 수 없습니다**. 다른 선택지는 일반적으로 위임만으로 금지되지 않습니다.

---

### 문제 21
Azure Files가 **Microsoft Entra Domain Services** 인증을 쓰는 중입니다. 같은 계정을 온프레미스 AD DS로 바꾸려면 **먼저** 해야 할 일은?

- A. Entra DS와 AD DS forest trust
- B. AD DS용 새 파일 공유 생성
- C. Entra DS 인증 비활성화
- D. AllowMultipleIdentitySources 플래그 설정

**도메인:** Implement and manage storage

**정답:** C

**해설:** 스토리지 계정당 identity source는 **하나**이므로, AD DS로 전환 전 **Entra DS 인증을 끄**야 합니다.

---

### 문제 22
VM NIC에 **NSG1**, 서브넷에 **NSG-Subnet1**이 연결되어 있습니다. 아웃바운드 TCP 80 평가 순서는?

- A. NSG-Subnet1만
- B. NSG-Subnet1 → NSG1
- C. NSG1만
- D. NSG1 → NSG-Subnet1

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** 아웃바운드는 **NIC에 연결된 NSG를 먼저**, 이어서 **서브넷 NSG**가 평가됩니다.

---

### 문제 23
구독에 이미 RBAC 역할 할당이 **3,500개** 있습니다. 100명 보안 그룹에 VM Contributor를 한 번에 부여하면 총 할당 수는?

- A. 그룹에는 RBAC 불가 → 실패
- B. 4,000 한도 초과 → 실패
- C. 할당 1개 추가, 총 3,501개
- D. 할당 100개 추가, 총 3,600개

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** 그룹에 대한 역할은 **할당 1개**로 처리되므로 기존 3,500에 **1을 더해 3,501**이 됩니다.

---

### 문제 24
App Service 앱 설정이 Key Vault **참조**로 시크릿을 가져오고, 특정 버전을 지정하지 않았습니다. Vault에서 시크릿을 회전한 뒤 앱에 반영되기까지 최대 시간은?

- A. 5분
- B. 24시간
- C. 1시간
- D. 즉시

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 버전 없는 Key Vault 참조는 캐시되며, 최신 값으로 갱신까지 **최대 24시간** 걸릴 수 있습니다.

---

### 문제 25
ARM 템플릿에서 조건 `deployStorage`가 참일 때만 Blob 서비스 **primary endpoint**를 출력하고, 거짓이면 빈 문자열을 내보냅니다. output 값 식은?

- A. `if(deployStorage) storageAccount... else ''`
- B. `storageAccount... ?? ''`
- C. `deployStorage ? storageAccount.properties.primaryEndpoints.blob : ''`
- D. `deployStorage && storageAccount...`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 조건부 값은 Bicep/ARM **삼항 연산자** `condition ? trueValue : falseValue` 형태로 작성합니다.

---

### 문제 26
Azure Monitor **Workbook**에서 구독 VM 목록과 location·tags를 한 화면에 보여주려 합니다. 데이터 소스로 쓸 서비스는?

- A. Azure Monitor Metrics
- B. Azure Monitor Logs
- C. Azure Resource Graph
- D. Custom Endpoint

**도메인:** Monitor and maintain Azure resources

**정답:** C

**해설:** 리소스 인벤토리·메타데이터 질의에는 **Azure Resource Graph**가 적합합니다.

---

### 문제 27
중첩 배포에서 모듈 `storageModule`이 출력한 `storageEndpoint`를 상위 템플릿 변수에 넣습니다. 올바른 참조 구문은?

- A. `outputs.storageModule.storageEndpoint`
- B. `storageModule.outputs.storageEndpoint`
- C. `storageModule.storageEndpoint`
- D. `reference(storageModule).storageEndpoint`

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** 모듈 출력은 **`모듈이름.outputs.출력이름`** 으로 참조합니다.

---

### 문제 28
**ASG-Web**에 Subnet1의 VM1 NIC가 연결되어 있습니다. Subnet2의 VM2 NIC를 같은 ASG에 넣을 수 있는 조건은?

- A. 같은 서브넷에 있음
- B. ASG와 같은 리소스 그룹
- C. NIC에 NSG가 연결됨
- D. VM1과 같은 가상 네트워크

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Application Security Group 멤버는 **동일 VNet**에 있는 NIC만 포함할 수 있습니다.

---

### 문제 29
CI/CD 서비스 주체가 ACR에 이미지를 **push·pull**만 하고 다른 관리 권한은 최소화하려 합니다. 할당할 역할은?

- A. AcrPush
- B. Owner
- C. AcrPull
- D. Contributor

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** **AcrPush**는 레지스트리에 push와 pull을 허용하고, 삭제·구성 변경 같은 관리 작업은 포함하지 않습니다.

---

### 문제 30
Azure File Sync와 **cloud tiering**을 쓰습니다. C: 시스템 NTFS, D: 데이터 NTFS, E: ReFS 볼륨이 있습니다. tiering 가능한 볼륨은?

- A. D와 E
- B. 세 볼륨 모두
- C. D만
- D. C와 D

**도메인:** Implement and manage storage

**정답:** C

**해설:** Cloud tiering은 **비시스템 NTFS 볼륨**만 지원합니다. 시스템 드라이브와 ReFS는 대상이 아닙니다.

---

### 문제 31
Site-to-Site VPN에서 BGP를 사용합니다. 특정 서브넷 VM이 온프레미스에서 학습한 BGP 경로를 쓰지 않게 하려면 route table에서?

- A. Virtual network gateway route propagation = Disabled
- B. 온프레미스 접두사마다 UDR, next hop None
- C. VPN gateway에서 BGP 비활성화
- D. 서브넷에서 route table 연결 해제

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 서브넷 route table에서 **게이트웨이 경로 전파를 끄면** BGP로 받은 경로가 해당 서브넷에 전파되지 않습니다.

---

### 문제 32
Blob **container1**의 객체를 서드 파티에 **읽기만** 허용하고, 만료와 최소 권한을 맞추려 합니다. 권장 SAS 유형은?

- A. User delegation SAS
- B. Service SAS + stored access policy
- C. Service SAS
- D. Account SAS

**도메인:** Implement and manage storage

**정답:** A

**해설:** Entra ID·RBAC와 연계된 **user delegation SAS**가 시간 제한·최소 권한에 유리합니다.

---

### 문제 33
구독에 **GPv1** storage1과 **GPv2** storage2가 있습니다. private endpoint를 연결할 수 있는 계정은?

- A. 둘 다 불가
- B. storage1만
- C. 둘 다 가능
- D. storage2만

**도메인:** Implement and manage storage

**정답:** D

**해설:** Private endpoint는 **GPv2(또는 해당 세대)** 스토리지에만 지원되므로 storage2만 가능합니다.

---

### 문제 34
Lifecycle 관리 규칙에서 Blob이 생성 후 30일이 되면 cool 이동·archive 이동·삭제 조건을 **모두** 만족합니다. 실제로 적용되는 동작은?

- A. tierToCool
- B. tierToArchive
- C. 세 동작 순차 실행
- D. delete

**도메인:** Implement and manage storage

**정답:** D

**해설:** 같은 시점에 여러 동작이 겹치면 **비용이 가장 낮은(최종) 동작**인 delete가 선택됩니다.

---

### 문제 35
Application Gateway HTTP 80 리스너에서 `/images/*`는 ImagePool, `/video/*`는 VideoPool로 보내려 합니다. 필요한 구성은?

- A. path-based rule + URL path map
- B. basic rule + 다중 백엔드 풀
- C. rewrite rule set
- D. multi-site listeners(포트 분리)

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 경로별 백엔드 분기는 **path-based routing**과 **URL path map**으로 구현합니다.

---

### 문제 36
Azure Firewall 위협 인텔리전스가 기본값 **Alert only** 입니다. 악성 IP를 **경고하고 차단**하도록 바꾸려면?

- A. TI allowlist에 악성 IP 추가
- B. IDPS를 Alert and Deny로 변경
- C. TI 모드를 Alert and deny로 변경
- D. 수동 network deny 규칙 추가

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** 위협 인텔리전스 모드를 **Alert and deny**로 설정하면 알림과 함께 트래픽을 차단합니다.

---

### 문제 37
리소스 그룹 RG1에 스토리지 계정과 VNet이 있습니다. ARM 템플릿에는 VM만 정의했고 배포 모드는 **Complete**입니다. 배포 후 RG1 상태는?

- A. SA·VNet 유지, VM만 생성
- B. 템플릿 불완전으로 배포 실패
- C. SA·VNet 삭제, VM 생성
- D. SA·VNet이 기본값으로 갱신

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** **Complete** 모드는 RG를 템플릿 내용과 일치시키므로, 템플릿에 없는 리소스는 **삭제**됩니다.

---

### 문제 38
30일 미접근 Blob을 cool로 내리고, 이후 접근 시 다시 hot으로 올리는 정책을 쓰려 합니다. Policy 적용 **전에** 스토리지 계정에서 켤 기능은?

- A. Blob soft delete
- B. Blob versioning
- C. Access time tracking
- D. Hierarchical namespace

**도메인:** Implement and manage storage

**정답:** C

**해설:** 마지막 접근 시간 기반 tiering 정책을 쓰려면 스토리지 계정에서 **Access time tracking**을 먼저 켜야 합니다.

---

### 문제 39
관리 그룹 계층에서 루트 MG와 구독 노드는 깊이 계산에서 제외합니다. 그 아래 MG **깊이 상한**은?

- A. 4
- B. 10
- C. 8
- D. 6

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 루트·구독을 제외한 관리 그룹 계층은 **최대 6단계**까지 허용됩니다.

---

### 문제 40
App Service가 Key Vault **참조**로 시크릿을 읽고, Vault는 RBAC만 사용합니다. 앱의 관리 ID에 줄 **최소** 역할은?

- A. Key Vault Secrets User
- B. Key Vault Administrator
- C. Key Vault Reader
- D. Key Vault Contributor

**도메인:** Deploy and manage Azure compute resources

**정답:** A

**해설:** 시크릿 값 Get에는 **Key Vault Secrets User**가 최소 권한입니다. Reader는 메타데이터만 볼 수 있습니다.

---

### 문제 41
리소스 그룹 RG1에 **CanNotDelete** 리소스 잠금이 있습니다. RG 안의 VM에 미치는 영향은?

- A. 수정·시작 불가
- B. VM마다 개별 잠금 필요
- C. 잠금 상속 → VM 삭제 불가
- D. RG만 보호, VM은 삭제 가능

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **CanNotDelete**는 하위 리소스에 **상속**되어 VM 삭제를 막지만, 일반 변경·전원 상태 변경은 가능합니다.

---

### 문제 42
Entra Domain Services 인증 Azure Files 공유에서 User1이 파일 읽기·쓰기·삭제는 하되 NTFS ACL 변경은 하지 않아야 합니다. 역할은?

- A. SMB Share Elevated Contributor
- B. SMB Share Reader
- C. Storage Account Contributor
- D. SMB Share Contributor

**도메인:** Implement and manage storage

**정답:** D

**해설:** **SMB Share Contributor**는 공유 데이터 읽기·쓰기·삭제까지 허용하고, ACL 변경은 Elevated Contributor 권한입니다.

---

### 문제 43
Microsoft Graph PowerShell로 사용자를 만들고 속성을 업데이트합니다. `Connect-MgGraph`에 필요한 **Application** 권한 스코프는?

- A. User.ReadBasic.All
- B. Group.ReadWrite.All
- C. User.Read.All
- D. User.ReadWrite.All

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 사용자 생성·수정에는 **User.ReadWrite.All** 애플리케이션 권한이 필요합니다.

---

### 문제 44
구독의 Azure 리소스는 모두 관리하되 **RBAC 역할 할당**은 하지 않아야 하는 역할은?

- A. Owner
- B. User Access Administrator
- C. Reader
- D. Contributor

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** **Contributor**는 리소스 관리는 가능하지만 역할 할당 권한이 없습니다.

---

### 문제 45
Application Gateway 단일 HTTP 80 리스너에서 `/images/*`, `/video/*`, 그 외 경로를 서로 다른 백엔드 풀로 보냅니다. 사용할 규칙 유형은?

- A. Basic + 다중 listener
- B. Path-based routing
- C. Basic 규칙 3개
- D. Basic + URL rewrite

**도메인:** Implement and manage virtual networking

**정답:** B

**해설:** URL 경로별 백엔드 분기는 **Path-based routing** 과 path map으로 구성합니다.

---

### 문제 46
Blob을 cool 계층에 둔 뒤 cold로 옮길 때 **조기 삭제 요금**을 피하려면 cool에 최소 며칠 보관해야 합니까?

- A. 30일
- B. 180일
- C. 60일
- D. 90일

**도메인:** Implement and manage storage

**정답:** A

**해설:** Cool tier **최소 보관 기간은 30일**입니다. Cold·Archive는 각각 90일·180일입니다.

---

### 문제 47
Blob storage에 private endpoint와 private DNS zone을 만들었습니다. VNet1 VM이 private FQDN을 private IP로 해석하지 못합니다. 가장 흔한 원인은?

- A. Storage 방화벽 차단
- B. PE가 다른 지역에 있음
- C. Blob versioning 미사용
- D. Private DNS zone이 VNet1에 링크 안 됨

**도메인:** Implement and manage storage

**정답:** D

**해설:** Private DNS zone을 VNet에 **가상 네트워크 링크**하지 않으면 VM이 privatelink 이름을 해석하지 못합니다.

---

### 문제 48
팀이 Azure Monitor **Workbook**을 공유 편집·저장해야 합니다. Monitoring Reader 외에 추가할 **최소** 역할은?

- A. Monitoring Contributor
- B. Workbook Contributor
- C. Reader
- D. Log Analytics Reader

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Workbook 생성·편집에는 **Workbook Contributor**가 Monitoring Reader보다 좁은 최소 권한입니다.

---

### 문제 49
VM Insights가 수집한 게스트 성능 데이터가 저장되는 Log Analytics 테이블(또는 데이터 집합)은?

- A. Event Hubs
- B. Storage blob
- C. Azure Monitor Metrics(Guest)
- D. Log Analytics InsightsMetrics

**도메인:** Monitor and maintain Azure resources

**정답:** D

**해설:** VM Insights 성능 시계열은 Log Analytics의 **InsightsMetrics** 테이블에 기록됩니다.

---

### 문제 50
VNet 안에서 storage Blob FQDN을 조회하면 privatelink 이름과 사설 IP가 나옵니다. **공용 인터넷**에서 같은 스토리지 FQDN을 조회하면?

- A. NXDOMAIN
- B. 사설 IP 10.0.0.5
- C. storage 계정 공인 IP
- D. privatelink FQDN + 사설 IP

**도메인:** Implement and manage storage

**정답:** C

**해설:** Private DNS는 연결된 VNet에서만 적용되므로, 인터넷 조회는 **스토리지 공용 엔드포인트 IP**를 돌려줍니다.

---

### 문제 51
테넌트에서 MFA와 SSPR을 모두 쓰고, **Combined security information registration**을 켰습니다. SSPR은 전 사용자·인증 방법 2개입니다. 첫 로그인 시 사용자 경험은?

- A. MFA 먼저, 24시간 후 SSPR
- B. SSPR 등록만 먼저
- C. 한 번 등록으로 MFA·SSPR 둘 다
- D. MFA·SSPR 별도 마법사

**도메인:** Manage Azure identities and governance

**정답:** C

**해설:** **Combined registration**은 MFA와 SSPR 방법을 **한 번의 등록 흐름**에서 같이 등록합니다.

---

### 문제 52
Azure Firewall에 DNAT, Network, Application 규칙이 모두 있습니다. 인바운드 HTTPS에 대한 처리 **순서**는?

- A. 규칙 우선순위 숫자만 적용
- B. Network → Application → DNAT
- C. Application → DNAT → Network
- D. DNAT → Network → Application

**도메인:** Implement and manage virtual networking

**정답:** D

**해설:** Azure Firewall 평가 순서는 **DNAT → Network → Application** 입니다.

---

### 문제 53
Blob **soft delete**가 30일이고 versioning은 꺼져 있습니다. 실수로 삭제한 **file1.txt**를 복구하려면?

- A. Undelete Blob
- B. Container soft delete 사용
- C. 이전 버전 Promote
- D. Archive에서 Hot으로 복사

**도메인:** Monitor and maintain Azure resources

**정답:** A

**해설:** versioning 없을 때 삭제 Blob은 **Undelete Blob**으로 soft-deleted 상태에서 되살립니다.

---

### 문제 54
같은 NTFS 볼륨에 Azure File Sync 서버 엔드포인트를 3개 두었고, cloud tiering **volume free space** 정책을 각각 15%·20%·30%로 설정했습니다. 실제 적용되는 값은?

- A. 30%
- B. 엔드포인트별 독립
- C. 15%
- D. 평균 약 21.67%

**도메인:** Implement and manage storage

**정답:** A

**해설:** 한 볼륨에 여러 엔드포인트가 있으면 **가장 높은 free space 비율**이 볼륨 전체에 적용됩니다.

---

### 문제 55
Azure Bastion으로 RDP·SSH 기본 포트(3389/22)가 아닌 **사용자 지정 포트**로 접속하려 합니다. 필요한 최소 SKU는?

- A. Standard
- B. Premium
- C. Developer
- D. Basic

**도메인:** Implement and manage virtual networking

**정답:** A

**해설:** 사용자 지정 포트는 **Standard 이상** Bastion SKU에서 지원됩니다.

---

### 문제 56
Azure Backup으로 Azure Files 백업이 갑자기 실패합니다. 스토리지 계정과 공유는 그대로입니다. 가장 유력한 원인은?

- A. Access tier 변경
- B. 파일 공유 스냅샷 200개 한도
- C. Recovery Services Vault RG 이동
- D. Soft delete 비활성

**도메인:** Monitor and maintain Azure resources

**정답:** B

**해설:** Azure Files는 공유당 스냅샷 **최대 200개** 한도가 있어 초과 시 백업이 실패할 수 있습니다.

---

### 문제 57
메인 ARM 템플릿이 URL의 **linked template**을 호출합니다. 중첩 배포에 해당하는 리소스 유형은?

- A. Microsoft.Resources/links
- B. Microsoft.Resources/deployments
- C. Microsoft.Web/serverfarms
- D. Microsoft.Resources/templateSpecs

**도메인:** Deploy and manage Azure compute resources

**정답:** B

**해설:** Linked/nested 배포는 **Microsoft.Resources/deployments** 리소스에 templateLink로 정의합니다.

---

### 문제 58
Microsoft Entra **Free** 테넌트에서 부서 속성 기반 **동적** 보안 그룹을 쓰려 합니다. 먼저 필요한 작업은?

- A. Assigned security group 생성
- B. Groups Administrator 역할 할당
- C. Entra Connect 동기화
- D. Entra ID P1 또는 P2로 업그레이드

**도메인:** Manage Azure identities and governance

**정답:** D

**해설:** 사용자 기반 동적 그룹은 **Entra ID P1/P2** 라이선스가 필요합니다. Free에서는 제한됩니다.

---

### 문제 59
프로덕션 App Service에 배포 슬롯 **staging**으로 트래픽 **15%**를 라우팅하려 합니다. Azure CLI 명령은?

- A. `az webapp deployment slot swap ...`
- B. `az webapp config set ... trafficPercentage`
- C. `az webapp traffic-routing set --distribution staging=15 ...`
- D. `az webapp deployment slot auto-swap ...`

**도메인:** Deploy and manage Azure compute resources

**정답:** C

**해설:** 슬롯별 트래픽 비율은 **`az webapp traffic-routing set`** 과 `--distribution`으로 설정합니다.

---

### 문제 60
공용 DNS 영역 **contoso.com** apex를 Azure Traffic Manager에 연결하려 했더니 apex **CNAME** 오류가 납니다. 올바른 DNS 레코드 구성은?

- A. Apex NS/SOA 삭제 후 CNAME
- B. Apex에 MX → Traffic Manager
- C. Apex에 alias A → Traffic Manager
- D. www CNAME + URL redirect만

**도메인:** Implement and manage virtual networking

**정답:** C

**해설:** DNS apex에는 CNAME을 둘 수 없으므로 **alias 레코드(A 또는 AAAA)** 로 Traffic Manager 프로필을 가리킵니다.

---

*모의시험 6 한글 정리.*