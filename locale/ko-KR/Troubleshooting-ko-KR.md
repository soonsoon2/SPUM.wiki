# 문제 해결

먼저 버전을 확인하세요. SPUM 1.9.0은 **Unity 6000.0 ~ 6000.3**(Built-in Render Pipeline)이 필요하고(무료판은 Unity 2022.3부터), 애드온은 **3.1.2**를 씁니다. 버전은 `Assets/SPUM/README.txt` 맨 위와 SPUM 화면(VER 190)에 있습니다.

### 가져온 뒤 스크립트 오류가 남. 예: `'SPUM_Prefabs' does not contain a definition for 'UnitTypeChanged'`, `'isRideHorse'`

프로젝트에 SPUM 두 버전이 섞여 있습니다. 대개 옛 SPUM이나 옛 무료판이 새 버전과 함께 있는 경우입니다.

1. `Assets/SPUM/Resources/Units`를 백업합니다. 무료 1.0.2의 유닛은 `Assets/Resources/SPUM/SPUM_Units`에 있고 1.9.0에서는 열리지 않으니, 계속 쓰려면 먼저 프로젝트 전체를 복사해 둡니다.
2. `Assets/SPUM`, 그리고 있다면 `Assets/Resources/SPUM`을 지웁니다.
3. SPUM 1.9.0을 다시 가져온 뒤(유료판은 **Tools → SPUM → Clean Install**도 됨) 애드온을 가져옵니다.

### Unity 2021 이하에서 스크립트 오류가 많이 남

무료판은 Unity 2022.3 ~ 6000.3, 유료판은 Unity 6000.0 ~ 6000.3 (Built-in Render Pipeline)으로 여세요.

### `Button does not contain a definition for 'onClick'` 같은 UI 오류

uGUI 패키지가 없거나 프로젝트에 이름이 `Button`인 스크립트가 따로 있습니다. Package Manager에서 **uGUI**(com.unity.ugui)를 설치하거나 내 `Button` 클래스 이름을 바꾸세요.

### 파츠 목록이 비어 있거나 애드온이 안 보임

SPUM 씬의 Hierarchy에서 **SPUM_Manager**를 고르고 Inspector의 **REGENERATE DATA & LOAD PACKAGES**를 누르세요. `Assets/SPUM/Resources/Addons`의 팩 폴더마다 `Index.json`이 있어야 합니다.

### 애니메이션 미리보기에서 `Animator.GotoState: State could not be found`

유닛의 애니메이션 데이터가 예전 것입니다. **REGENERATE DATA & LOAD PACKAGES**를 누른 뒤 유닛을 불러와 **EDIT UNIT**으로 다시 저장하세요. 예전 버전에서 업데이트했다면 [업데이트](https://github.com/soonsoon2/SPUM/wiki/Building-the-SPUM-environment%E2%80%90ko%E2%80%90KR#업데이트)를 보세요.

### 버튼이 반응하지 않거나 입력 오류가 남

SPUM은 Input Manager와 Input System을 모두 지원합니다. **Edit → Project Settings → Player → Active Input Handling**을 확인하세요. *Both*는 항상 됩니다. *Input System Package (New)* 라면 Input System 패키지가 설치되어 있어야 합니다.

### 화면 배치가 깨지거나 시트 내보내기 이미지가 회색임

Game 창을 1920×1080(Full HD) 이상으로 맞추세요.

### 코드나 다른 프로젝트에서 불러온 유닛의 파츠가 빠짐

이 프로젝트에 설치되지 않은 팩의 파츠입니다. 같은 애드온 팩을 설치하고 **REGENERATE DATA & LOAD PACKAGES**를 누르세요.

그래도 안 되면 Unity 버전, SPUM 버전, Console의 첫 오류를 적어 [이슈](https://github.com/soonsoon2/SPUM/issues)를 남기거나 soonsoon@soonsoons.com으로 메일 주세요.
