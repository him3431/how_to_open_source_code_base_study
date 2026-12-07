# 이해한 코드를 동료에게 보여주는 법: 아키텍처 문서·분석 보고서 작성 가이드

> 대상: 코드를 분석했지만 그 내용을 Confluence 페이지나 웹 페이지로 **처음 보는 동료가 따라올 수 있게** 표현하기 어려운 사람.
> 예시 주제: Android Binder, 커널 드라이버 등록/해제, virtio-msg.
> 작성일: 2026-12-07 · 짝 문서: [README.md](README.md) (코드 읽기 전략), 웹 페이지 [writing-architecture-docs.html](writing-architecture-docs.html)

---

## 0. 한 줄 결론

좋은 분석 문서는 **내가 이해한 순서**가 아니라 **독자가 질문하는 순서**로 쓴다.
`결론 → 지도 한 장 → 시나리오 경로 → 고정 링크가 달린 근거 코드 → 왜 그렇게 되어 있는가 → 직접 확인하는 방법`.
그림은 "한 그림, 한 질문"으로 줄이고, 코드는 **커밋이 고정된 링크 + 짧은 발췌**로 보여 주며, 확인된 사실과 추정을 구분해 표시한다.

| 흔한 실패 | 연구·현장 근거 | 처방 |
|---|---|---|
| 분석한 순서대로 함수를 나열한다 | 문서는 독자의 관점에서 써야 한다 (Clements et al., *Views and Beyond* 규칙 1) | 독자의 첫 질문 3개를 적고 그 순서로 목차를 짠다 |
| 그림 한 장에 모든 것을 그린다 | 그림은 대부분 설명·이해용 비형식 스케치다 (Baltes & Diehl 2014) | 줌 레벨별로 나눈다 (C4: Context → Container → Component → Code) |
| "왜"가 빠져 있다 | 코드 뒤의 설계 근거(rationale) 이해가 개발자의 최상위 문제 (LaToza et al. 2006) | 결정마다 Context/Decision/Consequences를 남긴다 (Nygard ADR) |
| 코드 링크가 몇 달 뒤 엉뚱한 줄을 가리킨다 | 코드에 가까운 문서일수록 정확해야 쓰인다 (Lethbridge et al. 2003) | 커밋 SHA/태그 고정 permalink + 버전 명시 |
| 화이트보드 그림이 회의 후 사라진다 | 설계 결정이 담긴 그림이 일시적으로 그려졌다가 사라진다 (Cherubini et al. 2007) | diagram-as-code(Mermaid, PlantUML)로 문서 옆에 저장 |

---

## 1. 연구가 말하는 것: 동료는 문서를 어떻게 쓰는가

### 1.1 개발자는 "왜"를 가장 찾기 어려워한다
- **LaToza, Venolia, DeLine (ICSE 2006)**: Microsoft 개발자 설문 2회와 인터뷰 11건. 개발자는 머릿속에만 있는 **암묵지를 코드 읽기와 동료 방해로 복원하느라** 큰 비용을 치렀고, 당시 설계 문서는 그 역할을 하지 못했다. 코드 뒤의 **설계 근거 이해**가 가장 많이 꼽힌 문제 중 하나였다.
- → 분석 보고서의 가장 큰 가치는 "무엇을 하는가"보다 **"왜 이렇게 되어 있는가"**에 있다.

### 1.2 추상적인 문서는 오래가고, 코드에 가까운 문서는 정확해야 쓰인다
- **Lethbridge, Singer, Forward (IEEE Software 2003)**: 추상적인 문서일수록 정확하고 유용하다고 여겨졌다. 반대로 실제 코드에 가까워질수록 문서는 더 정확해야 쓰인다.
- → **개념·구조는 문서에**, **세부는 코드 링크에** 맡긴다. 함수 본문을 문서에 길게 복사하지 않는다.

### 1.3 문서 문제는 "내용"과 "표현"으로 나뉜다
- **Aghajani et al. (ICSE 2019)**: 메일, 포럼, 이슈, PR 등 878개 산출물을 분석해 문서 문제 분류 체계를 만들었고, **(ICSE 2020)**에서 실무자 146명에게 162개 항목을 검증했다. 문제는 크게 *무엇을 담았나*(정확성·완전성·최신성)와 *어떻게 썼나*(가독성·구성·사용성) 그리고 프로세스·도구 문제로 나뉜다.
- → 체크리스트를 두 축으로 나눠 리뷰한다: **내용이 맞는가 / 읽히는가.**

### 1.4 그림은 대화의 도구이고, 쉽게 사라진다
- **Cherubini, Venolia, DeLine, Ko (CHI 2007)**: 개발자의 그림은 대부분 대화 중 즉석에서 그려지는 일시적인 것이었고, 화이트보드 그림을 전자 문서로 옮기는 비용이 커서 **설계 결정이 담긴 그림이 사라지곤** 했다.
- **Baltes & Diehl (FSE 2014)**: 394명 설문. 스케치와 다이어그램은 UML 요소를 일부 포함하더라도 **대부분 비형식적**이었고, 주된 목적은 **설계, 설명, 이해**였다. 중요한 스케치는 사진이나 재작도로 보관했고, 코드와는 주로 **클래스·메서드·패키지 수준**에서 연결했다.
- **Petre (ICSE 2013)**: 산업계 인터뷰에서 UML은 "공용어"라는 기대와 달리 선택적·비형식적으로 쓰였다.
- → 엄격한 UML을 고집할 필요는 없다. 대신 **범례로 표기를 설명**하고, **텍스트 기반 다이어그램으로 보존**한다.

### 1.5 예제는 독자의 과제에 맞아야 도움이 된다
- **Robillard (IEEE Software 2009)**, **Robillard & DeLine (EMSE 2011)**: API 학습 장애의 큰 축이 문서와 **예제 부족**이었고, 예제의 의도가 독자의 과제와 어긋나면 오히려 방해가 됐다.
- → 코드 발췌는 "이 시나리오의 이 단계"를 증명하는 **최소 줄**만 보여 준다.

---

## 2. 검증된 프레임워크 6가지와 커널 분석에의 적용

### 2.1 Diátaxis — 문서의 종류를 섞지 않는다 (Procida)
문서는 네 종류다: **튜토리얼**(배우기), **하우투**(문제 해결), **레퍼런스**(정보), **설명/해설**(이해).
- 분석 보고서·아키텍처 문서는 **설명(Explanation)**이다. "왜, 어떻게 연결되는가"에 집중한다.
- "ftrace로 경로 뽑는 법"은 **하우투**로 분리하고 링크한다.
- "binder 명령 코드 표", "sysfs 노드 목록"은 **레퍼런스**로 분리한다.
- 한 페이지에 네 가지가 섞이면 독자는 무엇을 하라는 문서인지 모른다.

### 2.2 C4 모델 — 줌 레벨을 나눈다 (Simon Brown)
Context → Container → Component → Code의 네 단계, 그리고 보조로 **Dynamic(동적) 다이어그램**. 표기법·도구에 독립적이며, 핵심은 **공통 어휘**다.

| C4 레벨 | Binder 예 | 드라이버 모델 예 |
|---|---|---|
| Context | 앱 ↔ system_server ↔ 커널 | 사용자 공간(udev, sysfs) ↔ 커널 ↔ 하드웨어 |
| Container | 클라이언트 프로세스, binder 드라이버, 서비스 프로세스, servicemanager | 모듈, 드라이버 코어, 버스(platform), 디바이스 트리 |
| Component | `binder_proc`, `binder_thread`, `binder_node`, `binder_ref`, `binder_buffer` | `struct bus_type`, `device_driver`, `device`, `devres` |
| Code | `binder_transaction()` 내부 | `really_probe()` 내부 |
| Dynamic | 트랜잭션·응답 시퀀스 | 등록·probe·해제 시퀀스 |

**규칙:** 한 그림에 한 레벨만. 박스는 5~9개. 모든 그림에 범례와 제목(결론 문장)을 단다.

### 2.3 Views and Beyond의 7가지 문서 규칙 (Clements et al., SEI)
1. 독자의 관점에서 쓴다.
2. 불필요한 반복을 피한다.
3. 모호함을 피하고, **표기법을 항상 설명한다.**
4. 표준 구조(템플릿)를 쓴다.
5. **설계 근거(rationale)를 기록한다.**
6. 최신으로 유지하되, 지나치게 자주 바꾸지 않는다.
7. 목적에 맞는지 **리뷰한다.**

### 2.4 ARCHITECTURE.md — 짧고 안 바뀌는 것만 (matklad, 2021)
rust-analyzer 개발자 Aleksey Kladov가 제안한 형식.
- **조감도 → 코드맵**: "X를 하는 곳은 어디인가?"에 답하는 모듈 지도.
- **불변식**: 특히 "A는 B에 의존하지 않는다"처럼 **무언가의 부재**로 표현되는 불변식은 코드만 봐서는 알기 어려우니 반드시 적는다.
- **경계(boundary)**: 계층·시스템 경계를 명시한다.
- **자주 바뀌지 않는 것만** 적고, 1년에 몇 번 갱신한다. 파일은 이름으로 언급하고 심볼 검색을 권한다(링크는 낡는다).

> **장기 문서와 분석 보고서의 차이:** ARCHITECTURE.md 같은 장기 문서는 이름으로 언급해 낡지 않게 하고, 특정 시점의 분석 보고서는 **커밋 고정 permalink**로 근거를 못 박는다. 두 원칙은 충돌하지 않는다.

### 2.5 ADR — 결정과 근거를 한 장에 (Michael Nygard, 2011)
`Title / Status / Context / Decision / Consequences`.
- 남의 코드를 분석할 때는 **"역(逆) ADR"**로 쓴다: 코드에서 읽어 낸 결정을 기록하되, 근거 출처를 **커밋 메시지·메일링 리스트(확인됨)** 또는 **추론(추정)**으로 구분한다.
- 커널에서는 `git log -S`, `git blame` → 커밋 메시지, lore.kernel.org의 패치 토론이 Context의 1차 자료다.

### 2.6 Google 디자인 문서 (Malte Ubl, *Design Docs at Google*)
Context & Scope, Goals / Non-goals, 설계, **검토한 대안**, 교차 관심사(보안·성능 등). 비형식 문서이며 큰 프로젝트도 10~20쪽 정도가 적당하다고 본다.
- 분석 보고서에 적용: **범위와 비범위**를 첫머리에 적는다. "이 문서는 Binder의 one-way 트랜잭션과 freeze는 다루지 않는다."

---

## 3. 분석 보고서 표준 템플릿 (Confluence·웹 공통)

```markdown
# <주제> 분석: <결론을 담은 한 문장>
대상 버전: Linux v6.12 (commit abcd123) · 작성: 이름 · 상태: 초안/리뷰됨 · 최종 확인일: YYYY-MM-DD

## 1. 요약 (3줄)
- 무엇을: …
- 핵심 경로: A → B → C
- 주의할 점(함정): …

## 2. 독자와 범위
- 이 문서를 읽으면 답할 수 있는 질문 3개
- 다루지 않는 것 (Non-goals)

## 3. 지도 (C4 Context 또는 Container 1장 + 범례)

## 4. 핵심 시나리오 (Dynamic 다이어그램, 시나리오당 1장)
### 4.1 등록 경로  ### 4.2 해제 경로  ### 4.3 오류/지연 경로

## 5. 단계별 근거
| # | 단계 | 함수 | 근거 링크(커밋 고정) | 근거 강도 |
|---|---|---|---|---|
| 1 | 버스에 드라이버 추가 | bus_add_driver() | elixir …/bus.c#L… | 코드 확인 |
(핵심 단계만 5~15줄 발췌, 생략은 `...`로 표시)

## 6. 핵심 자료구조와 불변식
- 수명(refcount), 락 순서, 컨텍스트(프로세스/IRQ/softirq)
- "~하지 않는다" 형태의 불변식

## 7. 왜 이렇게 되어 있나 (역 ADR)
- 결정 / 맥락 / 결과 / 출처(커밋·메일) / 확인됨 or 추정

## 8. 직접 확인하는 방법
- 재현 명령 (ftrace, Perfetto) + 출력 발췌

## 9. 미해결 질문 · 용어집 · 참고 링크
```

---

## 4. 그림 그리기 원칙

1. **한 그림, 한 질문.** 그림 제목은 명사가 아니라 결론 문장: "드라이버 등록과 디바이스 추가는 `really_probe()`에서 합류한다."
2. **줌 레벨을 섞지 않는다.** 프로세스 박스와 함수 이름을 한 그림에 두지 않는다.
3. **레인 = 실행 주체.** 시퀀스 다이어그램의 세로 레인은 프로세스, 커널 서브시스템, IRQ 컨텍스트처럼 "누가 실행하는가"로 나눈다.
4. **화살표 의미를 하나로.** 실선 = 직접 호출, 점선 = 비동기(깨우기, 큐잉, 콜백), 굵은 선 = 데이터 복사. 범례에 적는다.
5. **코드에 있는 이름을 그대로.** 박스 이름을 검색하면 코드가 나와야 한다.
6. **박스 5~9개.** 넘으면 그림을 나눈다.
7. **텍스트로 저장한다.** Mermaid·PlantUML 원본을 문서와 함께 보관해 diff와 리뷰가 가능하게 한다. draw.io를 쓴다면 편집 가능한 원본(.drawio)을 첨부한다.
8. **강조는 한 곳만.** 이 그림이 말하려는 경로 하나만 색을 쓴다.

### Mermaid 예시: 드라이버 등록 시퀀스
```mermaid
sequenceDiagram
    autonumber
    participant M as 내 모듈
    participant C as 드라이버 코어
    participant P as platform 버스
    participant D as foo 드라이버
    M->>P: platform_driver_register()
    P->>C: driver_register()
    C->>C: bus_add_driver() → driver_attach()
    loop 버스의 각 디바이스
        C->>P: platform_match()
        P-->>C: 일치
        C->>C: really_probe()
        C->>P: platform_probe()
        P->>D: foo_probe()
    end
    Note over C: 디바이스가 나중에 추가되면<br/>device_add() 경로로 really_probe()에서 합류
```

---

## 5. 근거 코드를 보여 주는 법

| 원칙 | 방법 |
|---|---|
| **링크는 버전을 고정** | GitHub: 파일 화면에서 `y` 키로 커밋 SHA permalink로 바꾸고, 줄 번호 클릭(Shift+클릭으로 범위). Bootlin Elixir: `https://elixir.bootlin.com/linux/v6.12/source/drivers/base/dd.c#L<줄>`처럼 태그가 URL에 들어간다. AOSP: cs.android.com에서 특정 브랜치/커밋 링크 |
| **버전 명시** | 문서 머리에 커널 태그·커밋, AOSP 브랜치를 적는다 |
| **발췌는 짧게** | 5~15줄. 생략은 `...`로, 원본 줄 번호를 남긴다 |
| **핵심 줄에 주석** | `// ← 여기서 대상 스레드 todo에 enqueue` 같은 한 줄 주석만 덧붙이고, 원본과 다르다는 표시를 한다 |
| **근거 강도 표시** | `코드 확인` / `trace 확인` / `커밋 메시지 확인` / `추정` |
| **재현 가능하게** | 근거 옆에 그 경로를 다시 뽑는 명령(ftrace, Perfetto)을 둔다 |

**발췌 예시**
```c
/* drivers/base/dd.c — 발췌 형태 예시, 일부 생략. 실제 시그니처·줄 번호는 대상 버전에서 확인 */
static int really_probe(struct device *dev, ... *drv)
{
	...
	ret = call_driver_probe(dev, drv);   // ← bus->probe 또는 drv->probe 호출
	if (ret) {
		...                               // ← 실패 시 devres 정리 후 되돌림
	}
	...
}
```

---

## 6. Confluence에서 구현하기

- **페이지 트리:** `개요(아키텍처)` → `시나리오별 분석` → `레퍼런스(표·명령)` → `ADR`. Diátaxis 종류별로 페이지를 나눈다.
- **Table of Contents 매크로**를 맨 위에, **Page Properties**로 대상 버전·상태·최종 확인일을 메타데이터화한다.
- **Code Block 매크로**: 언어 지정, 줄 번호, 제목(파일 경로·버전), 긴 코드는 **접기(collapse)**.
- **Expand 매크로**로 긴 trace 출력과 전체 코드를 숨기고, 본문에는 결론과 발췌만.
- **Info / Note / Warning 패널**로 "추정", "버전 주의", "함정"을 구분한다. **Status 매크로**로 `확인됨`/`추정` 라벨을 붙인다.
- **다이어그램:** draw.io(diagrams.net) 앱으로 편집 가능한 원본을 페이지에 둔다. Mermaid는 Confluence에서 기본으로 렌더링되지 않으므로 Marketplace 앱(Atlassian Labs의 Mermaid Diagrams Viewer 등)을 쓰거나, 렌더링한 이미지와 Mermaid 원본을 함께 첨부한다.
- **Excerpt / Excerpt Include**로 공통 용어집·버전 표기를 여러 페이지에서 재사용한다(반복 피하기 규칙).

## 7. 웹 페이지(또는 docs-as-code)로 구현하기

- 문서를 **코드와 같은 저장소**에 두고 PR로 리뷰한다(docs-as-code). 커널 자체도 `Documentation/`을 Sphinx와 kernel-doc 주석으로 관리한다.
- MkDocs, Sphinx, Docusaurus 등 정적 사이트 도구는 Mermaid를 플러그인으로 렌더링할 수 있다.
- 한 장짜리 HTML이라면: **시퀀스 다이어그램의 단계를 클릭하면 옆 패널에 해당 근거 코드와 링크가 뜨는** 구조가 독자의 줌 이동(그림 ↔ 코드)을 가장 잘 돕는다. 함께 만든 웹 페이지가 그 예시다.
- VS Code **CodeTour** 같은 도구로 "코드 위 투어"를 만들어 문서와 연결하는 방법도 있다.

## 8. 공개 전 리뷰 체크리스트

**내용 (무엇을)**
- [ ] 대상 버전·커밋이 명시돼 있다
- [ ] 모든 단계에 근거 링크와 근거 강도가 있다
- [ ] 추정과 확인된 사실이 구분돼 있다
- [ ] "왜"(설계 근거)가 최소 하나 이상 있다
- [ ] 범위와 비범위가 있다

**표현 (어떻게)**
- [ ] 첫 화면에 결론 3줄과 지도 그림이 있다
- [ ] 그림마다 결론 문장 제목과 범례가 있다
- [ ] 한 그림에 한 줌 레벨만 있다
- [ ] 코드 발췌가 15줄을 넘지 않는다
- [ ] 다이어그램 원본(텍스트/편집 가능 파일)이 함께 있다

**목적 적합성 (Views and Beyond 규칙 7)**
- [ ] 처음 보는 동료 한 명에게 문서만 주고, "2. 독자와 범위"의 질문 3개에 답하게 해 봤다

---

## 9. 참고문헌

### 논문
1. LaToza, T. D., Venolia, G., DeLine, R. (2006). *Maintaining Mental Models: A Study of Developer Work Habits.* ICSE 2006, pp. 492–501. — https://www.st.cs.uni-saarland.de/edu/empirical-se/2006/PDFs/latoza06.pdf
2. Lethbridge, T. C., Singer, J., Forward, A. (2003). *How Software Engineers Use Documentation: The State of the Practice.* IEEE Software 20(6), pp. 35–39. — https://courses.cs.duke.edu//cps196.1/fall11/classwork/Lethbridge-Singer-Forward-2003.pdf
3. Aghajani, E. et al. (2019). *Software Documentation Issues Unveiled.* ICSE 2019, pp. 1199–1210. — https://emadpres.github.io/pdfs/icse2019.pdf
4. Aghajani, E. et al. (2020). *Software Documentation: The Practitioners' Perspective.* ICSE 2020, pp. 590–601. — https://www.inf.usi.ch/faculty/lanza/PUBS/P/Agha2020a.pdf
5. Cherubini, M., Venolia, G., DeLine, R., Ko, A. J. (2007). *Let's Go to the Whiteboard: How and Why Software Developers Use Drawings.* CHI 2007, pp. 557–566. — https://faculty.washington.edu/ajko/papers/Cherubini2007DevelopersDrawCode.pdf
6. Baltes, S., Diehl, S. (2014). *Sketches and Diagrams in Practice.* FSE 2014. — https://arxiv.org/abs/1706.09172
7. Petre, M. (2013). *UML in Practice.* ICSE 2013, pp. 722–731. — https://www.ics.uci.edu/~andre/informatics223s2017/petre.pdf
8. Robillard, M. P. (2009). *What Makes APIs Hard to Learn? Answers from Developers.* IEEE Software 26(6), pp. 27–34. — https://escholarship.mcgill.ca/downloads/h989r7241
9. Robillard, M. P., DeLine, R. (2011). *A Field Study of API Learning Obstacles.* Empirical Software Engineering 16, pp. 703–732. — https://www.cs.mcgill.ca/~martin/papers/ese2011.pdf

### 책·칼럼·프레임워크
10. Clements, P. et al. (2010). *Documenting Software Architectures: Views and Beyond*, 2nd ed. Addison-Wesley. — 7가지 규칙: https://www.informit.com/articles/article.aspx?p=1641654&seqNum=5
11. Brown, S. *The C4 model for visualising software architecture.* — https://c4model.com/
12. Procida, D. *Diátaxis.* — https://diataxis.fr/
13. Kladov, A. (matklad) (2021). *ARCHITECTURE.md.* — https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html
14. Nygard, M. (2011). *Documenting Architecture Decisions.* — https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions · Fowler 해설: https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html
15. Ubl, M. *Design Docs at Google.* — https://www.industrialempathy.com/posts/design-docs-at-google/
16. Never Work in Theory, *Let's Go to the Whiteboard* 해설 — https://neverworkintheory.org/2011/06/30/lets-go-to-the-whiteboard.html

### 도구 문서
17. GitHub, *Getting permanent links to files* — https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files
18. GitHub, *Creating a permanent link to a code snippet* — https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-a-permanent-link-to-a-code-snippet
19. Bootlin Elixir Cross Referencer — https://elixir.bootlin.com/
20. Atlassian Labs, Mermaid Diagrams Viewer (Confluence) — https://github.com/atlassian-labs/mermaid-diagrams-viewer
21. draw.io, C4 modelling — https://www.drawio.com/blog/c4-modelling.html
22. Linux kernel documentation guide (Sphinx, kernel-doc) — https://docs.kernel.org/doc-guide/
