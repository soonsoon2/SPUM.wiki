# 필요한 환경

* **유료판: Unity 6000.0 ~ 6000.3 (Built-in Render Pipeline).** Unity 6000.0, 6000.3에서 확인했습니다.
* **무료판: Unity 2022.3 ~ 6000.3 (Built-in Render Pipeline).** Unity 2022.3, 2023.2, 6000.0, 6000.3, 6000.5에서 확인했습니다.
* **필요한 Unity 패키지:** uGUI, 2D Sprite. 유료판은 가져올 때 자동으로 설치되고, 무료판 프로젝트에는 이미 들어 있습니다.
* **입력:** 기존 Input Manager, Input System, 둘 다 켠 설정 모두 됩니다.
* **플랫폼:** 제작 화면은 Windows·macOS의 Unity 에디터에서 돌아갑니다. 저장한 프리팹은 Unity가 지원하는 모든 플랫폼 빌드에서 씁니다.

SPUM 1.9.0은 예전 Unity(2019~2021)를 지원하지 않습니다. 유료판과 애드온 팩은 Unity 6000.0 이상이 필요합니다.

# 유료판 설치

1. Unity 에셋스토어에서 [2D Pixel Unit Maker - SPUM](https://assetstore.unity.com/packages/2d/characters/2d-pixel-unit-maker-spum-188715)을 삽니다.
2. Unity에서 **Window → Package Manager**를 열고 **My Assets**에서 **2D Pixel Unit Maker - SPUM**을 고릅니다.
3. **Download**, **Import**를 누릅니다. 필요한 패키지(uGUI, 2D Sprite)는 자동으로 들어갑니다.
4. `Assets/SPUM/Scene/SPUM_Scene.unity`를 열고 **Play**를 누릅니다.

**클린 설치.** 프로젝트에 예전 SPUM이 있었거나 뭔가 깨져 보이면 **Tools → SPUM → Clean Install**을 씁니다. SPUM을 깨끗하게 다시 설치하고, 끝나면 SPUM 씬을 엽니다.

# 무료판 설치

**방법 A — 저장소의 `Unity` 폴더를 프로젝트로 열기**

1. [soonsoon2/SPUM](https://github.com/soonsoon2/SPUM)을 내려받거나(Code → Download ZIP) 클론합니다.
2. Unity Hub에서 **Add project from disk**로 그 안의 `Unity` 폴더를 고르고 Unity 2022.3 ~ 6000.3 (Built-in Render Pipeline)으로 엽니다. Unity 2023.2에서는 방법 B를 쓰세요. 이 프로젝트에 든 Input System 패키지가 2023.2에서 오류를 냅니다.
3. `Assets/SPUM/Scene/SPUM_Scene.unity`를 열고 **Play**를 누릅니다.

**방법 B — 내 프로젝트에 넣기**

1. [Releases](https://github.com/soonsoon2/SPUM/releases)에서 `SPUM_1.9.0_Free.unitypackage`를 받습니다.
2. 프로젝트에 끌어다 놓고 **Import**를 누릅니다.
3. `Assets/SPUM/Scene/SPUM_Scene.unity`를 열고 **Play**를 누릅니다.

# 설치 확인

* SPUM 파일은 `Assets/SPUM`에 있습니다. 파츠는 `Assets/SPUM/Resources/Addons/<팩 이름>`에 있고, 팩마다 `Index.json`이 있습니다.
* 예전 버전의 "Install Resources Data" 같은 설치 버튼은 이제 없습니다.
* 파츠 목록이 비어 있거나 애드온이 안 보이면 Hierarchy에서 **SPUM_Manager**를 고르고 Inspector의 **REGENERATE DATA & LOAD PACKAGES**를 누릅니다. 읽어 들인 팩은 Console에 나옵니다.
* SPUM 화면은 1920×1080 기준입니다. Game 창을 1920×1080(Full HD)으로 맞추면 가장 잘 보입니다.

# 업데이트

* **먼저 유닛을 백업합니다:** `Assets/SPUM/Resources/Units`
* **유료 1.7.0 이상 → 1.9.0:** 예전 `Assets/SPUM` 폴더를 지우고(백업은 남김) 1.9.0을 가져오거나 **Tools → SPUM → Clean Install**을 씁니다. 백업한 유닛을 `Assets/SPUM/Resources/Units`에 다시 넣습니다.
* **유료 1.6.x 이하:** 이 버전들은 파츠를 `Assets/Resources/SPUM`에 두었습니다. `Assets/SPUM`과 `Assets/Resources/SPUM`을 모두 지우고 1.9.0을 설치합니다. 이때 만든 유닛은 옛 형식이라 열리지 않을 수 있으니, 파츠가 빠져 보이면 다시 만듭니다.
* **무료 1.0.2 → 무료 1.9.0:** `Assets/SPUM`과 `Assets/Resources/SPUM`을 지우고 무료판 1.9.0을 설치합니다. 1.0.2에서 만든 캐릭터는 `Assets/Resources/SPUM/SPUM_Units`에 있어 이때 함께 지워지고, 1.9.0에서는 열리지 않습니다. 계속 쓰려면 먼저 프로젝트 전체를 복사해 두거나 1.9.0을 새 프로젝트에 설치하세요.
* **무료 1.9.0 → 유료 1.9.0:** 유닛을 백업합니다. Unity 6000.0보다 낮은 버전을 쓰고 있으면 프로젝트를 6000.0 ~ 6000.3으로 먼저 올린 뒤, 같은 프로젝트에 유료판을 가져옵니다. 무료판에서 만든 유닛이 유료판에서 열립니다.
