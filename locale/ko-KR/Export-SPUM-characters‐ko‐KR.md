# 코드에서 프리팹 쓰기

저장한 유닛은 `Assets/SPUM/Resources/Units`에 있는 프리팹입니다. 프리팹의 `SPUM_Prefabs` 컴포넌트가 **상태**와 **클립 번호**로 애니메이션을 재생합니다.

| 상태 | 쓰임 |
|---|---|
| `IDLE` | 서 있기 |
| `MOVE` | 걷기·달리기 |
| `ATTACK` | 공격과 스킬 |
| `DAMAGED` | 피격 |
| `DEBUFF` | 기절 등 디버프 |
| `DEATH` | 사망 |
| `OTHER` | 버프, 앉기, 집중 등 |

클립 번호는 그 상태 목록에서 클립의 순서입니다. SPUM 씬의 **ANIM STATE** 탭에서 볼 수 있습니다.

1. 저장한 유닛 프리팹을 장면에 끌어다 놓습니다.
2. 유닛(루트 오브젝트나 그 부모)에 아래 같은 스크립트를 붙입니다.

```csharp
using UnityEngine;

public class MyUnit : MonoBehaviour
{
    SPUM_Prefabs unit;

    void Start()
    {
        unit = GetComponentInChildren<SPUM_Prefabs>();
        if (!unit.allListsHaveItemsExist()) unit.PopulateAnimationLists();
        unit.OverrideControllerInit();          // 애니메이션 재생 전에 한 번
        unit.PlayAnimation(PlayerState.IDLE, 0);
    }

    public void Walk()   => unit.PlayAnimation(PlayerState.MOVE, 0);
    public void Attack() => unit.PlayAnimation(PlayerState.ATTACK, 0);
    public void Die()    => unit.PlayAnimation(PlayerState.DEATH, 0);

    // SPUM 유닛은 왼쪽을 봅니다. 오른쪽을 보게 하려면 뒤집습니다.
    public void FaceRight(bool right) =>
        unit.transform.localScale = new Vector3(right ? -1 : 1, 1, 1);
}
```

클릭해서 움직이는 전체 예제는 [샘플 씬](https://github.com/soonsoon2/SPUM/wiki/How-to-use-SPUM%E2%80%90ko%E2%80%90KR#샘플-씬)의 `Assets/SPUM/Sample/Script/PlayerObj.cs`, `PlayerManager.cs`를 보세요.

예전 SPUM은 `RunState`, `Attack` 같은 Animator 파라미터를 썼습니다. 1.7.0부터는 위처럼 `PlayAnimation`을 씁니다.

# 다른 프로젝트로 옮기기

프리팹이 SPUM의 스크립트와 파츠 그림을 쓰기 때문에 옮길 프로젝트에도 SPUM이 있어야 합니다.

1. 옮길 프로젝트에 같은 버전의 SPUM을 설치합니다([설치](https://github.com/soonsoon2/SPUM/wiki/Building-the-SPUM-environment%E2%80%90ko%E2%80%90KR)). 유닛이 애드온 파츠를 쓰면 같은 애드온도 설치합니다.
2. 유닛 프리팹을 `.meta` 파일과 함께 옮길 프로젝트의 `Assets/SPUM/Resources/Units`에 복사합니다.

유닛 프리팹을 오른쪽 클릭해 **Export Package…** 를 고르고 **Include dependencies**를 켠 채 내보낸 뒤, 그 패키지를 가져와도 됩니다. 다른 버전의 SPUM이 있는 프로젝트에는 가져오지 마세요.

# 스프라이트 시트와 GIF(베타)

시트 내보내기는 유닛의 애니메이션을 스프라이트 시트 이미지로, 원하면 GIF로도 저장합니다.

1. `Assets/SPUM/Sprite_SheetExporter(Beta)/Scene/SPUM_SheetExporter.unity`를 엽니다.
2. Game 창을 1920×1080 이상으로 맞춥니다. 작으면 Inspector에 경고와 **OK Change resolution now.** 버튼이 나옵니다.
3. Hierarchy에서 **SPUM_ExporterManager**를 고르고 Inspector에 유닛 프리팹을 넣습니다.
4. 이미지 이름, 클립별 파일 나누기, 배율, 프레임 수, GIF 내보내기와 GIF 배경을 정하고 **Make Sprite Images**를 누릅니다. **RELOAD CLIP DATA**는 유닛의 클립을 다시 읽습니다.
5. 이미지는 `Assets/SPUM/ScreenShots`, GIF는 `Assets/SPUM/ScreenShots/GifExports`에 저장됩니다.

Unity에서 시트를 쓰려면 **Texture Type**을 *Sprite (2D and UI)*, **Sprite Mode**를 *Multiple*로 바꾸고, **Sprite Editor**에서 칸 수로 자른 뒤 기준점을 캐릭터 발에 맞춥니다.

시트 내보내기는 베타 도구라 설정이 바뀔 수 있습니다.
