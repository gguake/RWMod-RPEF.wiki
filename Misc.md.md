# 기타 유틸리티

## ScaleableHairDef

XY 스케일을 지원하는 커스텀 `HairDef`입니다. 바닐라 `HairDef`를 상속하며, 헤어 렌더링 시 `PawnRenderNodeWorker_CustomHair`에 의해 스케일이 적용됩니다.

### 필드

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `scale` | `Vector2` | (1, 1) | 헤어의 X, Y 스케일 팩터 |

### XML 예시

```xml
<RPEF.ScaleableHairDef>
  <defName>MyRace_LongHair</defName>
  <label>long hair</label>
  <texPath>MyRace/Hair/LongHair</texPath>
  <styleTags>
    <li>MyRaceHair</li>
  </styleTags>
  <scale>(1.2, 1.5)</scale>
</RPEF.ScaleableHairDef>
```

이 Def를 사용하려면 렌더 트리에서 `PawnRenderNodeWorker_CustomHair` 워커를 사용해야 합니다.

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

### XML 예시

```xml
<ThingDef>
  <defName>MyTrailedThing</defName>
  <tickerType>Normal</tickerType> <!-- tickerType이 Normal이어야 합니다 -->
  <!-- ... -->
  <comps>
    <li Class="RPEF.CompProperties_TrailRenderer">
      <texPath>MyRace/Effects/Trail</texPath>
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

### XML 예시

```xml
<ThinkNode_ConditionalRace>
  <races>
    <li>MyCustomRace</li>
  </races>
  <subNodes>
    <!-- 이 종족일 때만 실행되는 ThinkNode들 -->
    <li Class="ThinkNode_Priority">
      <!-- ... -->
    </li>
  </subNodes>
</ThinkNode_ConditionalRace>
```

폰의 `def`가 `races` 목록에 포함되어 있으면 `Satisfied()`가 `true`를 반환하고, 그렇지 않으면 `false`를 반환하여 하위 노드가 실행되지 않습니다.
