# 애드온 팩

애드온 팩은 SPUM에 파츠와 완성 유닛을 더합니다. Unity 에셋스토어에서 팝니다. 현재 애드온 버전은 **3.1.2**(Unity 6000.0 ~ 6000.3, Built-in Render Pipeline)입니다.

| 팩 | 에셋스토어 |
|---|---|
| Pixel Units - SPUM Bundle Pack Basic | [링크](https://assetstore.unity.com/packages/2d/characters/pixel-units-spum-bundle-pack-basic-192104) |
| 2D Retro Heroes - SPUM Premium Addon Pack | [링크](https://assetstore.unity.com/packages/2d/characters/2d-retro-heroes-spum-premium-addon-pack-192747) |
| 2D Monster ORC - SPUM Premium Addon Pack | [링크](https://assetstore.unity.com/packages/2d/characters/2d-monster-orc-spum-premium-addon-pack-197211) |
| 2D Monster Undead - SPUM Premium Addon Pack | [링크](https://assetstore.unity.com/packages/2d/characters/2d-monster-undead-spum-premium-addon-pack-200884) |
| 2D Elf - SPUM Premium Addon Pack | [링크](https://assetstore.unity.com/packages/2d/characters/2d-elf-spum-premium-addon-pack-217136) |
| 2D Modern Pack - SPUM Premium Addon Pack | [링크](https://assetstore.unity.com/packages/2d/characters/2d-modern-pack-spum-premium-addon-pack-266333) |
| SPUM : Ultimate Resource Bundle Pack(이펙트·맵·샘플 빌리지, SPUM Manager 미포함) | [링크](https://assetstore.unity.com/packages/2d/characters/spum-ultimate-resource-bundle-pack-345828) |

# 애드온 적용

1. Unity에서 **Window → Package Manager → My Assets**를 열고 팩을 골라 **Download**, **Import**를 누릅니다.
2. 팩은 `Assets/SPUM/Resources/Addons/<팩 이름>`에 들어갑니다. 팩마다 `README.txt`와 `Index.json`이 있습니다.
3. SPUM 씬을 열고 **Play**를 누르면 파츠 목록에 팩 탭이 생깁니다.
4. 팩이 안 보이면 Hierarchy에서 **SPUM_Manager**를 고르고 Inspector의 **REGENERATE DATA & LOAD PACKAGES**를 누릅니다.

**SPUM Manager 없이.** 팩의 완성 유닛 프리팹은 그것만으로 씁니다. 3.1.2부터는 프리팹이 쓰는 기본 파츠(Legacy, Ver121, Ver300)도 팩에 들어 있어 SPUM Manager 없이도 제대로 보입니다. 그 유닛을 고치거나 새로 만들려면 SPUM Manager 1.7.0 이상이 필요합니다.

**무료판과 함께.** 애드온 팩은 SPUM 1.9.0과 같은 폴더를 쓰므로 무료판에도 가져올 수 있습니다. 팩에 든 기본 파츠가 무료판의 작은 Legacy 세트를 대신합니다.

# 예전 애드온

3.0.0보다 예전 애드온은 옛 폴더 구조를 씁니다. 업데이트할 때는 예전 팩 폴더를 지우고 3.1.2를 가져옵니다. [업데이트](https://github.com/soonsoon2/SPUM/wiki/Building-the-SPUM-environment%E2%80%90ko%E2%80%90KR#업데이트)를 보세요.
