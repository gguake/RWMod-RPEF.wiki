# Constraint 시스템

콘텐츠 호환성을 선언적으로 제어하는 규칙 엔진입니다. 특정 종족이 착용할 수 있는 의류, 사용 가능한 특성, 헤드타입 등을 XML로 제한할 수 있습니다.

## 개요

Constraint는 `ConstraintDef`로 정의하고, 대상 Def에 `ConstraintModExtension`으로 부착합니다. 런타임에 RPEF가 Harmony 패치를 통해 자동으로 제약을 검사합니다.

## ConstraintDef 정의

```xml
<RPEF.ConstraintDef>
  <defName>MyRaceConstraints</defName>
  <constraints>
    <li Class="RPEF.RaceConstraint">
      <rule>OnApplyPawn</rule>
      <type>Whitelist</type>
      <things>
        <li>MyRaceDef</li>
      </things>
    </li>
  </constraints>
</RPEF.ConstraintDef>
```

## Def에 Constraint 부착

`ConstraintModExtension`을 사용하여 기존 Def에 제약을 추가합니다.

```xml
<!-- 단일 ConstraintDef 참조 -->
<ThingDef ParentName="ApparelBase">
  <defName>MyRaceOnlyArmor</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <def>MyRaceConstraints</def>
    </li>
  </modExtensions>
</ThingDef>

<!-- 복수 ConstraintDef 참조 -->
<ThingDef>
  <defName>SomeApparel</defName>
  <modExtensions>
    <li Class="RPEF.ConstraintModExtension">
      <defs>
        <li>MyRaceConstraints</li>
        <li>AnotherConstraint</li>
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
<li Class="RPEF.RaceConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <things>
    <li>MyCustomRace</li>
  </things>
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
    <li>MeleeWeapon_Sword</li>
  </things>
</li>
```

### BodyTypeConstraint

특정 체형에 대한 제약입니다.

```xml
<li Class="RPEF.BodyTypeConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <bodyTypes>
    <li>Thin</li>
    <li>Female</li>
  </bodyTypes>
</li>
```

### HeadTypeConstraint

특정 헤드 타입에 대한 제약입니다. `randomChosen` 필터링도 지원합니다.

```xml
<li Class="RPEF.HeadTypeConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <headTypes>
    <li>MyRace_HeadA</li>
    <li>MyRace_HeadB</li>
  </headTypes>
  <!-- 또는 randomChosen 속성으로 필터링 -->
  <!-- <randomChosen>true</randomChosen> -->
</li>
```

### BackstoryConstraint

특정 배경 스토리에 대한 제약입니다. 카테고리로도 지정할 수 있습니다.

```xml
<li Class="RPEF.BackstoryConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <backstories>
    <li>MyRaceChildBackstory</li>
  </backstories>
  <backstoryCategories>
    <li>MyRaceCategory</li>
  </backstoryCategories>
</li>
```

### TraitConstraint

특정 특성에 대한 제약입니다.

```xml
<li Class="RPEF.TraitConstraint">
  <rule>OnApplyPawn</rule>
  <type>Blacklist</type>
  <traits>
    <li>Cannibal</li>
  </traits>
</li>
```

### HediffConstraint

특정 건강 상태(Hediff)에 대한 제약입니다.

```xml
<li Class="RPEF.HediffConstraint">
  <rule>OnApplyPawn</rule>
  <type>Conflict</type>
  <hediffs>
    <li>Flu</li>
  </hediffs>
</li>
```

### ThoughtConstraint

특정 생각(Thought)에 대한 제약입니다.

```xml
<li Class="RPEF.ThoughtConstraint">
  <rule>OnApplyPawn</rule>
  <type>Blacklist</type>
  <thoughts>
    <li>AteRawFood</li>
  </thoughts>
</li>
```

### XenotypeConstraint

특정 제노타입에 대한 제약입니다.

```xml
<li Class="RPEF.XenotypeConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <xenotypes>
    <li>Baseliner</li>
  </xenotypes>
</li>
```

### StyleItemConstraint

헤어, 수염, 타투 등 스타일 아이템에 대한 제약입니다. 태그로도 필터링할 수 있습니다.

```xml
<li Class="RPEF.StyleItemConstraint">
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <hairs>
    <li>MyRace_HairA</li>
  </hairs>
  <hairTags>
    <li>MyRaceHair</li>
  </hairTags>
  <!-- beards, beardTags, tattoos, tattooTags 도 사용 가능 -->
</li>
```

### RecipeConstraint

특정 레시피에 대한 제약입니다.

```xml
<li Class="RPEF.RecipeConstraint">
  <rule>OnApplyPawn</rule>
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
  <rule>OnApplyPawn</rule>
  <type>Whitelist</type>
  <failReason>이 종족만 착용할 수 있습니다.</failReason>
  <things>
    <li>MyCustomRace</li>
  </things>
</li>
```
