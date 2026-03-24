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

### 사용 예시 (RWMod-Vivi)

Vivi 종족은 Female/Thin 체형만 사용하므로, 모든 의류 그래픽을 해당 체형으로 리매핑합니다:

```xml
<!-- Female 체형 의류 베이스 -->
<ThingDef Abstract="True" Name="VV_FemaleApparelBase" ParentName="ApparelBase">
  <modExtensions>
    <li Class="RPEF.ApparelGraphicHook">
      <defaultBodyTypeGraphicOverride>Female</defaultBodyTypeGraphicOverride>
    </li>
    <li Class="RPEF.ConstraintModExtension">
      <def>VV_FemaleApparelConstraint</def>
    </li>
  </modExtensions>
</ThingDef>

<!-- Thin 체형 의류 베이스 -->
<ThingDef Abstract="True" Name="VV_ThinApparelBase" ParentName="ApparelBase">
  <modExtensions>
    <li Class="RPEF.ApparelGraphicHook">
      <defaultBodyTypeGraphicOverride>Thin</defaultBodyTypeGraphicOverride>
    </li>
    <li Class="RPEF.ConstraintModExtension">
      <def>VV_ThinApparelConstraint</def>
    </li>
  </modExtensions>
</ThingDef>
```

특정 체형 간 리매핑이 필요한 경우:

```xml
<li Class="RPEF.ApparelGraphicHook">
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
  <defaultBodyTypeGraphicOverride>Female</defaultBodyTypeGraphicOverride>
</li>
```

## RecipeBillHook

**대상**: `RecipeDef`

레시피에서 생성하는 Bill의 타입을 커스텀 타입으로 오버라이드합니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `billOverrideType` | `Type` | `Bill`을 상속하는 커스텀 Bill 클래스 타입 |

### 사용 예시 (RWMod-Vivi)

비비크림 제작 레시피에서 음식 소모가 있는 커스텀 Bill 사용:

```xml
<RecipeDef>
  <defName>VV_MakeVivicream</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.RecipeBillHook">
      <billOverrideType>VVRace.Bill_ProductionWithFoodDrain</billOverrideType>
    </li>
    <li Class="RPEF.ConstraintModExtension">
      <def>VV_RaceConstraint</def>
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

### 사용 예시 (RWMod-Vivi)

```xml
<li Class="RPEF.PawnGeneratorRaceHook">
  <!-- 모든 관계 비활성화 -->
  <relationChanceMultiplier>
    <Spouse>0</Spouse>
    <Fiance>0</Fiance>
    <ExSpouse>0</ExSpouse>
    <Lover>0</Lover>
    <ExLover>0</ExLover>
    <Parent>0</Parent>
    <Child>0</Child>
    <Sibling>0</Sibling>
    <HalfSibling>0</HalfSibling>
  </relationChanceMultiplier>

  <!-- 체형 고정 -->
  <fixedFemaleBodyType>Thin</fixedFemaleBodyType>

  <!-- 16세부터 성인 -->
  <minAgeForAdulthood>16</minAgeForAdulthood>

  <!-- 멜라닌 유전자: <GeneDef>가중치</GeneDef> -->
  <melaninGeneOverrides>
    <VV_Skin_Melanin>100</VV_Skin_Melanin>
  </melaninGeneOverrides>

  <!-- 머리 색상 유전자 가중치 분배 -->
  <hairColorGeneOverrides>
    <Hair_InkBlack>5</Hair_InkBlack>
    <Hair_Gray>5</Hair_Gray>
    <Hair_DarkBlack>5</Hair_DarkBlack>
    <Hair_DarkReddish>10</Hair_DarkReddish>
    <Hair_DarkSaturatedReddish>10</Hair_DarkSaturatedReddish>
    <Hair_DarkBrown>10</Hair_DarkBrown>
    <Hair_ReddishBrown>10</Hair_ReddishBrown>
    <Hair_SandyBlonde>5</Hair_SandyBlonde>
    <Hair_Blonde>5</Hair_Blonde>
  </hairColorGeneOverrides>

  <!-- 강제 제노타입 -->
  <forcedXenotype>VV_Vivi</forcedXenotype>
</li>
```

### 사용 예시 (RWMod-NewPaniel)

```xml
<li Class="RPEF.PawnGeneratorRaceHook">
  <relationChanceMultiplier>
    <Spouse>0</Spouse>
    <Fiance>0</Fiance>
    <ExSpouse>0</ExSpouse>
    <Lover>0</Lover>
    <ExLover>0</ExLover>
    <Parent>0</Parent>
    <Child>0</Child>
    <Sibling>0</Sibling>
    <HalfSibling>0</HalfSibling>
  </relationChanceMultiplier>

  <fixedFemaleBodyType>Female</fixedFemaleBodyType>

  <forcedXenotype MayRequire="Ludeon.RimWorld.Biotech">Baseliner</forcedXenotype>

  <melaninGeneOverrides>
    <Skin_MelaninLevel1>100</Skin_MelaninLevel1>
  </melaninGeneOverrides>

  <hairColorGeneOverrides>
    <Hair_InkBlack>5</Hair_InkBlack>
    <Hair_DarkBrown>10</Hair_DarkBrown>
    <Hair_SandyBlonde>10</Hair_SandyBlonde>
    <Hair_Blonde>5</Hair_Blonde>
  </hairColorGeneOverrides>
</li>
```

## PawnGeneratorKindHook

**대상**: `PawnKindDef`

폰 생성 시 `PawnKindDef`를 다른 것으로 대체합니다. 가중치 기반으로 여러 대체 후보를 지정할 수 있습니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `replaceHooks` | `List<PawnKindReplaceHook>` | 대체 PawnKindDef 목록과 가중치 |

### 사용 예시 (RWMod-Vivi)

```xml
<!-- VV_ViviTribesman 생성 시 확률적으로 다른 PawnKind로 대체 -->
<PawnKindDef>
  <defName>VV_ViviTribesman</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.PawnGeneratorKindHook">
      <!-- <대체PawnKindDef>가중치</대체PawnKindDef> -->
      <replaceHooks>
        <Refugee MayRequire="Ludeon.RimWorld.Royalty">700</Refugee>
        <Slave>700</Slave>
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

### 사용 예시 (RWMod-Vivi)

```xml
<FactionDef>
  <defName>VV_ViviFederation</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.FactionSettlementHook">
      <mapGeneratorDef>VV_Base_ViviFaction</mapGeneratorDef>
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

### 사용 예시 (RWMod-Vivi)

```xml
<FactionDef>
  <defName>VV_PlayerExiledVivi</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.FactionContinuePawnKindHook">
      <continueMemberKindOverride>VV_PlayerRefugeeVivi</continueMemberKindOverride>
    </li>
  </modExtensions>
</FactionDef>
```
