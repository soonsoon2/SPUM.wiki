이 페이지는 SPUM Manager **1.9.0**(유료판·무료판) 기준입니다. 화면은 무료판이며, 유료판에는 파츠가 더 많고 말 버튼이 있습니다.

# 화면 구성

`Assets/SPUM/Scene/SPUM_Scene.unity`를 열고 **Play**를 누릅니다. Game 창을 1920×1080으로 맞추면 아래처럼 보입니다.

![SPUM 메인 화면](https://github.com/soonsoon2/SPUM/wiki/images/190/01_main.png)

| 영역 | 하는 일 |
|---|---|
| 왼쪽 | **RANDOM COLOR**(켜면 랜덤할 때 색도 바꿈) · **SAVE UNIT**(불러온 유닛을 고칠 때는 **EDIT UNIT**) · **LOAD UNIT** · **NEW UNIT** · **UNIT CODE** |
| 미리보기 위 | 유닛 이름(프리팹 이름으로 저장) · 저장한 유닛 수 |
| 미리보기 옆 | **+ / −** 확대·축소 · 몸 버튼(일반 유닛) · 말 버튼(유료판만) |
| 미리보기 아래 | 지금 클립과 길이 · **TIME**(클립 안에서 위치 옮기기) · **SPEED**(재생 속도) |
| 아래 탭 | **CONCEPT**(컨셉 생성) · **ANIM STATE**(상태별 클립) · **ANIM PRESET**(애니메이션 묶음 저장) |
| 오른쪽 | 파츠 카드 · **RANDOM**(잠그지 않은 파츠 모두 랜덤) · **RESET**(잠그지 않은 파츠 모두 빼기) |

# 파츠

파츠 카드는 왼쪽 위부터 **눈, 머리, 수염, 투구, 옷, 바지, 갑옷, 등, 무기(한 손), 무기(다른 손)** 입니다. 착용한 파츠는 카드 아이콘이 빨갛게 바뀝니다.

| 버튼 | 하는 일 |
|---|---|
| 카드 그림 | 그 자리의 파츠 목록을 엽니다 |
| **C** | 착용한 파츠의 색을 바꿉니다 |
| **R** | 이 자리의 파츠를 랜덤으로 고릅니다 |
| **D** | 파츠를 뺍니다 |
| 잠금(파란 버튼) | 자리를 잠급니다. **R**, **D**, **RANDOM**, **RESET**은 잠긴 자리를 건드리지 않습니다. |
| **M**(머리 카드) | 머리 마스크를 켜고 끕니다. 투구 아래로 머리를 같이 쓸 때 씁니다. |

**파츠 고르기.** 카드 그림을 누르면 파츠 목록이 열립니다. 위쪽 탭은 팩별로 나뉩니다(예: **LEGACY**, **VER300**, 애드온 이름). 파츠를 눌러 입히고 **CLOSE**를 누릅니다.

![파츠 목록](https://github.com/soonsoon2/SPUM/wiki/images/190/02_part_select.png)

탭에 팩이나 애드온이 안 보이면 [문제 해결](https://github.com/soonsoon2/SPUM/wiki/Troubleshooting-ko-KR)을 보세요.

# 색

착용한 파츠의 **C**를 누릅니다.

![색 선택](https://github.com/soonsoon2/SPUM/wiki/images/190/03_color.png)

* **TYPE 1 / TYPE 2**로 두 가지 색 선택 방식을 바꿉니다.
* 색 영역에서 고르거나 HEX 코드(예: `712626`)를 입력합니다. **COPY**는 HEX 코드를 복사합니다.
* 아래 칸에 자주 쓰는 색을 모아 둡니다. 빈 칸을 누르면 지금 색이 저장되고, 저장된 칸을 누르면 그 색을 씁니다.
* **SELECT**로 적용하고 **X**로 닫습니다.

# 미리보기와 애니메이션

* **+ / −**로 미리보기를 확대·축소합니다.
* **TIME**으로 클립의 한 순간을 보고, **SPEED**로 재생 속도를 늦추거나 빠르게 합니다.
* **ANIM STATE**에는 IDLE, MOVE, ATTACK, DAMAGED, DEATH, DEBUFF, OTHER 일곱 상태가 있습니다. 상태를 누르면 그 상태의 클립을 보고, 미리 재생하고, 직접 만든 클립을 더할 수 있습니다.

![애니메이션 상태](https://github.com/soonsoon2/SPUM/wiki/images/190/04_anim_state.png)

* **ANIM PRESET**은 지금 유닛의 애니메이션 묶음을 프리셋으로 저장합니다. **ADD**로 만들고, 이름을 바꾸고, 다른 유닛에 적용합니다.

![애니메이션 프리셋](https://github.com/soonsoon2/SPUM/wiki/images/190/05_anim_preset.png)

무료판에는 클립 14개가 있습니다: 대기, 이동, 일반·활·마법 공격과 스킬, 피격, 사망, 기절, 집중, 버프, 앉기.

# 컨셉 생성

**CONCEPT** 탭(SPUM CG, 1.8.0에서 추가)은 조건을 골라 캐릭터를 만들어 줍니다.

![컨셉 생성](https://github.com/soonsoon2/SPUM/wiki/images/190/06_concept.png)

1. **THEME**(테마), **RACE**(종족), **GENDER**(성별), **CLASS**(직업), **STYLE**(스타일)을 고릅니다. **ALL**은 그 줄을 모두 고르고, 빨간 **D**는 그 줄을 비웁니다.
2. **FIX BODY**는 지금 몸을 유지합니다. **STYLE ALLOW EMPTY**는 스타일에 맞는 파츠가 없을 때 그 자리를 비워 둡니다.
3. **GENERATE**를 누릅니다. 다시 누르면 다른 결과가 나옵니다. **RESET**은 조건을 지웁니다.

컨셉 생성은 프로젝트에 설치된 파츠만 씁니다. 무료판에서는 무료 사람 파츠로 만들어집니다.

# 저장·불러오기·수정

**저장.** **SAVE UNIT**을 누르면 저장한 이름이 뜨고, 유닛 수가 늘고, 새 빈 유닛이 시작됩니다. 프리팹은 `Assets/SPUM/Resources/Units/<유닛 이름>.prefab`으로 저장됩니다.

![저장](https://github.com/soonsoon2/SPUM/wiki/images/190/08_saved.png)

**불러오기와 수정.** **LOAD UNIT**을 누르면 저장한 유닛이 보입니다.

![유닛 불러오기](https://github.com/soonsoon2/SPUM/wiki/images/190/09_load.png)

* 유닛을 누르면 불러옵니다. **SAVE UNIT**이 **EDIT UNIT**으로 바뀌며, 고친 뒤 누르면 같은 프리팹에 저장됩니다.
* 유닛의 빨간 **X**는 그 유닛을 지웁니다.
* **<**, **>** 로 쪽을 넘깁니다.
* **BATCH PROCESS MODE**는 일괄 모드로 바꿉니다. 고른 애니메이션 프리셋을 저장된 유닛 전부에 적용할 수 있습니다.

**새 유닛.** **NEW UNIT**은 편집 화면을 비우고 새 유닛을 시작합니다. 지금 유닛을 먼저 저장하세요.

# 유닛 코드

**UNIT CODE**는 지금 유닛을 글자 코드로 바꿔, 공유하거나 Unity 밖에 보관할 수 있게 합니다.

![유닛 코드](https://github.com/soonsoon2/SPUM/wiki/images/190/07_unit_code.png)

* 창을 열면 지금 유닛의 코드가 들어 있습니다. **Copy**로 복사합니다.
* 코드로 유닛을 다시 만들려면 코드를 붙여 넣고 **Load**, **Apply**를 누릅니다.
* 코드는 프로젝트에 설치된 파츠만 다시 만들 수 있습니다.

# 샘플 씬

`Assets/SPUM/Sample/Scene/Sample.unity`는 저장한 유닛을 작은 장면에 세워 보여 줍니다.

![샘플 씬](https://github.com/soonsoon2/SPUM/wiki/images/190/10_sample.png)

1. SPUM 씬에서 유닛을 하나 이상 저장합니다.
2. 샘플 씬을 열고 **Play**를 누릅니다. 저장한 유닛이 자동으로 놓입니다.
3. 유닛을 누르면 선택되고 애니메이션 버튼이 나옵니다. 바닥을 누르면 그곳으로 움직입니다.

재생하지 않을 때는 Hierarchy의 **PlayerManager**를 골라 Inspector 버튼을 씁니다. **CREATE UNIT**은 저장한 유닛을 놓고, **Align UNIT**은 줄을 맞추고, **CLEAR UNIT**은 지우고, **CAPTURE UNITS**는 `Assets/SPUM/ScreenShots`에 사진을 저장합니다. 이 폴더가 아직 없으면 먼저 만들어 주세요.

내 장면에서 유닛을 쓰는 방법은 [게임에서 쓰기](https://github.com/soonsoon2/SPUM/wiki/Export-SPUM-characters%E2%80%90ko%E2%80%90KR)를 보세요.
