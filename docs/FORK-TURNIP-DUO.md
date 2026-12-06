# 포크: Turnip 드라이버 선택 (단일 화면판, Retroid Pocket Duo)

이 포크의 단일 화면 앱(`editions/single-screen`)에서는 게임이 쓸 Vulkan 드라이버를 고를 수 있습니다.

## 앱에서

설정 > Performance > **Graphics driver**

| 값 | 동작 |
|---|---|
| Automatic (기본) | Adreno 722(Retroid Pocket Duo)에서는 Turnip을 씁니다. 내장 드라이버가 있으면 그것을, 없으면 가져온 드라이버를 씁니다. 다른 GPU는 시스템 드라이버를 씁니다. |
| System (Qualcomm) | 기기의 기본 드라이버를 씁니다. |
| Built-in Turnip | APK에 넣은 드라이버를 씁니다. |
| Your Turnip driver | 직접 가져온 드라이버를 씁니다. |

- 이 줄에서 **A**(또는 탭)를 누르면 Turnip 드라이버 `.zip`을 가져옵니다. AdrenoTools 형식(`meta.json` + `.so`)이고, `Turnip-Duo-v7.5.zip` 같은 파일입니다. 가져온 파일은 `files/turnip/custom/`에 저장됩니다.
- 바꾼 값은 다음 게임 시작부터 적용됩니다.
- 이 줄의 도움말에 지난번 시작 때 실제로 쓰인 드라이버가 표시됩니다.
- Turnip으로 시작했다가 처음 몇 초 안에 게임이 멈추면, 그 드라이버는 다음 시작부터 시스템 드라이버로 대체됩니다. 설정을 다시 저장하거나 드라이버를 새로 가져오면 다시 시도합니다.
- 게임 코드에 드라이버 전환 지점(`recomp_vk_loader_v1`)이 없으면 Turnip을 쓸 수 없습니다. 이때 도움말이 1.3.0 빌더로 게임 코드를 다시 빌드하라고 알려줍니다.

### Mesa 옵션 (선택)

`files/settings/turnip-env.txt`에 한 줄에 하나씩 `NAME=VALUE`를 적으면, 드라이버를 열기 전에 그 값이 적용됩니다.

- 이름이 `TU_`, `FD_`, `IR3_`, `MESA_`로 시작하는 것만 받습니다. 예: `TU_DEBUG=...`
- Mesa 셰이더 캐시는 따로 정하지 않으면 `files/turnip/shader-cache`에 저장됩니다.

## Retroid Pocket Duo 최적화

Duo는 다음 중 하나로 알아봅니다.

- GPU 검사 결과의 기기 ID가 `0x43020100`(Adreno 722)인 경우
- 기기 이름에 "Retroid"와 "Duo"가 들어 있고 "Lite"는 없는 경우 (Duo Lite는 Adreno 610이라 제외)

**첫 실행 설정 (`DuoProfile.applyDefaults`)**

- 설정을 한 번도 저장한 적 없는 Duo에서만, 한 번 **Battery 프리셋**을 저장합니다.
  - 30 fps 제한(원래 콘솔과 같은 값, 고른 프레임 간격) + 100 % 렌더 + FSR 1
  - 기본값인 60 fps(Max)는 Adreno 722로는 유지할 수 없습니다. 프로젝트가 측정한 훨씬 큰 Adreno 730에서도 약 25 fps였습니다.
- 이미 설정을 저장한 적이 있으면 건드리지 않습니다.
- 적용했다는 기록은 `settings/duo-defaults.txt`에 남습니다. 이후에는 사용자가 고른 값이 항상 유지됩니다.

**화면 주사율**

손대지 않습니다. 게임이 기본으로 켜 두는 스위치(`diag-fr-120`)가 Android에 120Hz를 요청하고, 그 120Hz 간격에 맞춰 프레임을 내보냅니다. 30, 40, 24 fps는 모두 120Hz에서 고르게 나뉩니다.

**그 밖에**

- **Graphics driver**의 Automatic은 Duo에서 Turnip을 고릅니다.
- CPU 코어 배치는 원래 소스(`runtime/cpu_topology.h`)가 커널이 알려주는 코어 구성으로 정하기 때문에, Q7790에도 따로 손대지 않고 맞게 동작합니다.

**런타임 수정 (`runtime/`)**

- **바다 파도/부력 수정 (`generic_renderer.cpp`)**: 128×128 `k_32_FLOAT` 수면 시뮬레이션 맵의 CPU writeback을 기본 비활성화하여 Duo에서 파도가 솟구치며 캐릭터가 빨려 들어가는 문제를 막습니다(`diag-duo-water-writeback` 스위치로 기존 동작 복원 가능).
- **수면 반사 클립 평면 수정 (`generic_renderer.cpp`)**: `PA_CL_CLIP_CNTL` 비트 0이 켜진 수면 반사 패스에서 사용자 클립 평면 0(`g_ClipPlane`)을 셰이더 상수로 전달해 물속 구조물·캐릭터가 수면 위로 반사되는 깨짐을 수정합니다.
- **Vulkan 워커 스레드 우선순위 유지 (`generic_renderer.cpp`, `guest_cooperative_executor.cpp`)**: `recomp-render-w`에 `nice -4`를 적용하고(`diag-duo-worker-nice-off`로 해제 가능), world-stop 양보(`stopYieldLocked`) 종료 시 `0`으로 초기화하지 않고 원래 nice 값으로 복원해 Duo 실측 기준 비자발적 선점을 약 70% 줄였습니다.

## 빌드

```
cd editions/single-screen/android
./gradlew :app:assemblePublic                                   # 내장 드라이버 없이 (앱에서 가져오기)
./gradlew :app:assemblePublic -PturnipDriver=/path/Turnip-Duo-v7.5.zip   # 내장 드라이버 포함
```

빌드 옵션:

- `-PturnipDriverSha256=<hex>`: 내장 드라이버의 해시를 고정합니다. 다른 파일이 들어가면 빌드가 멈춥니다.
- `-PturnipAuto=a722|a730|a722,a730|none`: Automatic이 Turnip을 켤 GPU를 정합니다. 기본값은 `a722`입니다.

GitHub Actions의 **build single-screen APK (fork)** 워크플로를 실행해도 APK를 만들 수 있습니다.

- 저장소 시크릿 `FP_SIGNING_KEY_PEM`과 `FP_SIGNING_CERT_DER_B64`를 넣어 두면 본인 키로 서명합니다. 넣지 않으면 서명하지 않은 APK가 나옵니다.
- 업데이트할 때는 늘 **같은 키**로 서명해야 앱을 지우지 않고 덮어 설치할 수 있습니다. 앱을 지우면 세이브도 지워집니다.
