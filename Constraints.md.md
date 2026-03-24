# Constraint 시스템

콘텐츠 호환성을 선언적으로 제어하는 규칙 엔진입니다. 특정 종족이 착용할 수 있는 의류, 사용 가능한 특성, 헤드타입 등을 XML로 제한할 수 있습니다.

## 개요

Constraint는 `ConstraintDef`로 정의하고, 대상 Def에 `ConstraintModExtension`으로 부착합니다. 런타임에 RPEF가 Harmony 패치를 통해 자동으로 제약을 검사합니다.

## ConstraintDef 정의

### 단일 제약 (RWMod-NewPaniel)

종족 전용 콘텐츠를 위한 기본 제약:

```xml
<RPEF.ConstraintDef>
  <defName>PNL_PanielRaceOnly</defName>
  <constraints>
    <li Class="RPEF.RaceConstraint">
      <type>Required</type>
      <things>
        <li>PNL_Paniel</li>
      </things>
    </li>
  </constraints>
</RPEF.ConstraintDef>
```

### 복합 제약 (RWMod-Vivi)

여러 Constraint를 조합하여 폰 생성 규칙을 정의:

```xml
<RPEF.ConstraintDef>
  <defName>VV_PawnConstraint</defName>
  <constraints>
    <!-- 허용 헤드 타입 -->
    <li Class="RPEF.HeadTypeConstraint">
      <type>Whitelist</type>
      <headTypes>
        <li>VV_Vivi_A</li>
        <li>VV_Vivi_B</li>
        <li>VV_Vivi_C</li>
        <li>VV_Vivi_D</li>
        <li>VV_Vivi_E</li>
        <li>VV_Vivi_F</li>
      </headTypes>
    </li>
    <!-- 허용 스타일 아이템 -->
    <li Class="RPEF.StyleItemConstraint">
      <type>Whitelist</type>
      <hairTags>
        <li>VV_Vivi</li>
      </hairTags>
      <beards>
        <li>NoBeard</li>
      </beards>
    </li>
    <!-- 허용 제노타입 -->
    <li Class="RPEF.XenotypeConstraint">
      <type>Whitelist</type>
      <xenotypes>
        <li>VV_Vivi</li>
      </xenotypes>
    </li>
    <!-- 차단할 생각들 -->
    <li Class="RPEF.ThoughtConstraint">
      <type>Blacklist</type>
      <thoughts>
        <li>MyDaughterDied</li>
        <li>MyDaughterLost</li>
        <li>PawnWithGoodOpinionDied</li>
        <li>PawnWithGoodOpinionLost</li>
        <!-- ... -->
      </thoughts>
    </li>
  </constraints>
</RPEF.ConstraintDef>
```

### 의류 전용 제약 (RWMod-Vivi)

종족 + 체형 조합 제약:

```xml
<RPEF.ConstraintDef>
  <defName>VV_ApparelConstraint</defName>
  <constraints>
    <li Class="RPEF.RaceConstraint">
      <type>Required</type>
      <things>
        <li>VV_Vivi</li>
      </things>
    </li>
    <li Class="RPEF.BodyTypeConstraint">
      <type>Required</type>
      <bodyTypes>
        <li>Child</li>
        <li>Thin</li>
        <li>Female</li>
      </bodyTypes>
    </li>
  </constraints>
</RPEF.ConstraintDef>
```

### Hediff 차단 제약 (RWMod-Vivi)

특정 종족에서 특정 건강 상태를 차단:

```xml
<RPEF.ConstraintDef>
  <defName>VV_HeartAttackBlockRaceConstraint</defName>
  <constraints>
    <li Class="RPEF.RaceConstraint">
      <type>Required</type>
      <things>
        <li>VV_Vivi</li>
      </things>
    </li>
    <li Class="RPEF.HediffConstraint">
      <type>Blacklist</type>
      <hediffs>
        <li>HeartAttack</li>
      </hediffs>
    </li>
  </constraints>
</RPEF.ConstraintDef>
```

## Def에 Constraint 부착

`ConstraintModExtension`을 사용하여 기존 Def에 제약을 추가합니다.

### 헤어 Def에 종족 제약 (RWMod-NewPaniel)

```xml
<HairDef Abstract="True" Name="PNL_HairBase">
  <styleTags>
    <li>PNL_Paniel</li>
  </styleTags>
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <def>PNL_PanielRaceOnly</def>
    </li>
  </modExtensions>
</HairDef>
```

### 헤드 타입에 종족 제약 (RWMod-NewPaniel)

```xml
<HeadTypeDef Abstract="True" Name="PNL_HeadBase" ParentName="AverageBase">
  <gender>None</gender>
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <def>PNL_PanielRaceOnly</def>
    </li>
  </modExtensions>
</HeadTypeDef>
```

### Hediff에 종족 제약 (RWMod-NewPaniel)

```xml
<HediffDef Abstract="True" Name="PNL_ModuleHediffBase">
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <def>PNL_PanielRaceOnly</def>
    </li>
  </modExtensions>
</HediffDef>
```

### 무기에 종족 제약 (RWMod-Vivi)

```xml
<ThingDef ParentName="BaseWeaponNeolithic">
  <defName>VV_ViviSpear</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <def>VV_RaceConstraint</def>
    </li>
  </modExtensions>
</ThingDef>
```

### 복수 ConstraintDef 참조

```xml
<ThingDef>
  <defName>SomeApparel</defName>
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <defs>
        <li>VV_RaceConstraint</li>
        <li>VV_ApparelConstraint</li>
      </defs>
    </li>
  </modExtensions>
</ThingDef>
```

## 규칙 플래그 (ConstraintRuleFlag)

| 플래그 | 설명 |
|---|---|
| `OnApplyPawn` | Def를 폰에 적용할 때 검사 (예: 의류 착용 시 폰의 종족 확인) |
| `OnAppliedPawn` | 폰이 이미 보유한 것에 대해 새로운 Def 적용 시 검사 (예: 종족 제약이 있는 폰에게 다른 의류 착용 시도) |
| `Exclusive` | `OnApplyPawn + OnAppliedPawn` 양방향 검사 |

기본값은 `OnApplyPawn`입니다.

## 제약 타입 (ConstraintType)

| 타입 | 설명 |
|---|---|
| `NoOp` | 항상 통과 (제약 없음) |
| `Required` / `Whitelist` | 목록에 포함된 경우만 통과 |
| `Conflict` / `Blacklist` | 목록에 포함되지 않은 경우만 통과 |

## Constraint 구현 목록

### RaceConstraint

특정 종족에만 적용되는 제약입니다.

```xml
<!-- RWMod-NewPaniel: Paniel 종족 전용 -->
<li Class="RPEF.RaceConstraint">
  <type>Required</type>
  <things>
    <li>PNL_Paniel</li>
  </things>
</li>
```

### BodyTypeConstraint

특정 체형에 대한 제약입니다.

```xml
<!-- RWMod-Vivi: Child, Thin, Female 체형만 허용 -->
<li Class="RPEF.BodyTypeConstraint">
  <type>Required</type>
  <bodyTypes>
    <li>Child</li>
    <li>Thin</li>
    <li>Female</li>
  </bodyTypes>
</li>
```

### HeadTypeConstraint

특정 헤드 타입에 대한 제약입니다. `randomChosen` 필터링도 지원합니다.

```xml
<!-- RWMod-NewPaniel: 12종의 Paniel 헤드 타입만 허용 -->
<li Class="RPEF.HeadTypeConstraint">
  <type>Whitelist</type>
  <headTypes>
    <li>PNL_Paniel_HeadA</li>
    <li>PNL_Paniel_HeadB</li>
    <li>PNL_Paniel_HeadC</li>
    <!-- ... -->
    <li>PNL_Paniel_HeadL</li>
  </headTypes>
</li>
```

### StyleItemConstraint

헤어, 수염, 타투 등 스타일 아이템에 대한 제약입니다. 태그로도 필터링할 수 있습니다.

```xml
<!-- RWMod-Vivi: VV_Vivi 태그 헤어만 허용, 수염 없음 -->
<li Class="RPEF.StyleItemConstraint">
  <type>Whitelist</type>
  <hairTags>
    <li>VV_Vivi</li>
  </hairTags>
  <beards>
    <li>NoBeard</li>
  </beards>
</li>
```

```xml
<!-- RWMod-NewPaniel: PNL_Paniel 태그 헤어만 허용, 수염/타투 없음 -->
<li Class="RPEF.StyleItemConstraint">
  <type>Whitelist</type>
  <hairTags>
    <li>PNL_Paniel</li>
  </hairTags>
  <beards>
    <li>NoBeard</li>
  </beards>
  <tattooTags>
    <li>NoTattoo</li>
  </tattooTags>
</li>
```

### XenotypeConstraint

특정 제노타입에 대한 제약입니다.

```xml
<!-- RWMod-Vivi: VV_Vivi 제노타입만 허용 -->
<li Class="RPEF.XenotypeConstraint">
  <type>Whitelist</type>
  <xenotypes>
    <li>VV_Vivi</li>
  </xenotypes>
</li>
```

### ThoughtConstraint

특정 생각(Thought)에 대한 제약입니다.

```xml
<!-- RWMod-Vivi: 가족 관련 생각 차단 -->
<li Class="RPEF.ThoughtConstraint">
  <type>Blacklist</type>
  <thoughts>
    <li>MyDaughterDied</li>
    <li>MyDaughterLost</li>
    <li>PawnWithGoodOpinionDied</li>
    <li>PawnWithGoodOpinionLost</li>
  </thoughts>
</li>
```

### HediffConstraint

특정 건강 상태(Hediff)에 대한 제약입니다.

```xml
<!-- RWMod-Vivi: 심장마비 차단 -->
<li Class="RPEF.HediffConstraint">
  <type>Blacklist</type>
  <hediffs>
    <li>HeartAttack</li>
  </hediffs>
</li>
```

### BackstoryConstraint

특정 배경 스토리에 대한 제약입니다. 카테고리로도 지정할 수 있습니다.

```xml
<!-- RWMod-Vivi: VV_Vivi 카테고리 배경만 허용 -->
<li Class="RPEF.BackstoryConstraint">
  <type>Whitelist</type>
  <backstoryCategories>
    <li>VV_Vivi</li>
  </backstoryCategories>
</li>
```

### ApparelConstraint

특정 의류에 대한 제약입니다.

```xml
<li Class="RPEF.ApparelConstraint">
  <rule>OnAppliedPawn</rule>
  <type>Blacklist</type>
  <things>
    <li>Apparel_Jacket</li>
  </things>
</li>
```

### EquipmentConstraint

특정 무기에 대한 제약입니다.

```xml
<li Class="RPEF.EquipmentConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <things>
    <li>VV_ViviSpear</li>
  </things>
</li>
```

### TraitConstraint

특정 특성에 대한 제약입니다.

```xml
<li Class="RPEF.TraitConstraint">
  <type>Blacklist</type>
  <traits>
    <li>Cannibal</li>
  </traits>
</li>
```

### RecipeConstraint

특정 레시피에 대한 제약입니다.

```xml
<li Class="RPEF.RecipeConstraint">
  <type>Blacklist</type>
  <recipes>
    <li>SomeRecipeDef</li>
  </recipes>
</li>
```

## 제약 적용 범위

Constraint 시스템은 다음 상황에서 자동으로 검사됩니다:

- 의류 착용 가능 여부 (`ApparelProperties.PawnCanWear`)
- 장비 장착 가능 여부 (`EquipmentUtility.CanEquip`)
- 헤드 타입 선택 (`Pawn_StoryTracker.TryGetRandomHeadFromSet`)
- 스타일 아이템 선택 (`PawnStyleItemChooser.WantsToUseStyle`)
- 배경 스토리 선택 (`PawnBioAndNameGenerator.FillBackstorySlotShuffled`)
- 특성 부여 (`PawnGenerator.GenerateTraitsFor`, `TraitSet.GainTrait`)
- Hediff 추가 (`Pawn_HealthTracker.AddHediff`)
- 생각 획득 (`MemoryThoughtHandler.TryGainMemory`)
- 레시피/청구서 실행 (`Bill.PawnAllowedToStartAnew`)
- 제노타입 선택 (`PawnGenerator.XenotypesAvailableFor`)
- 폰 생성 UI (`CharacterCardUtility`)
- 의류 쌍 검증 (`PawnApparelGenerator.CanUsePair`)

## failReason

제약 실패 시 표시할 메시지를 지정할 수 있습니다.

```xml
<li Class="RPEF.RaceConstraint">
  <type>Whitelist</type>
  <failReason>이 종족만 착용할 수 있습니다.</failReason>
  <things>
    <li>VV_Vivi</li>
  </things>
</li>
```
