# Hooks

XML로 기존 Def의 동작을 변경하는 `DefModExtension` 훅들입니다. 각 훅은 특정 Def 타입에 부착하여 사용합니다.

## ApparelGraphicHook

**대상**: `ThingDef` (의류)

의류의 체형별 그래픽을 다른 체형의 그래픽으로 리매핑합니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `defaultBodyTypeGraphicOverride` | `BodyTypeDef` | 기본 체형 그래픽 오버라이드 (매칭되는 특정 오버라이드가 없을 때 사용) |
| `bodyTypeGraphicOverride` | `List<BodyTypeGraphicOverride>` | 체형별 그래픽 리매핑 목록 |

### 사용 예시

```xml
<ThingDef ParentName="ApparelBase">
  <defName>MyRaceArmor</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.ApparelGraphicHook">
      <!-- Thin 체형의 그래픽을 Female 체형 그래픽으로 대체 -->
      <bodyTypeGraphicOverride>
        <li>
          <from>Thin</from>
          <to>Female</to>
        </li>
        <li>
          <from>Hulk</from>
          <to>Male</to>
        </li>
      </bodyTypeGraphicOverride>
      <!-- 위 목록에 없는 체형은 모두 Female 그래픽 사용 -->
      <defaultBodyTypeGraphicOverride>Female</defaultBodyTypeGraphicOverride>
    </li>
  </modExtensions>
</ThingDef>
```

## RecipeBillHook

**대상**: `RecipeDef`

레시피에서 생성하는 Bill의 타입을 커스텀 타입으로 오버라이드합니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `billOverrideType` | `Type` | `Bill`을 상속하는 커스텀 Bill 클래스 타입 |

### 사용 예시

```xml
<RecipeDef>
  <defName>MyCustomRecipe</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.RecipeBillHook">
      <billOverrideType>MyMod.CustomBill</billOverrideType>
    </li>
  </modExtensions>
</RecipeDef>
```

## PawnGeneratorRaceHook

**대상**: `ThingDef` (종족 정의)

폰 생성 시 체형, 유전자, 관계 확률, 성인 나이 등을 커스터마이징합니다.

### 필드

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `fixedMaleBodyType` | `BodyTypeDef` | null | 남성 폰의 체형 고정 |
| `fixedFemaleBodyType` | `BodyTypeDef` | null | 여성 폰의 체형 고정 |
| `minAgeForAdulthood` | `float` | -1 | 성인 판정 최소 나이 (-1이면 바닐라 기본값 사용) |
| `forcedXenotype` | `XenotypeDef` | null | 강제 제노타입 지정 |
| `melaninGeneOverrides` | `List<GeneOverrideData>` | null | 멜라닌 유전자 가중치 오버라이드 |
| `hairColorGeneOverrides` | `List<GeneOverrideData>` | null | 머리 색상 유전자 가중치 오버라이드 |
| `relationChanceMultiplier` | `List<RelationChanceMultiplierData>` | null | 관계 발생 확률 배율 |

### 사용 예시

```xml
<ThingDef ParentName="BasePawn">
  <defName>MyCustomRace</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.PawnGeneratorRaceHook">
      <fixedFemaleBodyType>Thin</fixedFemaleBodyType>
      <fixedMaleBodyType>Thin</fixedMaleBodyType>
      <minAgeForAdulthood>15</minAgeForAdulthood>
      <forcedXenotype>Baseliner</forcedXenotype>

      <!-- 멜라닌 유전자 가중치: <GeneDef>weight</GeneDef> -->
      <melaninGeneOverrides>
        <Skin_MelaninLevel1>5</Skin_MelaninLevel1>
        <Skin_MelaninLevel2>3</Skin_MelaninLevel2>
      </melaninGeneOverrides>

      <!-- 머리 색상 유전자 가중치 -->
      <hairColorGeneOverrides>
        <HairColor_Ginger>10</HairColor_Ginger>
        <HairColor_DarkBrown>5</HairColor_DarkBrown>
      </hairColorGeneOverrides>

      <!-- 관계 확률 배율: <PawnRelationDef>multiplier</PawnRelationDef> -->
      <relationChanceMultiplier>
        <Parent>0.5</Parent>
        <Sibling>0.5</Sibling>
        <Lover>1.5</Lover>
      </relationChanceMultiplier>
    </li>
  </modExtensions>
</ThingDef>
```

## PawnGeneratorKindHook

**대상**: `PawnKindDef`

폰 생성 시 `PawnKindDef`를 다른 것으로 대체합니다. 가중치 기반으로 여러 대체 후보를 지정할 수 있습니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `replaceHooks` | `List<PawnKindReplaceHook>` | 대체 PawnKindDef 목록과 가중치 |

### 사용 예시

```xml
<PawnKindDef>
  <defName>MyRace_Villager</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.PawnGeneratorKindHook">
      <!-- <대체PawnKindDef>가중치</대체PawnKindDef> -->
      <replaceHooks>
        <MyRace_Warrior>3</MyRace_Warrior>
        <MyRace_Mage>1</MyRace_Mage>
      </replaceHooks>
    </li>
  </modExtensions>
</PawnKindDef>
```

## FactionSettlementHook

**대상**: `FactionDef`

해당 팩션의 정착지에서 사용할 맵 생성기를 지정합니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `mapGeneratorDef` | `MapGeneratorDef` | 커스텀 맵 생성기 |

### 사용 예시

```xml
<FactionDef>
  <defName>MyRace_Faction</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.FactionSettlementHook">
      <mapGeneratorDef>MyCustomMapGenerator</mapGeneratorDef>
    </li>
  </modExtensions>
</FactionDef>
```

## FactionContinuePawnKindHook

**대상**: `FactionDef`

방랑자 선택 대화창에서 팩션 멤버의 `PawnKindDef`를 오버라이드합니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `continueMemberKindOverride` | `PawnKindDef` | 오버라이드할 PawnKindDef |

### 사용 예시

```xml
<FactionDef>
  <defName>MyRace_PlayerFaction</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.FactionContinuePawnKindHook">
      <continueMemberKindOverride>MyRace_Colonist</continueMemberKindOverride>
    </li>
  </modExtensions>
</FactionDef>
```
