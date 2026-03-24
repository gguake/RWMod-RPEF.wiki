# 기타 유틸리티

## ScaleableHairDef

XY 스케일을 지원하는 커스텀 `HairDef`입니다. 바닐라 `HairDef`를 상속하며, 헤어 렌더링 시 `PawnRenderNodeWorker_CustomHair`에 의해 스케일이 적용됩니다.

### 필드

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `scale` | `Vector2` | (1, 1) | 헤어의 X, Y 스케일 팩터 |

### 사용 예시 (RWMod-Vivi)

```xml
<HairDef ParentName="ViviHairBase" Class="RPEF.ScaleableHairDef">
  <defName>VV_HairH</defName>
  <label>vivi hairH</label>
  <texPath>Things/Pawn/Vivi/Hairs/HairH</texPath>
  <scale>(1.333333, 1.333333)</scale>
</HairDef>
```

이 Def를 사용하려면 렌더 트리에서 `PawnRenderNodeWorker_CustomHair` 워커를 사용해야 합니다:

```xml
<li>
  <nodeClass>RPEF.PawnRenderNode_HairConstant</nodeClass>
  <workerClass>RPEF.PawnRenderNodeWorker_CustomHair</workerClass>
  <!-- ... -->
</li>
```

## CompTrailRenderer

폰이나 사물에 트레일(궤적) 이펙트를 추가하는 `ThingComp`입니다. 이동 경로에 따라 시각적 궤적을 렌더링합니다.

### CompProperties 필드

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `texPath` | `string` | 필수 | 트레일 텍스처 경로 |
| `shader` | `ShaderTypeDef` | 필수 | 셰이더 타입 |
| `color` | `Color` | white | 트레일 색상 |
| `widthCurve` | `SimpleCurve` | 1.0→1.0 | 트레일 너비 커브 |
| `lineTextureMode` | `LineTextureMode` | Stretch | 텍스처 모드 |
| `additionalOffset` | `Vector3` | (0,0,0) | 위치 추가 오프셋 |
| `maxTrailPoint` | `int` | 10 | 최대 트레일 포인트 수 |
| `refreshIntervalTicks` | `int` | 30 | 업데이트 간격 (틱) |

### 사용 예시

RWMod-Vivi에서는 투사체(Needle)에 C# 코드를 통해 사용됩니다:

```xml
<ThingDef>
  <defName>VV_NeedleProjectile</defName>
  <tickerType>Normal</tickerType> <!-- tickerType이 Normal이어야 합니다 -->
  <!-- ... -->
  <comps>
    <li Class="RPEF.CompProperties_TrailRenderer">
      <texPath>Effects/Trail</texPath>
      <shader>Cutout</shader>
      <color>(0.5, 0.8, 1.0, 0.7)</color>
      <widthCurve>
        <points>
          <li>(0.0, 0.5)</li>
          <li>(1.0, 0.0)</li>
        </points>
      </widthCurve>
      <maxTrailPoint>15</maxTrailPoint>
      <refreshIntervalTicks>20</refreshIntervalTicks>
    </li>
  </comps>
</ThingDef>
```

### 주의사항

- `tickerType`이 `Normal`이어야 정상 작동합니다
- 내부적으로 `LineRendererManager`의 싱글톤 `LineRenderer`를 사용하여 메시를 생성합니다

## ThinkNode_ConditionalRace

특정 종족에서만 실행되는 조건부 ThinkNode입니다. AI 행동 트리에서 종족별 분기를 만들 때 사용합니다.

### 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `races` | `List<ThingDef>` | 허용된 종족 목록 |

### 사용 예시 (RWMod-Vivi)

Vivi 종족만 실행하는 AI 행동 (알 낳기, 에버플라워 텔레포트):

```xml
<!-- ThinkTree 패치로 기존 ThinkTree에 삽입 -->
<li Class="RPEF.ThinkNode_ConditionalRace">
  <priority>10</priority>
  <races>
    <li>VV_Vivi</li>
  </races>
  <subNodes>
    <li Class="VVRace.JobGiver_LayViviEgg" />
    <li Class="VVRace.JobGiver_TryTeleportEverflower" />
  </subNodes>
</li>
```

폰의 `def`가 `races` 목록에 포함되어 있으면 `Satisfied()`가 `true`를 반환하고, 그렇지 않으면 `false`를 반환하여 하위 노드가 실행되지 않습니다.
