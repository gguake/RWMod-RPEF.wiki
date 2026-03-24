# RenderNode

커스텀 `PawnRenderNode`, `PawnRenderNodeWorker`, `PawnRenderSubWorker` 클래스들입니다. 종족의 렌더링을 세밀하게 제어할 수 있습니다.

## PawnRenderNode 클래스

### PawnRenderNode_BodyOverride

체형별로 바디 텍스처를 오버라이드합니다. 일반/부패/건조 상태 각각에 대해 다른 텍스처를 지정할 수 있습니다.

**PawnRenderNodeProperties**: `RPEF.PawnRenderNodeProperties_BodyOverride`

#### 프로퍼티

| 필드 | 타입 | 기본값 | 설명 |
|---|---|---|---|
| `nakedGraphicPathOverrides` | `List<BodyTextureOverride>` | null | 일반 상태 바디 텍스처 오버라이드 |
| `rottingGraphicPathOverrides` | `List<BodyTextureOverride>` | null | 부패 상태 바디 텍스처 오버라이드 |
| `dessicatedGraphicPathOverrides` | `List<BodyTextureOverride>` | null | 건조 상태 바디 텍스처 오버라이드 |
| `allowsMutantOverride` | `bool` | true | Anomaly 뮤턴트 오버라이드 허용 여부 |
| `allowCreepJoinerOverride` | `bool` | true | Anomaly CreepJoiner 오버라이드 허용 여부 |

#### XML 예시

```xml
<PawnRenderNodeProperties_BodyOverride>
  <nodeClass>RPEF.PawnRenderNode_BodyOverride</nodeClass>
  <nakedGraphicPathOverrides>
    <!-- <BodyTypeDef>텍스처경로</BodyTypeDef> -->
    <Thin>MyRace/Bodies/Thin</Thin>
    <Female>MyRace/Bodies/Female</Female>
  </nakedGraphicPathOverrides>
  <rottingGraphicPathOverrides>
    <Thin>MyRace/Bodies/Thin_Rotting</Thin>
  </rottingGraphicPathOverrides>
</PawnRenderNodeProperties_BodyOverride>
```

### PawnRenderNode_HeadMesh

커스텀 헤드 메시를 렌더링합니다. `PawnRenderNode_Head`를 상속하며, 폰의 색상을 적용한 `Graphic_Multi`를 반환합니다.

```xml
<li>
  <nodeClass>RPEF.PawnRenderNode_HeadMesh</nodeClass>
  <!-- PawnRenderNode_Head의 표준 프로퍼티 사용 -->
</li>
```

### PawnRenderNode_HairConstant

아기/신생아 라이프 스테이지에서도 헤어를 항상 렌더링하는 노드입니다. 바닐라에서는 아기 단계에서 헤어가 표시되지 않지만, 이 노드를 사용하면 모든 단계에서 표시됩니다.

```xml
<li>
  <nodeClass>RPEF.PawnRenderNode_HairConstant</nodeClass>
  <!-- PawnRenderNode_Hair의 표준 프로퍼티 사용 -->
</li>
```

### PawnRenderNode_ApparelBase

의류 렌더링의 레이어 순서를 올바르게 처리하는 의류 렌더 노드입니다. `baseLayerOverride`와 `drawDataOverride`를 지원합니다.

## PawnRenderNodeWorker 클래스

### PawnRenderNodeWorker_CustomHair

`ScaleableHairDef`의 XY 스케일을 적용하는 헤어 렌더링 워커입니다. 폰의 헤어가 `ScaleableHairDef` 타입인 경우 지정된 스케일 팩터를 적용합니다.

```xml
<li>
  <workerClass>RPEF.PawnRenderNodeWorker_CustomHair</workerClass>
  <!-- ... -->
</li>
```

### PawnRenderNodeWorker_ClosedEye

폰이 죽거나, 다운되거나, 잠자는 상태일 때만 렌더링되는 워커입니다. 감은 눈 텍스처 표시용으로 사용합니다.

```xml
<li>
  <workerClass>RPEF.PawnRenderNodeWorker_ClosedEye</workerClass>
  <!-- 폰이 사망/다운/수면 상태일 때만 표시 -->
</li>
```

### PawnRenderNodeWorker_BodyTypeDrawData

체형별로 다른 DrawData(오프셋, 스케일, 회전, 레이어)를 적용하는 워커입니다. 앵커 기반 위치 계산, 바디 사이즈 스케일링, 애니메이션 지원을 포함합니다.

**PawnRenderNodeProperties**: `RPEF.PawnRenderNodeProperties_BodyTypeDrawData`

#### 프로퍼티

| 필드 | 타입 | 설명 |
|---|---|---|
| `bodyTypeDrawData` | `List<BodyTypeDrawData>` | 체형별 DrawData 목록 |

#### XML 예시

```xml
<li>
  <workerClass>RPEF.PawnRenderNodeWorker_BodyTypeDrawData</workerClass>
  <nodeClass><!-- 원하는 노드 클래스 --></nodeClass>
  <propClass>RPEF.PawnRenderNodeProperties_BodyTypeDrawData</propClass>
  <bodyTypeDrawData>
    <!-- <BodyTypeDef>DrawData</BodyTypeDef> -->
    <Thin>
      <dataWest>
        <offset>(0.1, 0, -0.05)</offset>
      </dataWest>
      <dataEast>
        <offset>(-0.1, 0, -0.05)</offset>
      </dataEast>
      <scale>0.9</scale>
    </Thin>
    <Female>
      <scale>0.95</scale>
    </Female>
  </bodyTypeDrawData>
</li>
```

## PawnRenderSubWorker 클래스

### PawnRenderSubWorker_LifeStageBodySizeFactor

라이프 스테이지의 `bodySizeFactor`에 따라 렌더 오프셋을 스케일링합니다. `sqrt(bodySizeFactor)`를 오프셋에 곱합니다.

```xml
<li>
  <subworkerClass>RPEF.PawnRenderSubWorker_LifeStageBodySizeFactor</subworkerClass>
</li>
```

### PawnRenderSubWorker_DrawByDevelopmentStage (추상 클래스)

특정 발달 단계에서만 렌더링하는 서브워커의 베이스 클래스입니다. `DevelopmentalStage` 프로퍼티를 구현하여 대상 단계를 지정해야 합니다.
