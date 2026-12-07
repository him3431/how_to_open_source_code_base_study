# 큰 코드베이스, 흐름이 안 보일 때: 연구와 현장 자료로 본 코드 읽기 전략

> 대상: Android Binder, Linux 커널 디바이스 드라이버 등록/해제, virtio-msg처럼 **계층이 많고 호출이 간접적인** 코드를 분석하는 사람.
> 작성일: 2026-12-07 · 출처는 문서 맨 아래 참고문헌에 모두 링크로 정리했다.

---

## 0. 한 줄 결론

연구 결과를 모으면 하나로 수렴한다. **코드를 처음부터 끝까지 읽는 방식으로는 큰 흐름이 잡히지 않는다.** 숙련자는 읽기 전에 **질문을 정하고**, **실행해서 실제 경로를 먼저 보고**, 머릿속에 다 담지 않고 **종이나 노트에 꺼내 둔다**. 읽기 속도의 문제가 아니라 *읽는 순서와 작업기억 관리*의 문제다.

| 막히는 증상 | 연구가 말하는 원인 | 처방 |
|---|---|---|
| 파일을 열 때마다 길을 잃는다 | 질문 없이 읽어 정보 냄새(scent)를 따라갈 수 없음 (Lawrance et al. 2013) | 질문 하나를 먼저 적고 그 질문의 답만 찾는다 |
| 함수 포인터·콜백에서 흐름이 끊긴다 | "이 지점에 어떻게 도달하나?" 같은 **도달성 질문**은 정적 읽기로 답하기 가장 어렵다 (LaToza & Myers 2010) | ftrace / Perfetto로 실제 호출 경로를 먼저 뽑는다 |
| 세부를 읽다 보면 앞 내용을 잊는다 | 작업기억 용량 한계, 청킹 불가 (Hermans 2021) | 호출 경로를 스케치로 외부화하고, 익숙한 패턴은 "덩어리"로 이름 붙인다 |
| 전체 그림이 없다 | 하향식 가설(Brooks) 없이 상향식으로만 읽음 | 계층(lane)을 먼저 그리고 함수를 그 위에 배치한다 |

---

## 1. 이 고민은 흔하다: 숫자로 본 현실

- **개발자는 근무 시간의 약 58%를 코드 이해에 쓴다.** 78명의 전문 개발자, 3,148 작업 시간을 측정한 현장 연구. 시니어일수록 이 비율이 낮다. (Xia et al., IEEE TSE 2018)
- **개발자의 질문은 44가지 유형으로 정리된다.** 그리고 질문은 단계적으로 진화한다: ① 출발점 찾기 → ② 그 주변 확장 → ③ 여러 지점 사이의 관계 이해 → ④ 여러 관계를 묶은 전체 그림. (Sillito, Murphy, De Volder, FSE 2006 / TSE 2008)
- **도달성 질문(reachability question)** — "이 함수는 어떤 경로로 호출되나?", "이 값은 어디서 바뀌나?" — 은 하루 9회 이상 발생하며, 460명 중 82%가 어렵다고 답했다. 현장 관찰에서 **가장 오래 걸린 활동 10개 중 9개**가 이 질문과 관련됐다. (LaToza & Myers, ICSE 2010)
- 전문 개발자 28명을 관찰한 연구에서는 개발자가 **문서보다 사람과 실행 결과에 의존**하며, 이해를 "필요한 만큼만" 하고 멈추는 전략(as-needed)을 쓴다는 것이 관찰됐다. (Roehm et al., ICSE 2012)

즉, 큰 코드베이스에서 흐름이 안 보이는 것은 개인의 능력 문제가 아니라 **대부분의 개발자가 시간을 가장 많이 쓰는 지점**이다.

---

## 2. 왜 어려운가: 인지 모델 네 가지

### 2.1 하향식 이해 (Brooks, 1983)
이해란 "도메인 지식 → 코드"로 가는 가설 검증 과정이다. 먼저 "이 시스템은 대략 이렇게 동작할 것이다"라는 가설을 세우고, 코드에서 **비콘(beacon)** — 가설을 확인해 주는 특징적 이름이나 패턴 — 을 찾아 확인하거나 버린다.
- 커널 예: `probe`, `remove`, `_register`, `_unregister`, `kref_put`, `list_add_tail(&...->entry, &...->todo)` 같은 이름은 강력한 비콘이다.

### 2.2 상향식 이해 (Pennington, 1987)
익숙하지 않은 도메인에서는 문장 단위로 읽고 **덩어리(chunk)**로 묶어 올라간다. 제어 흐름을 먼저 파악하고, 그다음에 데이터 흐름과 목적을 이해한다.

### 2.3 통합 메타모델 (von Mayrhauser & Vans, 1995)
실제 개발자는 **하향식(도메인 모델) · 상향식(프로그램 모델) · 상황 모델(situation model)** 사이를 수시로 오간다. 숙련자는 전환이 빠르고, 초심자는 한 모드에 갇힌다.

### 2.4 작업기억과 청킹 (Hermans, *The Programmer's Brain*, 2021)
혼란은 세 종류다.
1. **지식 부족** (LTM에 없음) — 예: `container_of`, RCU, `wait_event_interruptible` 의미를 모름 → 플래시카드로 해결
2. **정보 부족** (STM에 없음) — 예: 함수 포인터 `drv->probe`가 실제로 무엇인지 모름 → 탐색/실행으로 해결
3. **처리 능력 부족** (작업기억 과부하) — 예: 6단계 호출 체인을 머리로 추적 → **외부화(그림, 표, 노트)**로 해결

> 핵심 통찰: 커널 코드가 어려운 이유의 대부분은 2번과 3번이다. 함수 포인터 테이블(`file_operations`, `bus_type`, `virtio_config_ops`)이 **정적 읽기로는 정보를 감추고**, 깊은 호출 체인이 **작업기억을 넘친다.**

### 2.5 정보 수렵 이론 (Information Foraging, Lawrance et al., 2013)
디버깅 중인 개발자의 탐색은 "가설"보다 **"냄새(scent)를 따라가기"**로 더 잘 설명·예측된다. 냄새란 질문 속 단어와 코드 속 식별자 사이의 유사성이다. → **질문을 구체적인 단어로 적어 두면 냄새가 강해진다.** "Binder가 어떻게 동작하나?"보다 "BC_TRANSACTION은 어디서 상대 스레드의 todo 리스트에 들어가나?"가 냄새가 훨씬 강하다.

---

## 3. 연구와 현장에서 검증된 7가지 전략

### 전략 1. 질문을 먼저 적는다 (Question-driven reading)
Sillito의 4단계 질문 진화를 그대로 템플릿으로 쓴다.

| 단계 | 질문 예 (드라이버 등록) |
|---|---|
| ① 출발점 | `platform_driver_register()`는 어디에 정의돼 있나? |
| ② 주변 확장 | 이 함수가 부르는 함수는? `bus_add_driver()`는 무엇을 하나? |
| ③ 관계 | `driver_register()`와 `device_add()`는 어디서 만나 `probe`를 부르나? |
| ④ 전체 그림 | 드라이버가 먼저 로드될 때와 디바이스가 먼저 생길 때 경로는 어떻게 다른가? |

**규칙:** 질문 하나당 노트 한 칸. 답을 찾으면 근거(파일:라인 또는 trace 출력)를 함께 적는다. 답과 무관한 코드는 읽지 않는다.

### 전략 2. 정적 분석 전에 동적 분석부터 (Dynamic analysis first)
Cornelissen et al.(2009)은 176편의 연구를 체계적으로 조사해, **실행 추적(trace)이 프로그램 이해에 폭넓게 쓰이고 특히 기능 위치 찾기와 상호작용 이해에 효과적**임을 정리했다. 함수 포인터와 콜백이 많은 커널에서는 더 결정적이다.
- 커널: `ftrace function_graph` + `set_graph_function`, `trace-cmd`, `dump_stack()`, tracepoint, `bpftrace`
- Android: Perfetto (`binder_driver` 카테고리, `binder_transaction` 테이블)
- 출력된 **실제 호출 트리**가 곧 지도다. 그다음 그 트리의 노드만 골라 소스를 읽는다.

### 전략 3. 레인(lane)부터 그리고 함수를 배치한다 (Top-down skeleton)
Brooks의 하향식 모델을 실무로 옮긴 것. 함수 이름보다 **"누가 누구에게 말하는가"**를 먼저 그린다.
- Binder: 클라이언트 프로세스 | binder 드라이버 | 서버 프로세스
- 드라이버 모델: 모듈 | 드라이버 코어(bus/driver/device) | 버스 구현(platform 등) | 내 드라이버
- virtio-msg: virtio 디바이스 드라이버 | virtio core | virtio-msg transport | 버스(FF-A 등) | 디바이스 측

### 전략 4. 외부화: 스케치, 효과 스케치, 스크래치 리팩터링
- **효과 스케치(effect sketch)** — Feathers, *Working Effectively with Legacy Code*: 변경이 영향을 주는 변수와 반환값을 화살표로 그린 작은 손그림.
- **스크래치 리팩터링** — 이해를 위해 이름을 마음대로 바꾸고 함수를 쪼개 본 뒤, **반드시 전부 버린다.** 커널 코드라면 로컬 브랜치에서 `/* 여기서 todo에 enqueue */` 같은 주석을 마구 달아 보는 것도 같은 효과.
- **Hermans의 코드 표시 연습** — 출력한 코드에 변수마다 색을 칠하고, 의존 관계를 선으로 잇는다. 작업기억의 부담을 종이로 옮기는 것이 목적.

### 전략 5. 비콘과 덩어리 사전을 만든다 (Chunk vocabulary)
커널에는 반복되는 관용구가 많다. 한 번 이해한 패턴은 이름을 붙여 "덩어리"로 기억한다.

| 관용구 | 덩어리 이름 |
|---|---|
| `container_of(ptr, type, member)` | "내부 멤버에서 바깥 구조체 찾기" |
| `ops->fn(...)` 함수 포인터 테이블 | "다형성 디스패치 — 실제 구현은 등록 시점에 결정" |
| `module_init` / `module_exit` | "진입·퇴장 지점" |
| `kref_get` / `kref_put(..., release)` | "참조 카운트 — 마지막 put에서 해제" |
| `devm_*` | "디바이스 해제 시 자동 정리" |
| `-EPROBE_DEFER` | "의존성 미준비, 나중에 재시도" |
| `wait_event_*` / `wake_up_*` | "생산자-소비자 동기화" |

Hermans는 이런 지식을 **플래시카드**로 반복하라고 권한다. 지식이 장기기억에 있어야 작업기억을 흐름 추적에 쓸 수 있다.

### 전략 6. 정보 냄새를 강하게: 검색어와 도구
- **Bootlin Elixir**: 커널/AOSP 일부의 식별자 교차 참조. "이 함수는 어디서 호출되나?"에 바로 답한다.
- **clangd + `compile_commands.json`** (`scripts/clang-tools/gen_compile_commands.py`): 실제 빌드 설정 기준의 정의 이동·호출 계층.
- **`git log -S '<식별자>'` / `git blame` → 커밋 메시지**: 커널 커밋 메시지는 "왜"를 설명한다. 코드보다 커밋 메시지가 의도를 더 잘 알려 주는 경우가 많다.
- **`Documentation/`**, LWN 기사, 메일링 리스트 RFC 표지(cover letter): 설계 의도를 먼저 읽고 코드에 들어간다.

### 전략 7. 함께 읽기: Code Reading Club
Hermans가 시작한 코드 읽기 모임 형식. 처음 보는 코드를 **"첫인상(first glance)"** 연습으로 1분간 혼자 보고, 가장 먼저 눈에 띈 것과 그 이유를 적은 뒤 그룹으로 비교한다. 이어서 구조 표시, 중요 라인 고르기, 요약 쓰기를 한다. 팀 단위로 Binder나 virtio 코드를 주 1회 30~60분씩 읽는 데 그대로 쓸 수 있다.

### 보너스. LLM은 가설 생성기로, 검증은 trace로
Nam et al.(ICSE 2024)의 GILT 연구(32명): IDE 안의 LLM 도우미는 **과제 완료율은 유의하게 높였지만, 소요 시간과 이해도 향상은 뚜렷하지 않았다.** 학생과 현업 개발자가 얻는 이득도 달랐다.
→ LLM 답변은 Brooks식 "가설"로 쓰고, ftrace·Perfetto·소스 라인으로 **검증한 것만 노트에 남긴다.**

---

## 4. 주제별 플레이북

### 4.1 Android Binder 트랜잭션

**레인:** 클라이언트 프로세스 → binder 드라이버(커널) → 서버 프로세스

**질문 템플릿**
1. 클라이언트의 `transact()` 호출은 어떤 ioctl로 커널에 들어가나?
2. 커널은 대상 프로세스/스레드를 어떻게 결정하고, 일(work)을 어디에 넣나?
3. 서버 스레드는 어디서 깨어나 어떤 BR_ 명령을 받나?
4. 응답(BC_REPLY)은 어떻게 원래 클라이언트 스레드로 돌아오나?
5. 버퍼는 어디서 할당되고 언제 해제되나? (`BC_FREE_BUFFER`)

**호출 경로 골격 (C 구현 `drivers/android/binder.c` 기준)**
```
[클라이언트 / 사용자 공간]
BpBinder::transact()
  └─ IPCThreadState::transact()
       ├─ writeTransactionData(BC_TRANSACTION)
       └─ waitForResponse() → talkWithDriver() → ioctl(BINDER_WRITE_READ)
[커널]
binder_ioctl()
  └─ binder_ioctl_write_read()
       ├─ binder_thread_write()  — BC_TRANSACTION 처리
       │    └─ binder_transaction()  — 대상 결정, 버퍼 할당/복사, 대상 todo에 enqueue, 깨우기
       └─ binder_thread_read()   — 클라이언트는 BR_TRANSACTION_COMPLETE 후 응답 대기
[서버 / 사용자 공간]
binder_thread_read() → BR_TRANSACTION 반환
  └─ IPCThreadState::executeCommand()
       └─ BBinder::transact() → onTransact()  — 실제 서비스 메서드
       └─ sendReply() → BC_REPLY → binder_transaction(reply=true)
[클라이언트]
binder_thread_read() → BR_REPLY → waitForResponse() 반환
```
> 최신 커널에는 Rust로 작성된 Binder 구현도 존재한다. 분석 대상 커널 버전에서 어느 구현이 빌드되는지 먼저 확인한다.

**동적 확인**
```sh
# 커널 tracepoint (루팅/디버그 빌드)
cd /sys/kernel/tracing
echo 1 > events/binder/binder_transaction/enable
echo 1 > events/binder/binder_transaction_received/enable
cat trace_pipe

# Perfetto (기기 일반)
adb shell perfetto -o /data/misc/perfetto-traces/trace.perfetto-trace -t 10s \
    sched binder_driver am wm
# ui.perfetto.dev에서 열고, binder transaction 슬라이스의 reply 연결을 따라간다.
# Trace Processor SQL: binder_transaction 테이블에서 dur, server_dur 비교
```

### 4.2 커널 디바이스 드라이버 등록 / 해제 (platform 버스 예)

**레인:** 모듈 → 플랫폼 버스 → 드라이버 코어 → 내 드라이버

**질문 템플릿**
1. `module_init` 이후 `probe`가 불리기까지의 경로는?
2. 매칭은 어디서 일어나나? (`of_match_table`, `id_table`, `name`)
3. 드라이버가 먼저 로드되는 경우와 디바이스가 먼저/나중에 추가되는 경우 경로 차이는?
4. `-EPROBE_DEFER`를 반환하면 무슨 일이 일어나나?
5. 해제 시 `remove` 호출과 `devm_` 자원 정리 순서는?

**등록 경로 골격**
```
module_init(foo_init)
  └─ platform_driver_register(&foo_driver)        // 매크로 → __platform_driver_register()
       └─ driver_register()
            └─ bus_add_driver()
                 └─ driver_attach()                // drivers_autoprobe가 켜져 있을 때
                      └─ bus_for_each_dev(..., __driver_attach)
                           ├─ driver_match_device()   // bus->match → platform_match
                           └─ driver_probe_device()
                                └─ __driver_probe_device()
                                     └─ really_probe()
                                          └─ call_driver_probe()
                                               └─ bus->probe → platform_probe()
                                                    └─ foo_probe()
```
디바이스가 나중에 추가되는 경로: `device_add()` → `bus_probe_device()` → `device_initial_probe()` → `__device_attach()` → … → `really_probe()` (두 경로는 `really_probe()`에서 합류한다.)

**해제 경로 골격**
```
module_exit(foo_exit)
  └─ platform_driver_unregister()
       └─ driver_unregister()
            └─ bus_remove_driver()
                 └─ driver_detach()
                      └─ device_release_driver_internal()
                           └─ __device_release_driver()
                                ├─ device_remove() → bus->remove → platform_remove() → foo_remove()
                                └─ devres_release_all()   // devm_* 자원 해제
```
> 함수 이름은 커널 버전에 따라 조금씩 다르다. 위 골격을 그대로 믿지 말고 아래 trace로 **내 커널에서** 확인한다.

**동적 확인**
```sh
cd /sys/kernel/tracing
echo 0 > tracing_on
echo function_graph > current_tracer
echo really_probe > set_graph_function           # probe 경로만
echo __device_release_driver >> set_graph_function  # 해제 경로도
echo 1 > tracing_on

# 모듈 로드/언로드 또는 sysfs bind/unbind로 재현
echo <dev-name> > /sys/bus/platform/drivers/<drv>/unbind
echo <dev-name> > /sys/bus/platform/drivers/<drv>/bind
cat trace

# 또는 trace-cmd 한 줄
trace-cmd record -p function_graph -g really_probe -- modprobe foo
trace-cmd report | less

# 부팅 시 initcall 순서 확인: 커널 커맨드라인에 initcall_debug
# 지연 probe 확인: cat /sys/kernel/debug/devices_deferred
```

### 4.3 virtio-msg

virtio-msg는 Linaro가 주도해 표준화 중인 **메시지 기반 virtio transport**다. 기존 virtio-mmio/virtio-pci가 레지스터 읽기/쓰기로 하던 transport 동작을 **메시지 송수신**으로 바꾸고, virtqueue는 그대로 쓴다. 공통(디바이스) 계층과 메시지를 실어 나르는 버스 계층(예: Arm FF-A 기반 바인딩)이 분리돼 있다. Linux 쪽은 2025년 7월 RFC 패치가 게시된 단계이므로 **이름과 구조가 바뀔 수 있다.**

**레인:** virtio 디바이스 드라이버(virtio-net 등) → virtio core → virtio-msg transport → 버스 구현 → 디바이스 측

**가장 효과적인 전략: 이미 아는 transport와 대조해 읽기**
virtio-msg를 맨땅에서 읽지 말고 `drivers/virtio/virtio_mmio.c`와 **나란히 놓고** 읽는다. 둘 다 `struct virtio_config_ops`를 채우므로, 같은 연산이 MMIO에서는 레지스터 접근, virtio-msg에서는 어떤 메시지로 바뀌는지 표로 대응시킨다.

| `virtio_config_ops` 연산 | virtio-mmio | virtio-msg (직접 채워 넣기) |
|---|---|---|
| `get_status` / `set_status` | 상태 레지스터 읽기/쓰기 | ? |
| `get_features` / `finalize_features` | 기능 선택·기능 레지스터 | ? |
| `get` / `set` (config 공간) | config 영역 MMIO | ? |
| `find_vqs` / `del_vqs` | 큐 레지스터 설정 | ? |
| `reset` | 상태 0 쓰기 | ? |
| 알림(notify) | QueueNotify 레지스터 | ? |

**질문 템플릿**
1. 버스는 디바이스를 어떻게 발견(enumerate)하고 `register_virtio_device()`를 부르나?
2. virtio 초기화 순서(ACKNOWLEDGE → DRIVER → 기능 협상 → FEATURES_OK → 큐 설정 → DRIVER_OK)의 각 단계는 어떤 메시지가 되나?
3. 요청 메시지의 응답은 동기적으로 기다리나, 비동기 콜백인가?
4. 디바이스 → 드라이버 방향 알림(인터럽트 대체)은 어떤 경로로 `vring_interrupt()`에 도달하나?

**virtio core 공통 골격 (transport와 무관)**
```
<transport probe>
  └─ register_virtio_device()        // ACKNOWLEDGE 상태 설정 후 device_add
       └─ virtio_dev_probe()          // virtio 버스의 probe
            ├─ DRIVER 상태 설정
            ├─ config->get_features() / 기능 협상 / finalize_features()
            ├─ FEATURES_OK 설정 및 확인
            └─ drv->probe()           // 예: virtnet_probe() → find_vqs()
                 └─ virtio_device_ready()  // DRIVER_OK
```
**동적 확인:** `set_graph_function`에 `virtio_dev_probe`를 넣고 trace하면, 각 `config->...` 호출이 virtio-msg transport의 어떤 함수로 이어지는지 바로 보인다.

---

## 5. 매일 쓰는 체크리스트

1. **질문 한 개**를 구체적인 식별자를 넣어 적는다. (냄새 강화)
2. **레인**을 먼저 그린다. (하향식 골격)
3. **실행**해서 호출 트리를 뽑는다. (ftrace / Perfetto)
4. 트리의 노드 중 **질문에 답하는 노드만** 소스를 연다.
5. 함수 포인터를 만나면 **등록 지점**(`.probe = ...`, `ops = &...`)을 검색한다.
6. 답과 근거(파일:라인, trace 줄)를 노트에 적는다.
7. 새로 배운 관용구는 **덩어리 사전/플래시카드**에 추가한다.
8. 주 1회 Code Reading Club 형식으로 남과 함께 읽는다.

### 노트 템플릿
```markdown
## Q: (식별자를 포함한 구체적 질문)
- 단계: ①출발점 / ②주변 / ③관계 / ④전체
- 가설:
- 확인 방법: (trace 명령 / 검색어)
- 답:
- 근거: path/to/file.c:123, trace 출력 n줄
- 새로 생긴 질문:
```

---

## 6. 참고문헌

### 논문
1. Xia, X., Bao, L., Lo, D., Xing, Z., Hassan, A. E., Li, S. (2018). *Measuring Program Comprehension: A Large-Scale Field Study with Professionals.* IEEE TSE 44(10). — https://xin-xia.github.io/publication/TSE17.pdf
2. Sillito, J., Murphy, G. C., De Volder, K. (2006). *Questions Programmers Ask During Software Evolution Tasks.* FSE 2006, pp. 23–34. — https://dblp.org/rec/conf/sigsoft/SillitoMV06 (확장판: *Asking and Answering Questions during a Programming Change Task*, IEEE TSE 34(4), 2008)
3. LaToza, T. D., Myers, B. A. (2010). *Developers Ask Reachability Questions.* ICSE 2010. — https://memphis-cs.github.io/comp-7085-8085-2012-fall/papers/LaToza2010ICSE.pdf
4. Roehm, T., Tiarks, R., Koschke, R., Maalej, W. (2012). *How Do Professional Developers Comprehend Software?* ICSE 2012, pp. 255–265. — https://memphis-cs.github.io/comp-7085-8085-2012-fall/papers/Roehm2012ICSE.pdf
5. Cornelissen, B., Zaidman, A., van Deursen, A., Moonen, L., Koschke, R. (2009). *A Systematic Survey of Program Comprehension through Dynamic Analysis.* IEEE TSE 35(5), pp. 684–702. — https://repository.tudelft.nl/record/uuid:2ed676bb-99b5-4ce4-afea-c9ed977e89d6
6. Lawrance, J., Bogart, C., Burnett, M., Bellamy, R., Rector, K., Fleming, S. D. (2013). *How Programmers Debug, Revisited: An Information Foraging Theory Perspective.* IEEE TSE 39(2), pp. 197–215. — https://web.engr.oregonstate.edu/~burnett/Reprints/TSE-IFT-2013-asprinted.pdf
7. von Mayrhauser, A., Vans, A. M. (1995). *Program Comprehension During Software Maintenance and Evolution.* IEEE Computer 28(8), pp. 44–55. — https://www.cs.kent.edu/~jmaletic/cs69995-PC/papers/von_mayrhauser-1995.pdf
8. Storey, M.-A. (2006). *Theories, Methods and Tools in Program Comprehension: Past, Present and Future.* Software Quality Journal 14(3), pp. 187–208. — https://doi.org/10.1007/s11219-006-9216-4
9. Brooks, R. (1983). *Towards a Theory of the Comprehension of Computer Programs.* International Journal of Man-Machine Studies 18(6).
10. Pennington, N. (1987). *Stimulus Structures and Mental Representations in Expert Comprehension of Computer Programs.* Cognitive Psychology 19(3).
11. Nam, D., Macvean, A., Hellendoorn, V., Vasilescu, B., Myers, B. (2024). *Using an LLM to Help With Code Understanding.* ICSE 2024. — https://arxiv.org/abs/2307.08177

### 책·교육 자료·칼럼
12. Hermans, F. (2021). *The Programmer's Brain.* Manning. — https://www.manning.com/books/the-programmers-brain · InfoQ 강연 https://www.infoq.com/presentations/reading-code
13. Code Reading Club (Hermans 외) — 첫인상 연습 등 워크숍 자료. Marit van Dijk 발표 자료: https://speakerdeck.com/mlvandijk/code-reading-workshop
14. Feathers, M. (2004). *Working Effectively with Legacy Code.* Prentice Hall. — 효과 스케치, 스크래치 리팩터링. https://www.oreilly.com/library/view/working-effectively-with/0131177052/
15. Spinellis, D. (2003). *Code Reading: The Open Source Perspective.* Addison-Wesley.
16. Seibel, P. (2014). *Code is not literature.* — https://gigamonkeys.com/code-reading/

### 주제별 1차 자료
17. Linux kernel ftrace 문서 — https://docs.kernel.org/trace/ftrace.html
18. Linux driver model 문서 — https://docs.kernel.org/driver-api/driver-model/
19. Bootlin Elixir Cross Referencer — https://elixir.bootlin.com/
20. Android Binder overview (AOSP) — https://source.android.com/docs/core/architecture/ipc/binder-overview
21. Gargenta, A. (2013). *Deep Dive into Android IPC/Binder Framework.* Android Builders Summit. — https://events.static.linuxfound.org/images/stories/slides/abs2013_gargentas.pdf
22. Perfetto Android 트레이싱 — https://perfetto.dev/docs/quickstart/android-tracing · IPC & Binder 분석 힌트 https://developer.android.com/agents/skills/profilers/perfetto-trace-analysis/references/hints_ipc
23. Linaro, *What is virtio-msg?* — https://www.linaro.org/blog/what-is-virtio-msg-a-message-based-virtio-transport-for-heterogeneous-systems
24. Linaro, *How virtio-msg works: a technical deep dive* — https://www.linaro.org/blog/how-virtio-msg-works-a-technical-deep-dive-into-message-based-virtio-1/
25. Linux virtio-msg transport RFC (2025-07) — https://lkml.indiana.edu/hypermail/linux/kernel/2507.3/06966.html
