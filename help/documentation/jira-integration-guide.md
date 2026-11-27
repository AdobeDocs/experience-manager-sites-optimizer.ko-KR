---
title: Sites Optimizer과 Jira 통합
description: 코드 패치 첨부 파일이 있거나 없는 기회 문제에서 Jira Cloud를 준비하고, AEM Sites Optimizer에 연결하고, Jira 티켓을 만드는 방법에 대해 알아봅니다.
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 02af6a1c4620fb1db77dbbb233ec9f7a1c8d5d9d
workflow-type: tm+mt
source-wordcount: '2746'
ht-degree: 3%
---

# Sites Optimizer과 Jira 통합

영업 기회 문제를 AEM Sites Optimizer을 종료하지 않고 Jira 티켓으로 전환합니다. 각 티켓에는 영향을 받는 페이지, 문제 세부 정보 및 제안된 수정 사항이 포함되어 있으므로 팀이 Jira에서 작업을 계획하고 추적할 수 있습니다. 선택한 문제에 대해 코드 패치가 제안되면 Sites Optimizer이 이 패치를 티켓에 연결합니다.

<!-- VIDEO TODO: end-to-end overview (connect, configure, create). Upload through Experience League, then replace this comment with the video shortcode using the hosted video ID. -->

>[!NOTE]
>
>통합은 **Jira Cloud** 사이트에서만 작동합니다. Jira 데이터 센터 및 Jira 서버는 지원되지 않습니다.

<!-- CONFIRM: availability wording. Trial users get the integration by default. Confirm what to tell paid customers (enablement through the account team / CSE?). The Create Jira ticket dialog shows a Beta badge, so confirm whether to say Beta or Early Access. -->

>[!AVAILABILITY]
>
>지원되는 기회에 대해 **설정** 또는 **티켓 만들기**&#x200B;에서 **Jira Cloud에 연결**&#x200B;이 표시되지 않으면 계정 팀이나 고객 성공 엔지니어에게 문의하십시오.

## 작동 방식 {#how-it-works}

통합을 설정하려면 다음 세 단계를 수행해야 합니다.

| 스테이지 | 누가 합니까 | 위치 |
|---|---|---|
| [계정 준비](#prerequisites) | Jira 사이트 관리자 및 Adobe 조직 관리자 | 아틀라시안 행정부와 Adobe Admin Console |
| [Jira 연결 및 기본값 설정](#configure-jira) | 연결을 인증하는 Sites Optimizer 사용자 | Sites Optimizer의 **설정** |
| [티켓 만들기](#create-tickets) | 기회에 대해 일하는 모든 사람 | 영업 기회 페이지 |

조직에 대해 처음 두 단계를 한 번 완료합니다. 그 후에는 액세스 권한이 있는 모든 사용자가 지원되는 기회에서 티켓을 만들 수 있습니다.

## 계정 준비 {#prerequisites}

Sites Optimizer은 연결을 인증하는 계정을 대신하여 Jira 티켓을 만듭니다. 연결하기 전에 Jira와 Adobe 모두에서 해당 계정을 준비합니다. 이 단계는 모든 Jira Cloud 사이트에 적용됩니다.

>[!TIP]
>
>개인 계정 대신 연결을 위한 전용 서비스 계정(예: `aso-jira@yourcompany.com`)을 사용하세요. 개인 계정이 작동하지만 권장되지 않습니다. 티켓은 해당 사용자를 대신하여 만들어지며 액세스에 따라 연결이 달라집니다.

### 계정을 Jira 사이트에 초대 {#invite-to-jira}

1. [admin.atlassian.com](https://admin.atlassian.com)&#x200B;(으)로 이동하여 조직을 선택하고 **사용자 초대**&#x200B;를 선택합니다.

   사용자 초대 빠른 작업이 포함된 ![Atlassian 관리 개요 페이지](./assets/jira-integration/atlassian-invite-users.png){align="center"}

1. 계정의 이메일 주소를 입력합니다.
1. **앱** 목록에서 **Jira**&#x200B;을(를) 찾아 **역할**&#x200B;을(를) **사용자**(으)로 설정합니다. 할당된 하나의 스페이스에만 액세스할 수 있는 **Guest**&#x200B;을(를) 사용하지 마십시오.

   ![Jira 역할이 User로 설정된 사용자 초대 대화 상자](./assets/jira-integration/atlassian-invite-role-user.png){align="center"}

1. **그룹 구성원**&#x200B;을(를) 기본 Jira 그룹인 `jira-users-<site>`(으)로 설정합니다. 제품 액세스 권한과 기본 제공 **멤버** 프로젝트 역할을 부여합니다.

   ![기본 jira-users 그룹이 강조 표시된 그룹 구성원 목록](./assets/jira-integration/atlassian-invite-group-membership.png){align="center"}

1. 역할이 **사용자**&#x200B;이고 그룹이 `jira-users-<site>`인지 확인한 다음 **초대 보내기**&#x200B;를 선택하십시오.

초대된 계정은 초대를 수락하고 Atlassian 계정으로 로그인하거나 계정을 만듭니다.

>[!IMPORTANT]
>
>Sites Optimizer에서 티켓을 만들려는 모든 Jira 프로젝트에서 문제를 만들려면 계정에서 문제를 만들 수 있어야 합니다. 프로젝트에서 사용자 지정 권한 체계를 사용하는 경우 Jira 관리자에게 계정에 **문제 만들기** 권한을 부여하도록 요청하십시오.

### 계정에 Sites Optimizer 액세스 권한 부여 {#grant-aso-access}

Jira 연결을 인증하는 계정은 조직의 Sites Optimizer에 로그인할 수 있어야 합니다. 해당 액세스 권한을 부여하는 방법은 Sites Optimizer 플랜에 따라 다릅니다.

>[!BEGINTABS]

>[!TAB 유료 고객]

Adobe Admin Console에서 AEM Sites Optimizer 제품 프로필에 계정을 추가합니다.

1. [adminconsole.adobe.com](https://adminconsole.adobe.com)&#x200B;(으)로 이동하여 **제품** > **Adobe Experience Manager Sites Optimizer**&#x200B;을(를) 선택합니다.
1. 계정에 필요한 제품 프로필을 선택합니다. Jira 통합은 모든 Sites Optimizer 제품 프로필에서 사용할 수 있습니다.

   ![Sites Optimizer 제품 프로필을 표시하는 Adobe Admin Console](./assets/jira-integration/admin-console-product-profiles.png){align="center"}

1. **사용자** 탭을 선택하고 **사용자 추가**&#x200B;를 선택하고 계정의 전자 메일 주소를 입력한 다음 **저장**&#x200B;을 선택합니다.

제품 프로필 및 역할에 대한 자세한 내용은 [사용자 권한 관리](/help/documentation/manage-permissions.md)를 참조하십시오.

>[!TAB 평가판 고객]

Sites Optimizer 평가판에는 Admin Console의 Sites Optimizer 제품 프로필이 포함되지 않습니다. 대신 계정은 Adobe 조직의 Adobe Experience Manager에 액세스해야 합니다.

1. 계정이 Adobe 조직의 사용자인지 확인합니다.
1. 계정에 다음 제품 중 하나 이상에 대한 제품 프로필이 할당되어 있는지 확인합니다.

   * **Adobe Experience Manager as a Cloud Service**
   * **Adobe Experience Manager Managed Services**
   * **Adobe Experience Manager Edge Delivery Services**

   계정에 이러한 제품 프로필 중 하나가 없으면 Adobe 조직의 시스템 관리자에게 [Adobe Admin Console](https://adminconsole.adobe.com)에서 할당하도록 요청하십시오.

1. 계정으로 Sites Optimizer에 로그인하고 조직을 선택합니다. [Sites Optimizer 평가판](/help/documentation/trial.md)을 참조하세요.

>[!ENDTABS]

>[!IMPORTANT]
>
>Jira 연결을 승인하는 Adobe 조직 **이전**&#x200B;에 계정을 추가합니다. 그렇지 않으면 &quot;이 조직의 멤버가 아닙니다.&quot;와 함께 연결에 실패합니다.

## Jira 연결 및 티켓 기본값 설정 {#configure-jira}

<!-- VIDEO TODO: connect and configure Jira (about 60 seconds). -->

### Jira에 연결 {#connect-to-jira}

<!-- CONFIRM: only an administrator can connect Jira and set ticket creation defaults? Carried over from PR #162; not confirmed. -->

1. 준비한 계정으로 Sites Optimizer에 로그인합니다.
1. **설정**&#x200B;을 선택하고 **Jira Cloud에 연결** 섹션으로 이동합니다. 새 연결에 **연결되지 않음** 상태가 표시됩니다.

   ![연결 안 됨 상태의 Jira Cloud에 연결 섹션을 표시하는 설정 페이지](./assets/jira-integration/settings-jira-not-connected.png){align="center"}

1. **Jira Cloud에 연결**&#x200B;을 선택합니다.
1. Atlassian 페이지에서 연결을 승인하고 메시지가 표시되면 Jira 사이트를 선택합니다.

   <!-- SCREENSHOT TODO: ![Atlassian authorization page listing the Jira site to connect](./assets/jira-integration/atlassian-authorize-site.png){align="center"} -->

Sites Optimizer으로 돌아오면 상태가 **연결됨**(으)로 변경되고 섹션에 Jira 사이트 URL이 있는 **연결된 사이트**&#x200B;가 표시됩니다.

>[!NOTE]
>
>연결은 전체 조직에 적용됩니다. 모든 사이트 및 사용자가 공유하고 **설정**&#x200B;의 변경 내용은 모든 사용자에게 적용됩니다. 한 번에 하나의 Jira 사이트를 연결할 수 있습니다. 다른 Jira 사이트를 사용하려면 먼저 현재 사이트의 연결을 끊습니다.

### 티켓 생성 기본값 설정 {#ticket-defaults}

연결한 후 모든 티켓에 Sites Optimizer이 적용되는 기본값을 설정하십시오.

![연결된 상태, 연결된 Jira 사이트 및 티켓 만들기 기본 양식을 표시하는 Jira Cloud에 연결](./assets/jira-integration/settings-ticket-defaults.png){align="center"}

| 필드 | 필수 | 설명 |
|---|---|---|
| **프로젝트** | 예 | 티켓이 생성되는 Jira 프로젝트입니다. |
| **문제 유형** | 예 | 새 티켓에 대한 Jira 문제 유형(예: **Task**). 프로젝트를 선택하면 사용할 수 있습니다. |
| **레이블** | 아니요 | `aso` 또는 `sites-optimizer`과(와) 같이 모든 티켓에 레이블이 추가되었습니다. |
| **우선 순위** | 아니요 | 기본 티켓 우선 순위(예: **높음**, **Medium** 또는 **낮음**). |
| **상위 문제(epic)** | 아니요 | 티켓을 연결할 서사시의 키입니다(예: `ASO-42`). |

**기본값 저장**&#x200B;을 선택합니다. &quot;Ticket defaults saved&quot; 메시지가 변경을 확인합니다.

>[!IMPORTANT]
>
>**프로젝트**&#x200B;와(과) **문제 유형**&#x200B;을(를) 모두 설정할 때까지 티켓을 만들 수 없습니다. **우선 순위** 및 **상위 문제(epic)**&#x200B;는 대소문자를 포함하여 Jira 값과 정확히 일치해야 합니다.

기본값을 변경하면 새 티켓에만 적용됩니다. 이미 만든 티켓은 변경되지 않습니다. 티켓을 만들 때 저장된 기본값에 영향을 주지 않고 해당 티켓에 대한 이러한 값을 변경할 수 있습니다.

### 연결 확인 {#verify-connection}

설정이 작동하는지 확인합니다.

* **티켓 만들기 기본값**&#x200B;의 **프로젝트** 목록에 Jira 프로젝트가 표시됩니다.
* 영업 기회에서 티켓을 만들면 Jira 티켓 키 및 링크가 반환됩니다.
* 이 문제에 대해 코드 패치를 제안하면 티켓에 첨부 파일로 포함됩니다.

### 연결 관리 {#manage-connection}

**Jira Cloud에 연결** 섹션의 단추를 사용하여 연결을 관리하십시오.

* **Jira로 이동**: 연결된 Jira 사이트를 엽니다.
* **Jira에 다시 연결**: 상태가 **다시 권한 부여가 필요**&#x200B;인 경우 나타납니다. 이를 선택하고 동일한 Jira 사이트와의 연결을 다시 승인합니다.
* **연결 끊기**: **Jira 연결 끊기?**&#x200B;를 확인한 후 통합을 제거합니다. 다시 연결할 때까지 더 이상 기회에서 티켓을 만들 수 없습니다.
* **기본값 지우기**: 저장된 모든 기본값을 제거합니다. **프로젝트** 및 **문제 유형**&#x200B;을(를) 다시 설정할 때까지 티켓 만들기를 사용할 수 없습니다.

### 연결 오류 문제 해결 {#connection-errors}

| 메시지 | 할 일 |
|---|---|
| 이 조직의 멤버가 아닙니다. Jira에 연결하기 전에 관리자에게 자신을 추가해 달라고 요청합니다. | Adobe 조직 및 제품 프로필에 계정을 추가합니다. [계정에 Sites Optimizer 액세스 권한 부여](#grant-aso-access)를 참조하십시오. |
| 다른 Jira 사이트를 선택했습니다. 먼저 현재 연결을 끊은 다음 새 사이트를 연결합니다. | **연결 끊기**&#x200B;를 선택한 다음 원하는 Jira 사이트를 연결합니다. |
| 이 Jira 사이트에 대한 연결이 조직에 이미 있습니다. | 사이트가 이미 연결되어 있습니다. 연결을 검토하려면 **설정**&#x200B;을 여세요. |
| Jira 승인이 거부되었습니다. 다시 시도하고 메시지가 표시되면 액세스 권한을 부여하십시오. | **Jira Cloud에 연결**&#x200B;을 다시 선택하고 Atlassian 페이지에서 액세스를 허용합니다. |
| 인증 세션이 만료되었습니다. 다시 연결해 보십시오. | **Jira Cloud에 연결**&#x200B;을 다시 선택하고 10분 내에 Atlassian 인증을 완료합니다. |

## 기회에서 Jira 티켓 만들기 {#create-tickets}

다음 7개의 기회에서 티켓을 만들 수 있습니다.

* [누락된 대체 텍스트](/help/documentation/opportunities/missing-alt-text.md)
* [끊어진 백링크](/help/documentation/opportunities/broken-backlinks.md)
* [끊어진 내부 링크](/help/documentation/opportunities/broken-internal-links.md)
* [Core Web Vitals](/help/documentation/opportunities/core-web-vitals.md)
* [접근성 문제](/help/documentation/opportunities/accessibility-issues.md)(ARIA 레이블 수정)
* 색상 대비
* [Forms 접근성 문제](/help/documentation/opportunities/forms-accessibility-issues.md)

<!-- CONFIRM: the docs repo has no page for the Color contrast opportunity (accessibility-issues.md does not mention it). Link it once a page exists. -->

이 문서의 예제에서는 누락된 대체 텍스트, 끊어진 백링크 및 핵심 웹 바이탈을 사용합니다. 단계는 다른 기회에도 동일합니다.

<!-- VIDEO TODO: create a ticket from an opportunity (about 60-90 seconds). -->

### 티켓 만들기 {#create-a-ticket}

지원되는 모든 영업 기회에 대해 단계는 동일합니다.

1. 영업 기회를 열고 하나 이상의 문제를 선택합니다.
1. **티켓 만들기**&#x200B;를 선택합니다.

   Jira가 연결되어 있지 않으면 대신 페이지에 **Jira 구성**&#x200B;이 표시됩니다. 이 옵션을 선택하여 **설정**&#x200B;에서 Jira 섹션을 연 다음 [Jira 연결 및 티켓 기본값 설정](#configure-jira)을 완료합니다.

1. **Jira 티켓 만들기** 대화 상자에서 티켓 세부 사항을 검토합니다. 대화 상자는 기본값 및 선택한 문제에서 미리 채워집니다.
1. **만들기**&#x200B;를 선택합니다.

이 대화 상자에는 다음 필드가 포함되어 있습니다.

| 필드 | 설명 |
|---|---|
| **티켓 이름** | 티켓 요약. 필수. |
| **태그** | 레이블이 Jira 티켓에 추가되었습니다. |
| **프로젝트** | Jira 프로젝트. 필수. |
| **우선 순위** | 티켓 우선 순위입니다. |
| **문제 유형** | Jira 문제 유형. 필수. 먼저 프로젝트를 선택하십시오. |
| **Epic(상위)** | `ASO-42`과(와) 같은 상위 서사의 키입니다. |
| **문제 이름** 및 **문제 설명** | 선택한 문제마다 한 쌍씩. 티켓에 각 문제에 대해 표시되는 내용을 조정하도록 편집하십시오. |

Sites Optimizer은 티켓을 만들고 &quot;Jira ticket created&quot;를 보여 줍니다. 티켓의 Jira 키가 문제 목록의 **티켓 링크** 열에 링크로 나타납니다. 링크를 선택하여 Jira에서 티켓을 엽니다. 티켓이 없는 문제는 대시(-)가 표시됩니다.

![문제에 대해 만들어진 Jira 티켓의 키를 표시하는 티켓 링크 열이 있는 대체 텍스트 문제 목록 누락](./assets/jira-integration/ticket-link-column.png){align="center"}

>[!NOTE]
>
>문제를 두 개 이상 선택하면 Sites Optimizer에서 선택한 모든 문제를 나열하는 **하나의 그룹화된 티켓**&#x200B;을 만듭니다. 발행 별로 별도의 티켓이 만들어지지 않습니다. 각 문제는 하나의 티켓에만 속할 수 있습니다. 선택한 문제가 없거나 선택한 문제에 이미 티켓이 있는 경우 **티켓 만들기**&#x200B;를 사용할 수 없습니다. 티켓 링크를 이미 표시하는 문제를 지운 다음 **티켓 만들기**&#x200B;를 선택하십시오.

<!-- CONFIRM: the Accessibility dialog uses a single Title and Description editor (with Preview) instead of per-issue Issue Name/Issue Description cards. Decide whether to call this out. Also confirm the accessibility code-fix attachment wording: it is attached only when the code-patch auto-fix is enabled. -->

**문제 설명** 및 **설명** 필드에서 `**bold**`, `*italic*`, `- bullets` 및 번호 매기기 목록과 같은 Markdown을 사용할 수 있습니다. 서식을 확인하려면 **미리 보기**(으)로 전환하세요.

다음 예제에서는 모든 Sites Optimizer 고객이 사용할 수 있는 기회를 사용하므로 모든 플랜에 대해 동일한 경험을 확인할 수 있습니다. 첫 번째 예에서는 한 문제에 대한 티켓을 만들고, 두 번째 예에서는 여러 문제에 대한 티켓을 한 번에 만들고, 세 번째 예에서는 코드 패치 첨부 파일이 있는 티켓을 보여줍니다.

### 예: 한 가지 문제에 대한 티켓 만들기 {#example-single-issue}

하나의 수정 사항에 자체 소유자 또는 기한이 필요한 경우 단일 문제 티켓을 사용합니다. 이 예제에서는 **대체 텍스트 누락**&#x200B;을 사용합니다.

1. **대체 텍스트 없음**&#x200B;을 열고 이미지 하나를 선택하십시오.

   ![이미지 하나가 선택되어 있고 티켓 만들기 작업을 사용할 수 있는 대체 텍스트 기회가 없습니다](./assets/jira-integration/alt-text-select-issue.png){align="center"}

1. **티켓 만들기**&#x200B;를 선택합니다.
1. **Jira 티켓 만들기** 대화 상자에서 `[ASO] Missing alt text – found on https://www.adobe.com/kr/products/photoshop/generative-fill.html`과(와) 같이 미리 채워진 **티켓 이름**&#x200B;을(를) 유지하거나 편집하십시오.
1. **문제 이름** 및 **문제 설명**&#x200B;을 검토하십시오. 설명에 **페이지 URL**, **이미지 URL** 및 **제안된 대체 텍스트**&#x200B;가 나열됩니다.

   ![티켓 이름, 프로젝트, 문제 유형 및 하나의 문제 블록을 표시하는 대체 텍스트가 없는 경우 Jira 티켓 대화 상자를 만듭니다](./assets/jira-integration/alt-text-dialog.png){align="center"}

1. **만들기**&#x200B;를 선택합니다.

Jira 티켓에는 영향을 받는 페이지와 문제가 나열됩니다.

```markdown
**Affected pages:**
- https://www.adobe.com/kr/products/photoshop/generative-fill.html

---

**[ASO] Missing alt text – found on https://www.adobe.com/kr/products/photoshop/generative-fill.html**

**Page URL:** https://www.adobe.com/kr/products/photoshop/generative-fill.html

**Image URL:** https://www.adobe.com/kr/cc-shared/fragments/products/photoshop/generative-fill/personalization/media_1986ceaab1420f3df0c4ff92b962e01bd402c0d53.jpg?width=750&format=jpg&optimize=medium

**Suggested alt text:** Photoshop Generate Similar displays three variations of a red-and-green tomato on a plate.
```

![영향을 받는 페이지, 이미지 URL 및 제안된 대체 텍스트를 표시하는 누락된 대체 텍스트 문제 중 하나에서 Jira 티켓을 만들었습니다](./assets/jira-integration/alt-text-jira-ticket.png){align="center"}

### 예: 여러 문제에 대한 티켓 한 개 만들기 {#example-multiple-issues}

한 팀이 여러 문제를 함께 해결할 때 그룹화된 티켓을 사용합니다. 이 예제에서는 **끊어진 백링크**&#x200B;를 사용합니다.

1. **끊어진 백링크**&#x200B;를 열고 여러 개의 백링크를 선택합니다.
1. **티켓 만들기**&#x200B;를 선택합니다.
1. **Jira 티켓 만들기** 대화 상자에서 **티켓 이름**&#x200B;을 검토합니다. 몇 가지 문제를 선택하면 `[ASO] Broken backlink found – 2 pages`과(와) 같이 영향을 받는 페이지의 수가 표시됩니다. 대화 상자에 선택한 각 백링크에 대해 하나의 **문제 이름** 및 **문제 설명** 쌍이 표시됩니다.

   ![선택한 백링크마다 티켓 이름과 문제 블록을 하나씩 표시하는 끊어진 백링크에 대한 Jira 티켓 대화 상자를 만듭니다](./assets/jira-integration/broken-backlinks-dialog.png){align="center"}

1. 각 백링크에 대해 **손상된 대상 URL** 및 **제안된 리디렉션**&#x200B;을 검토하십시오. 사용 가능한 경우 설명에는 **AI 이유**&#x200B;도 포함됩니다. 영업 기회에서 제안된 리디렉션을 편집한 경우 티켓에서 편집한 URL을 사용합니다.
1. **만들기**&#x200B;를 선택합니다.

Sites Optimizer은 티켓 1개를 만듭니다. 이 목록에는 참조 페이지가 나열되며 그 뒤에는 각 백링크에 대한 섹션이 옵니다. 가로줄은 섹션을 구분합니다.

```markdown
**Referring pages:**

- https://archive.nytimes.com/www.nytimes.com/library/cyber/qa/101797qa.html
- https://www.theguardian.com/education/gcses2003/0,13395,976930,00.html

---

**[ASO] Broken backlink found – https://www.adobe.com/support/flash/how/subjects/jpdemo/**

**Broken target URL:** https://www.adobe.com/support/flash/how/subjects/jpdemo/

**Suggested redirect:** https://www.adobe.com/kr/support/flash/

---

**[ASO] Broken backlink found – https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English**

**Broken target URL:** https://www.adobe.com/shockwave/download/download.cgi?P1_Prod_Version=ShockwaveFlash&P5_Language=English

**Suggested redirect:** https://www.adobe.com/kr/shockwave/download/
```

![참조 페이지와 각 백링크에 대한 섹션을 표시하는 끊어진 두 개의 백링크에서 만든 Jira 티켓](./assets/jira-integration/broken-backlinks-jira-ticket.png){align="center"}

이제 두 개의 백링크는 그룹화된 티켓 하나에 속하기 때문에 **티켓 링크** 열에 동일한 Jira 키를 표시합니다.

![티켓에 있는 두 개의 백링크에 대한 티켓 링크 열에 표시된 동일한 Jira 티켓 키가 있는 끊어진 백링크 문제 목록](./assets/jira-integration/broken-backlinks-ticket-links.png){align="center"}

### 예: 코드 패치 첨부 파일이 있는 티켓 {#example-core-web-vitals}

Sites Optimizer에서 선택한 문제에 대한 코드 패치를 제안하면 패치가 Jira 티켓에 연결됩니다. 두 개 이상의 패치가 적용되는 경우 해당 패치가 하나의 파일로 결합되므로 개발자는 변경 사항을 검토하고 적용할 수 있습니다. 핵심 웹 바이탈이 일반적인 예입니다.

1. **핵심 웹 바이탈**&#x200B;을 열고 수정할 페이지를 선택합니다.
1. **티켓 만들기**&#x200B;를 선택합니다.
1. 대화 상자에서 **티켓 이름**(예: `[ASO] Core Web Vitals issue – 2 affected pages`)과 각 페이지에 대한 세부 정보를 검토하십시오.

   * **페이지**
   * **데스크톱 문제**: 데스크톱에서 실패한 지표와 그 값.
   * **모바일 문제**: 모바일에서 실패한 지표와 그 값.
   * **권장 사항**: 페이지에 대해 제안된 수정 사항입니다.

   ![티켓 필드를 표시하는 핵심 웹 바이탈에 대한 Jira 티켓 대화 상자 및 영향을 받는 한 페이지의 경우 데스크톱 문제, 모바일 문제 및 권장 사항 만들기](./assets/jira-integration/cwv-dialog.png){align="center"}

1. **만들기**&#x200B;를 선택합니다.

선택한 페이지에 대해 코드 패치가 권장되는 경우 단일 `.diff` 파일로 티켓에 첨부됩니다. 티켓에는 최대 3MB의 첨부 파일이 한 개만 첨부되어 있습니다. 제안하는 패치가 없을 경우 Sites Optimizer은 여전히 세부 정보 및 권장 사항이 있는 티켓을 생성하지만 첨부 파일은 없습니다.

>[!NOTE]
>
>선택한 항목의 결합된 코드 패치가 3MB보다 큰 경우 티켓을 만들 수 없습니다. 더 적은 페이지를 선택하고 티켓을 다시 만드십시오.

![첨부 파일 섹션의 결합된 코드 패치 파일을 사용하여 핵심 웹 바이탈에서 만든 Jira 티켓](./assets/jira-integration/cwv-jira-ticket-attachment.png){align="center"}

Jira 티켓에서 `.diff` 파일을 다운로드하고 코드 리포지토리(예: `git apply`)에 적용합니다. 파일에는 선택한 각 페이지에 대한 패치가 포함되어 있습니다.

![선택한 두 페이지 각각에 대해 하나의 변경 내용을 표시하는 결합된 코드 패치 파일](./assets/jira-integration/cwv-diff-file.png){align="center"}

변경 내용을 병합하기 전에 검토하십시오. 자세한 지침은 [코드 패치 준비](/help/documentation/opportunities/preparing-code-patches.md)를 참조하십시오.

## 각 티켓에 포함된 사항 {#ticket-contents}

| 기회 | 티켓 세부 사항 |
|---|---|
| 누락된 대체 텍스트 | 영향을 받는 페이지 및 각 이미지에 대한 페이지 URL, 이미지 URL 및 제안된 대체 텍스트. |
| 끊어진 백링크 | 페이지를 참조하고 각 백링크에 대해 끊어진 타겟 URL과 제안된 리디렉션입니다. 가능한 경우 AI 이론적 근거입니다. |
| 끊어진 내부 링크 | 페이지를 참조하고, 각 링크에 대해 끊어진 타겟 URL과 제안된 리디렉션입니다. 가능한 경우 AI 이론적 근거입니다. |
| Core Web Vitals | 영향을 받는 페이지 및 각 페이지의 경우 데스크탑 문제, 모바일 문제 및 권장 사항. 제안된 코드 패치가 티켓에 첨부됩니다. |
| 접근성 문제(ARIA 레이블 수정), 색상 대비 및 Forms 접근성 문제 | 영향을 받는 URL, 문제 설명, 잘못된 HTML의 위치 및 제안된 수정 사항. 코드 수정을 사용할 수 있으면 티켓에 첨부됩니다. |

## 티켓 만들기 문제 해결 {#ticket-errors}

Sites Optimizer에 &quot;Jira 티켓 생성 실패&quot;가 표시되면 다음을 확인하십시오.

* **프로젝트 및 문제 유형**: 선택한 프로젝트 및 문제 유형이 Jira에 아직 있으며 연결된 계정에서 해당 프로젝트에 문제를 만들 수 있습니다.
* **필수 필드**: Jira 프로젝트에는 사용자 지정 필수 필드와 같이 Sites Optimizer이 채우지 않는 추가 필드가 필요하지 않습니다. 추가 필수 필드 없이 프로젝트 또는 문제 유형을 선택하거나 Jira 관리자에게 이러한 필드를 선택 사항으로 만들어 달라고 요청하십시오.
* **우선 순위 및 상위**: **우선 순위** 및 **Epic(상위)**&#x200B;는 대소문자를 포함하여 Jira 사이트에 있는 값과 정확히 일치합니다.
* **첨부 파일 크기**: 코드 패치가 있는 티켓의 경우 결합된 패치가 3MB 이하입니다. 더 적은 수의 문제를 선택하고 다시 시도하십시오.
* **연결 상태**: **설정**&#x200B;에서 **Jira Cloud에 연결** 상태는 **연결됨**&#x200B;입니다. **다시 권한 부여 필요**&#x200B;가 표시되면 **Jira에 다시 연결**&#x200B;을 선택하십시오.

## 자주 묻는 질문 {#faq}

+++그룹화된 티켓 한 장 대신 발행물별로 티켓을 만들 수 있습니까?

아니요. 여러 문제를 선택하면 항상 하나의 그룹화된 티켓이 만들어집니다.

+++

+++티켓 한 장의 프로젝트나 발행 종류를 변경할 수 있습니까?

예. **Jira 티켓 만들기** 대화 상자에서 **프로젝트** 또는 **문제 유형**&#x200B;을 변경합니다. 변경사항은 해당 티켓에만 적용됩니다. 모든 새 티켓의 기본값을 변경하려면 **설정**&#x200B;에서 **티켓 만들기 기본값**&#x200B;을 업데이트하십시오.

+++

+++Sites Optimizer에서 Jira 티켓의 상태를 보여 줍니까?

Sites Optimizer은 문제 목록의 **티켓 링크** 열에 Jira 티켓에 대한 링크를 표시합니다. Jira에서 상태, 할당자 및 주석을 포함하여 티켓 자체를 관리합니다.

+++

+++Jira 데이터 센터나 Jira 서버를 사용할 수 있습니까?

아니요. 통합은 Jira Cloud만 지원합니다.

+++

## 추가 리소스 {#also-see}

* [Sites Optimizer 설정](/help/documentation/settings.md)
* [영업 기회 개요](/help/documentation/opportunities/overview.md)
* [코드 패치 준비](/help/documentation/opportunities/preparing-code-patches.md)
