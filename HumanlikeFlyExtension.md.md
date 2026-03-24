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

각 라이프 스테이지에 대해 4방향 비행 애니메이션을 지정합니다.

```xml
<animationData>
  <li>
    <lifeStage>HumanlikeAdult</lifeStage>
    <animationSouth>MyRace_FlySouth</animationSouth>
    <animationNorth>MyRace_FlyNorth</animationNorth>
    <animationEast>MyRace_FlyEast</animationEast>
    <animationWest>MyRace_FlyWest</animationWest>
  </li>
  <li>
    <lifeStage>HumanlikeChild</lifeStage>
    <animationSouth>MyRace_Child_FlySouth</animationSouth>
    <animationNorth>MyRace_Child_FlyNorth</animationNorth>
    <animationEast>MyRace_Child_FlyEast</animationEast>
    <animationWest>MyRace_Child_FlyWest</animationWest>
  </li>
</animationData>
```

해당 라이프 스테이지에 `animationData`가 없으면 비행이 비활성화됩니다.

### requireBodyParts — 비행 필수 신체 부위

비행에 필요한 신체 부위를 지정합니다. 목록에 있는 신체 부위가 하나라도 없으면 비행 불가입니다.

```xml
<requireBodyParts>
  <li>Wing</li>
</requireBodyParts>
```

### alwaysFlyIfDrafted — 징집 시 자동 비행

`true`로 설정하면 폰이 징집(drafted) 상태일 때 자동으로 비행 상태가 됩니다.

```xml
<alwaysFlyIfDrafted>true</alwaysFlyIfDrafted>
```

## 비행 가능 조건 (CheckCanEverFly)

다음 조건을 모두 만족해야 비행이 가능합니다:

1. 현재 라이프 스테이지에 해당하는 `animationData`가 존재
2. `requireBodyParts`에 지정된 모든 신체 부위가 존재 (결손되지 않음)

## 전체 예시

```xml
<ThingDef ParentName="BasePawn">
  <defName>Alien_Fairy</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.HumanlikeFlyExtension">
      <animationData>
        <li>
          <lifeStage>HumanlikeAdult</lifeStage>
          <animationSouth>Fairy_FlySouth</animationSouth>
          <animationNorth>Fairy_FlyNorth</animationNorth>
          <animationEast>Fairy_FlyEast</animationEast>
          <animationWest>Fairy_FlyWest</animationWest>
        </li>
      </animationData>
      <requireBodyParts>
        <li>Wing</li>
      </requireBodyParts>
      <alwaysFlyIfDrafted>true</alwaysFlyIfDrafted>
    </li>
  </modExtensions>
</ThingDef>
```
