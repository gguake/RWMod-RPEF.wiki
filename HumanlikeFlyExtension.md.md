# HumanlikeFlyExtension

종족별 비행 애니메이션을 정의하는 `DefModExtension`입니다. 라이프 스테이지별로 다른 비행 애니메이션을 지정할 수 있으며, 비행에 필요한 신체 부위 요구 조건을 설정할 수 있습니다.

## XML 사용법

`ThingDef` (종족 정의)에 부착합니다.

```xml
<ThingDef ParentName="BasePawn">
  <defName>MyFlyingRace</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.HumanlikeFlyExtension">
      <!-- 아래 필드들을 필요에 따라 사용 -->
    </li>
  </modExtensions>
</ThingDef>
```

## 필드 목록

### animationData — 라이프 스테이지별 비행 애니메이션

각 라이프 스테이지에 대해 4방향 비행 애니메이션을 지정합니다. 노드명이 `LifeStageDef`의 `defName`이 됩니다.

```xml
<!-- RWMod-Vivi: 라이프 스테이지별 비행 애니메이션 -->
<animationData>
  <HumanlikePreTeenager>
    <animationNorth>VV_ViviFlyNorth</animationNorth>
    <animationSouth>VV_ViviFlySouth</animationSouth>
    <animationEast>VV_ViviFlyEast</animationEast>
    <animationWest>VV_ViviFlyWest</animationWest>
  </HumanlikePreTeenager>
  <HumanlikeTeenager>
    <animationNorth>VV_ViviFlyNorth</animationNorth>
    <animationSouth>VV_ViviFlySouth</animationSouth>
    <animationEast>VV_ViviFlyEast</animationEast>
    <animationWest>VV_ViviFlyWest</animationWest>
  </HumanlikeTeenager>
  <HumanlikeAdult>
    <animationNorth>VV_ViviFlyNorth</animationNorth>
    <animationSouth>VV_ViviFlySouth</animationSouth>
    <animationEast>VV_ViviFlyEast</animationEast>
    <animationWest>VV_ViviFlyWest</animationWest>
  </HumanlikeAdult>
</animationData>
```

해당 라이프 스테이지에 `animationData`가 없으면 그 단계에서는 비행이 비활성화됩니다.

### requireBodyParts — 비행 필수 신체 부위

비행에 필요한 신체 부위를 지정합니다. 목록에 있는 신체 부위가 하나라도 없으면 비행 불가입니다.

```xml
<!-- RWMod-Vivi: 양쪽 날개가 모두 있어야 비행 가능 -->
<requireBodyParts>
  <li>left wing</li>
  <li>right wing</li>
</requireBodyParts>
```

### alwaysFlyIfDrafted — 징집 시 자동 비행

`true`로 설정하면 폰이 징집(drafted) 상태일 때 자동으로 비행 상태가 됩니다.

```xml
<!-- RWMod-Vivi: 징집 시 자동 비행 -->
<alwaysFlyIfDrafted>true</alwaysFlyIfDrafted>
```

## 비행 가능 조건 (CheckCanEverFly)

다음 조건을 모두 만족해야 비행이 가능합니다:

1. 현재 라이프 스테이지에 해당하는 `animationData`가 존재
2. `requireBodyParts`에 지정된 모든 신체 부위가 존재 (결손되지 않음)

## 전체 예시 (RWMod-Vivi)

```xml
<ThingDef ParentName="BasePawn">
  <defName>VV_Vivi</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.HumanlikeFlyExtension">
      <animationData>
        <HumanlikePreTeenager>
          <animationNorth>VV_ViviFlyNorth</animationNorth>
          <animationSouth>VV_ViviFlySouth</animationSouth>
          <animationEast>VV_ViviFlyEast</animationEast>
          <animationWest>VV_ViviFlyWest</animationWest>
        </HumanlikePreTeenager>
        <HumanlikePreTeenager_Vivi>
          <animationNorth>VV_ViviFlyNorth</animationNorth>
          <animationSouth>VV_ViviFlySouth</animationSouth>
          <animationEast>VV_ViviFlyEast</animationEast>
          <animationWest>VV_ViviFlyWest</animationWest>
        </HumanlikePreTeenager_Vivi>
        <HumanlikeTeenager>
          <animationNorth>VV_ViviFlyNorth</animationNorth>
          <animationSouth>VV_ViviFlySouth</animationSouth>
          <animationEast>VV_ViviFlyEast</animationEast>
          <animationWest>VV_ViviFlyWest</animationWest>
        </HumanlikeTeenager>
        <HumanlikeTeenager_Vivi>
          <animationNorth>VV_ViviFlyNorth</animationNorth>
          <animationSouth>VV_ViviFlySouth</animationSouth>
          <animationEast>VV_ViviFlyEast</animationEast>
          <animationWest>VV_ViviFlyWest</animationWest>
        </HumanlikeTeenager_Vivi>
        <HumanlikeAdult>
          <animationNorth>VV_ViviFlyNorth</animationNorth>
          <animationSouth>VV_ViviFlySouth</animationSouth>
          <animationEast>VV_ViviFlyEast</animationEast>
          <animationWest>VV_ViviFlyWest</animationWest>
        </HumanlikeAdult>
        <HumanlikeAdult_Vivi>
          <animationNorth>VV_ViviFlyNorth</animationNorth>
          <animationSouth>VV_ViviFlySouth</animationSouth>
          <animationEast>VV_ViviFlyEast</animationEast>
          <animationWest>VV_ViviFlyWest</animationWest>
        </HumanlikeAdult_Vivi>
      </animationData>

      <requireBodyParts>
        <li>left wing</li>
        <li>right wing</li>
      </requireBodyParts>

      <alwaysFlyIfDrafted>true</alwaysFlyIfDrafted>
    </li>
  </modExtensions>
</ThingDef>
```
