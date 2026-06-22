<p align="center">
  <a href="https://grok-automation.com?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=grok-automation-extension&amp;utm_content=ko">
    <img src="../assets/grok-automation-banner.webp" alt="Grok Automation Chrome extension — batch-generate AI images and videos on grok.com and auto-download results" width="100%">
  </a>
</p>

[![Chrome Web Store에서 설치하기](https://img.shields.io/badge/⬇_Install-Chrome_Web_Store-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ko)
[![웹사이트](https://img.shields.io/badge/🌐_Website-grok--automation.com-blue?style=for-the-badge)](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ko)

# 🚀 Grok 자동화 — 일괄 프롬프트 & 자동 다운로드

> **수백 개의 Grok 프롬프트를 자동으로 실행하세요.** grok.com에서 AI 이미지와 비디오를 일괄 생성하고, 모든 결과물을 손대지 않고 자동으로 다운로드합니다.

**언어:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · **한국어** · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

---

**Grok Automation**은 **grok.com**을 손대지 않고 쓰는 **일괄 이미지·비디오 생성기**로 바꿔 주는 Chrome 확장 프로그램입니다. 프롬프트를 하나씩 입력하는 대신 전체 목록을 붙여넣고 **Run**을 누르기만 하면, 확장 프로그램이 각 프롬프트를 자동으로 제출하고 Grok이 완료될 때까지 기다린 뒤, 자동으로 업스케일하고 모든 파일을 체계적으로 정리된 프로젝트 폴더에 저장합니다.

썸네일, 숏폼 비디오, 게임 에셋, 광고 크리에이티브 등 AI 콘텐츠를 대량으로 제작한다면, **Grok Automation**이 반복적인 클릭을 없애 줍니다. 전체 배치를 큐에 넣고 자리를 떠나도 됩니다.

- 🌐 **웹사이트:** [grok-automation.com](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ko)
- 🧩 **설치:** [Chrome Web Store의 Grok Automation](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ko)

---

## ✨ 핵심 기능

* **🚀 일괄 프롬프트 자동화:** 한 번에 100개 이상의 프롬프트를 큐에 넣으세요. 확장 프로그램이 각 프롬프트를 Grok에 자동으로 제출하고 생성 과정을 처음부터 끝까지 처리합니다.
* **🎬 텍스트→비디오 자동화:** 텍스트 설명을 대량으로 비디오로 변환하며, **Concat 모드**로 여러 장면을 하나의 연속된 클립으로 이어 붙일 수 있습니다.
* **🖼️ 프레임→비디오:** 정지 이미지에서 시작해 Grok이 움직임을 더해 역동적인 비디오를 만들어 냅니다.
* **🧩 재료(Ingredients)→비디오:** 여러 구성 요소나 캐릭터 이미지를 하나의 애니메이션 비디오로 결합합니다.
* **🖼️ 텍스트→이미지 일괄 생성:** **5가지 종횡비**(16:9, 9:16, 1:1, 2:3, 3:2)로 한 번에 여러 이미지를 생성합니다.
* **🔄 이미지→이미지 변환:** 텍스트 프롬프트로 기존 이미지의 스타일을 바꾸고 향상시킵니다.
* **⚡ 동시 1~6개 프롬프트:** 여러 프롬프트를 병렬로 실행해 대규모 배치를 더 빠르게 끝냅니다.
* **⏱️ 긴 큐를 위한 스마트 지연:** 대규모 작업에서 Grok 속도 제한을 넘지 않도록 프롬프트 사이 간격을 적응적으로 조절합니다.
* **⬆️ 자동 업스케일 & 자동 다운로드:** 결과물을 자동으로 업스케일하고 컴퓨터에 저장합니다. 클릭이 필요 없습니다.
* **📂 프로젝트 폴더 + 캐릭터 자동 매칭:** 다운로드를 프로젝트별 하위 폴더로 분류하고, 프롬프트의 파일명과 일치하는 캐릭터 이미지를 자동으로 첨부합니다.
* **📊 실시간 큐 모니터:** Chrome **Side Panel**(사이드 패널)에서 시각적 상태 표시줄과 진행 중인 프롬프트 목록으로 진행 상황을 실시간으로 확인합니다.
* **🌐 다국어 UI:** 원하는 언어로 확장 프로그램을 사용하세요.

---

## 🎯 누구에게 적합한가요?

| 크리에이터 | Grok Automation이 돕는 방법 |
| :--- | :--- |
| **🎥 YouTube 크리에이터** | 썸네일과 B롤 클립을 한 번에 일괄 생성합니다. |
| **📱 숏폼 비디오 제작자** | 텍스트→비디오로 TikTok / Reels / Shorts 장면을 대량으로 만듭니다. |
| **🎮 인디 게임·앱 개발자** | 이미지와 애니메이션으로 대규모 에셋 라이브러리를 빠르게 구축합니다. |
| **📈 마케팅·광고 크리에이티브 팀** | 캠페인용 A/B 크리에이티브 변형을 대량으로 제작합니다. |

---

## 🎬 생성 모드

Grok Automation은 **Grok의 5가지 생성 모드**를 모두 지원합니다:

1. **텍스트→이미지** — 텍스트 프롬프트로 이미지를 생성합니다.
2. **텍스트→비디오** — 텍스트 프롬프트로 비디오를 생성합니다(Concat 모드 포함).
3. **프레임→비디오** — 정지된 시작 이미지에 움직임을 더합니다.
4. **재료(Ingredients)→비디오** — 여러 구성 요소·캐릭터 이미지를 함께 애니메이션화합니다.
5. **이미지→이미지** — 프롬프트로 기존 이미지를 변환합니다.

---

## 📥 설치

### Chrome Web Store (권장)

1. Chrome Web Store에서 [Grok Automation 페이지](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ko)를 엽니다.
2. **Chrome에 추가**를 클릭합니다.
3. 빠른 접근을 위해 확장 프로그램 아이콘을 도구 모음에 고정합니다.

Chrome 및 Chromium 기반 브라우저(Edge, Brave 등)에서 작동합니다.

---

## 📖 사용 가이드

### 시작하기

1. **Grok으로 이동.** [grok.com/imagine](https://grok.com/imagine)를 열고 Grok 계정에 로그인되어 있는지 확인합니다.
2. **확장 프로그램 열기.** Chrome 도구 모음에서 Grok Automation 아이콘을 클릭합니다(쉽게 접근하려면 고정해 두세요).
3. **배치 설정.** **Control** 탭에서 다음을 설정합니다:
   - **Concurrent Prompts** — 동시에 실행할 프롬프트 수(1~6).
   - **Prompt Delay** — 속도 제한 관리를 위한 제출 간 대기 시간.
   - **Save to Folder** — 이 프로젝트의 다운로드를 저장할 하위 폴더 이름.
   - **Auto-download / Auto-upscale** — 손대지 않는 저장 기능을 켜고 끕니다.
4. **모드 선택** — 텍스트→이미지, 텍스트→비디오, 프레임→비디오, 재료→비디오, 또는 이미지→이미지.
5. **프롬프트를 붙여넣고 Run을 클릭합니다.**

### 1. 텍스트→비디오 모드

1. **Text to Video**를 선택합니다.
2. 입력란에 프롬프트를 입력합니다(각 프롬프트는 **빈 줄**로 구분).
3. 또는 **Upload**를 클릭해 `.txt` 파일에서 프롬프트 목록을 가져옵니다.
4. **Run**을 클릭해 배치를 시작합니다.

**예시 프롬프트:**
```
빗속에 네온 불빛이 반사되는 미래적인 사이버펑크 도시.
카메라가 좁은 골목 사이를 미끄러지듯 지나간다.

연못 위로 벚꽃이 떨어지는 고요한 일본식 정원.
물 아래에서 헤엄치는 비단잉어를 향해 천천히 줌인한다.
```

### 2. 프레임→비디오 모드

1. **Frame to Video**를 선택합니다.
2. 원본 이미지를 업로드하거나 끌어다 놓습니다.
3. 프롬프트를 입력합니다(빈 줄로 구분된 블록당 하나).
4. **Run**을 클릭해 각 프레임을 애니메이션화합니다.

### 3. 재료(Ingredients)→비디오 모드

1. **Ingredients to Video**를 선택합니다.
2. 애니메이션화할 구성 요소나 캐릭터 이미지를 업로드합니다.
3. 프롬프트를 입력합니다(빈 줄로 구분).
4. 선택적으로 **Auto-add character images**를 활성화하면, 파일명이 프롬프트의 캐릭터 이름과 일치하는 이미지를 자동으로 첨부합니다.
5. **Run**을 클릭합니다.

### 4. 텍스트→이미지 모드

1. **Text to Image**를 선택합니다.
2. 상세한 이미지 설명을 입력합니다.
3. **종횡비**(16:9, 9:16, 1:1, 2:3, 3:2)를 선택합니다.
4. **Run**을 클릭해 일괄 생성합니다.

### 5. 이미지→이미지 모드

1. **Image to Image**를 선택합니다.
2. 변환할 원본 이미지를 업로드합니다.
3. 프롬프트를 입력합니다(빈 줄로 구분).
4. 선택적으로 **Auto-add character images**를 활성화해 파일명 매칭을 사용합니다.
5. **Run**을 클릭합니다.

---

## ⚙️ 설정

워크플로를 맞춤 설정하려면 **Settings** 탭을 엽니다:

| 설정 | 설명 |
| :--- | :--- |
| **Default Mode** | 기본으로 열리는 생성 모드. |
| **Default Aspect Ratio** | 16:9, 9:16, 1:1, 2:3, 또는 3:2. |
| **Concurrent Prompts** | 동시에 실행할 프롬프트 수(1~6). |
| **Smart / Random Delay** | 속도 제한을 피하기 위한 프롬프트 간 대기 시간. |
| **Auto-Upscale** | 저장하기 전에 결과물을 자동으로 업스케일합니다. |
| **Auto-Download** | 완료된 이미지/비디오를 컴퓨터에 자동으로 저장합니다. |
| **Save to Folder** | 프로젝트별 맞춤 하위 폴더 이름. |
| **Auto Change File Name** | 정리를 위해 다운로드 파일명을 자동으로 바꿉니다. |
| **Auto-add Character Images** | 재료→비디오 / 이미지→이미지에서 파일명으로 이미지를 프롬프트에 매칭합니다. |
| **Max Retries on Failure** | 실패한 생성을 재시도할 횟수. |
| **Language** | 확장 프로그램 UI 언어를 전환합니다. |

---

## 💡 팁 & 모범 사례

1. **동시 실행은 작게 시작하세요.** 동시 프롬프트 1개로 시작한 뒤 천천히 늘려, 계정이 감당할 수 있는 수준을 찾으세요.
2. **속도 제한에 걸리나요?** Settings에서 **Smart / Random Delay**를 늘리세요.
3. **구체적인 프롬프트를 작성하세요.** 상세한 설명일수록 더 나은 결과가 나옵니다. 프롬프트는 항상 명확한 빈 줄로 구분하세요.
4. **폴더로 정리하세요.** **Save to Folder**를 사용해 각 프로젝트의 다운로드를 한곳에 모으세요.
5. **파일명을 캐릭터 이름으로 지으세요.** `hero.png` / `villain.jpg` 같은 파일명을 사용하고 **Auto-add character images**를 활성화하면 자동으로 매칭됩니다.
6. **Concat으로 장면을 이으세요.** 텍스트→비디오 **Concat 모드**를 사용해 여러 프롬프트를 하나의 연속된 비디오로 이어 붙이세요.
7. **자리를 떠나세요.** 자동 다운로드를 켠 채 큐를 실행하면, 전체 배치가 손대지 않고 완료됩니다.

---

## ❓ 자주 묻는 질문(FAQ)

**Grok Automation이 무엇인가요?**
Grok(grok.com)을 자동화하는 Chrome 확장 프로그램으로, 프롬프트를 하나씩 제출하는 대신 AI 이미지와 비디오를 일괄 생성하고 자동으로 다운로드할 수 있습니다.

**Grok Imagine과 함께 작동하나요?**
네. [grok.com/imagine](https://grok.com/imagine)에서 Grok의 이미지·비디오 생성을 위해 설계되었습니다.

**Grok에서 이미지를 일괄 생성할 수 있나요?**
네 — 프롬프트 목록을 붙여넣으면 확장 프로그램이 순차적으로(또는 병렬로) 제출하고 모든 결과물을 저장합니다.

**프롬프트를 몇 개까지 큐에 넣을 수 있나요?**
한 번의 실행에 100개 이상의 프롬프트를 큐에 넣을 수 있으며, 긴 배치에서는 스마트 지연으로 속도 제한을 관리합니다.

**제 데이터는 안전한가요?**
네. 자동화는 브라우저 안에서 로컬로 실행됩니다. 프롬프트, 이미지, 계정 데이터는 업로드되거나 수집되지 않습니다. [개인정보 및 데이터](#-개인정보-및-데이터)를 참고하세요.

**Grok Automation은 xAI와 제휴 관계인가요?**
아니요. Grok Automation은 독립적인 제3자 도구이며, xAI Corp.과 제휴하거나 후원·보증받는 관계가 아닙니다. "Grok"은 xAI의 상표입니다.

**비용은 얼마인가요?**
Grok Automation은 얼리 액세스 단계입니다. 현재 플랜과 가격은 [grok-automation.com](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ko)에서 확인하세요.

---

## 🔧 문제 해결

| 문제 | 해결 방법 |
| :--- | :--- |
| **확장 프로그램이 작동하지 않음** | [grok.com/imagine](https://grok.com/imagine)에 있는지 확인하고 페이지를 새로고침하세요. |
| **생성 오류** | Grok이 바쁠 수 있습니다. **Max Retries** 설정에 따라 확장 프로그램이 자동으로 재시도합니다. |
| **다운로드가 작동하지 않음** | Chrome 설정에서 "다운로드 전에 각 파일의 저장 위치 확인"을 **끄세요**. |
| **로그인 필요** | Grok 계정에 로그인되어 있는지 확인하세요. |
| **이미지가 충분하지 않음** | 프레임→비디오에서는 프롬프트 수에 맞게 충분한 이미지를 업로드하세요. |

---

## 🔒 개인정보 및 데이터

* **로컬 처리:** 모든 자동화 로직은 브라우저 안에서 로컬로 실행됩니다.
* **데이터 미수집:** 프롬프트, 이미지, 계정 데이터는 당사 서버에 업로드되거나 저장되지 않습니다.
* **안전한 저장:** 설정은 브라우저의 로컬 저장소에만 저장됩니다.

---

## 📞 지원

- 🌐 **웹사이트 & 문서:** [grok-automation.com](https://grok-automation.com?utm_source=github&utm_medium=readme&utm_campaign=grok-automation-extension&utm_content=ko)
- 🧩 **Chrome Web Store:** [Grok Automation 페이지](https://chromewebstore.google.com/detail/grok-automation-%E2%80%94-batch-p/cgnllmfkfodlkpppgdofknpkephlmgoj?hl=ko)

---

## ⚖️ 면책 조항

Grok Automation은 독립적인 브라우저 확장 프로그램이며, **xAI Corp.과 제휴하거나 후원·보증받는 관계가 아닙니다.** "Grok" 및 관련 상표는 각 소유자의 상표입니다. grok.com의 서비스 약관에 따라 확장 프로그램을 사용하세요.

---

<p align="center">
  <a href="https://grok-automation.com?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=grok-automation-extension&amp;utm_content=ko"><b>🚀 grok-automation.com에서 시작하기</b></a>
</p>
