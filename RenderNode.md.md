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

XML 형식은 `<BodyTypeDef>텍스처경로</BodyTypeDef>`입니다.

#### 사용 예시 (RWMod-Vivi)

```xml
<li Class="RPEF.PawnRenderNodeProperties_BodyOverride">
  <debugLabel>Body</debugLabel>
  <nodeClass>RPEF.PawnRenderNode_BodyOverride</nodeClass>
  <workerClass>PawnRenderNodeWorker_Body</workerClass>
  <tagDef>Body</tagDef>
  <skipFlag>Body</skipFlag>
  <colorType>Skin</colorType>
  <useRottenColor>true</useRottenColor>
  <useSkinShader>true</useSkinShader>

  <nakedGraphicPathOverrides>
    <Thin>Things/Pawn/Vivi/Body/Naked_Thin</Thin>
    <Female>Things/Pawn/Vivi/Body/Naked_Female</Female>
    <Baby>Things/Pawn/Vivi/Body/Naked_Baby</Baby>
    <Child>Things/Pawn/Vivi/Body/Naked_Child</Child>
  </nakedGraphicPathOverrides>
</li>
```

#### 사용 예시 (RWMod-NewPaniel)

```xml
<li Class="RPEF.PawnRenderNodeProperties_BodyOverride">
  <debugLabel>Body</debugLabel>
  <nodeClass>RPEF.PawnRenderNode_BodyOverride</nodeClass>
  <workerClass>PawnRenderNodeWorker_Body</workerClass>
  <tagDef>Body</tagDef>
  <skipFlag>Body</skipFlag>
  <colorType>Skin</colorType>
  <useRottenColor>true</useRottenColor>
  <useSkinShader>true</useSkinShader>

  <nakedGraphicPathOverrides>
    <Female>Paniel/Body/Naked_Female</Female>
  </nakedGraphicPathOverrides>
</li>
```

### PawnRenderNode_HeadMesh

커스텀 헤드 메시를 렌더링합니다. `PawnRenderNode_Head`를 상속하며, 폰의 색상을 적용한 `Graphic_Multi`를 반환합니다.

#### 사용 예시 (RWMod-NewPaniel)

수면 시 감은 눈 오버레이 렌더링 (`PawnRenderNodeWorker_ClosedEye`와 함께 사용):

```xml
<li>
  <debugLabel>SleepFace</debugLabel>
  <nodeClass>RPEF.PawnRenderNode_HeadMesh</nodeClass>
  <workerClass>RPEF.PawnRenderNodeWorker_ClosedEye</workerClass>
  <texPath>Paniel/Heads/PNSleep/PNSleep</texPath>
  <colorType>Skin</colorType>
  <parentTagDef>Head</parentTagDef>
  <baseLayer>70</baseLayer>
  <drawData>
    <defaultData>
      <layer>0.3</layer>
    </defaultData>
  </drawData>
</li>
```

### PawnRenderNode_HairConstant

아기/신생아 라이프 스테이지에서도 헤어를 항상 렌더링하는 노드입니다. 바닐라에서는 아기 단계에서 헤어가 표시되지 않지만, 이 노드를 사용하면 모든 단계에서 표시됩니다.

#### 사용 예시 (RWMod-Vivi)

`PawnRenderNodeWorker_CustomHair`와 함께 사용하여 `ScaleableHairDef`의 스케일도 적용:

```xml
<li>
  <debugLabel>Hair</debugLabel>
  <nodeClass>RPEF.PawnRenderNode_HairConstant</nodeClass>
  <workerClass>RPEF.PawnRenderNodeWorker_CustomHair</workerClass>
  <rotDrawMode>Fresh, Rotting</rotDrawMode>
  <colorType>Hair</colorType>
  <baseLayer>62</baseLayer>
</li>
```

### PawnRenderNode_ApparelBase

의류 렌더링의 레이어 순서를 올바르게 처리하는 의류 렌더 노드입니다. `baseLayerOverride`와 `drawDataOverride`를 지원합니다.

## PawnRenderNodeWorker 클래스

### PawnRenderNodeWorker_CustomHair

`ScaleableHairDef`의 XY 스케일을 적용하는 헤어 렌더링 워커입니다. 폰의 헤어가 `ScaleableHairDef` 타입인 경우 지정된 스케일 팩터를 적용합니다. 위의 `PawnRenderNode_HairConstant` 예시를 참고하세요.

### PawnRenderNodeWorker_ClosedEye

폰이 죽거나, 다운되거나, 잠자는 상태일 때만 렌더링되는 워커입니다. 감은 눈 텍스처 표시용으로 사용합니다. 위의 `PawnRenderNode_HeadMesh` 예시를 참고하세요.

### PawnRenderNodeWorker_BodyTypeDrawData

체형별로 다른 DrawData(오프셋, 스케일, 회전, 레이어)를 적용하는 워커입니다. 앵커 기반 위치 계산, 바디 사이즈 스케일링, 애니메이션 지원을 포함합니다.

**PawnRenderNodeProperties**: `RPEF.PawnRenderNodeProperties_BodyTypeDrawData`

#### 프로퍼티

| 필드 | 타입 | 설명 |
|---|---|---|
| `bodyTypeDrawData` | `List<BodyTypeDrawData>` | 체형별 DrawData 목록 |

XML 형식은 `<BodyTypeDef>DrawData</BodyTypeDef>`입니다.

#### 사용 예시 (RWMod-Vivi)

헤드 위치를 체형별로 조정하며, `PawnRenderSubWorker_LifeStageBodySizeFactor`와 함께 사용:

```xml
<li Class="RPEF.PawnRenderNodeProperties_BodyTypeDrawData">
  <debugLabel>HeadBase</debugLabel>
  <workerClass>RPEF.PawnRenderNodeWorker_BodyTypeDrawData</workerClass>
  <subworkerClasses>
    <li>RPEF.PawnRenderSubWorker_LifeStageBodySizeFactor</li>
  </subworkerClasses>
  <bodyTypeDrawData>
    <Baby>
      <scaleOffsetByBodySize>true</scaleOffsetByBodySize>
      <defaultData>
        <offset>(0, 0, 0.04)</offset>
      </defaultData>
      <dataEast>
        <offset>(-0.05, 0, 0.04)</offset>
      </dataEast>
      <dataNorth>
        <offset>(0, 0.017308, 0.04)</offset>
      </dataNorth>
      <scale>0.75</scale>
    </Baby>
    <Child>
      <scaleOffsetByBodySize>true</scaleOffsetByBodySize>
      <defaultData>
        <offset>(0, 0, 0.04)</offset>
      </defaultData>
      <dataEast>
        <offset>(-0.03, 0, 0.04)</offset>
      </dataEast>
      <dataNorth>
        <offset>(0, 0.017308, 0.04)</offset>
      </dataNorth>
      <scale>0.75</scale>
    </Child>
    <Thin>
      <defaultData>
        <offset>(0, 0, 0.001)</offset>
      </defaultData>
      <dataNorth>
        <offset>(0, 0.017308, 0.001)</offset>
      </dataNorth>
    </Thin>
    <Female>
      <defaultData>
        <offset>(0, 0, 0.001)</offset>
      </defaultData>
      <dataNorth>
        <offset>(0, 0.017308, 0.001)</offset>
      </dataNorth>
    </Female>
  </bodyTypeDrawData>
  <useGraphic>false</useGraphic>
  <useBodyPartAnchor>false</useBodyPartAnchor>
  <tagDef>Head</tagDef>
  <parentTagDef>Body</parentTagDef>
  <drawData>
    <dataNorth>
      <offset>(0, 0.017308, 0.001)</offset>
    </dataNorth>
    <defaultData>
      <offset>(0, 0, 0.001)</offset>
    </defaultData>
  </drawData>
</li>
```

## PawnRenderSubWorker 클래스

### PawnRenderSubWorker_LifeStageBodySizeFactor

라이프 스테이지의 `bodySizeFactor`에 따라 렌더 오프셋을 스케일링합니다. `sqrt(bodySizeFactor)`를 오프셋에 곱합니다.

위의 `PawnRenderNodeWorker_BodyTypeDrawData` 예시처럼 `subworkerClasses`에 추가하여 사용합니다:

```xml
<subworkerClasses>
  <li>RPEF.PawnRenderSubWorker_LifeStageBodySizeFactor</li>
</subworkerClasses>
```

### PawnRenderSubWorker_DrawByDevelopmentStage (추상 클래스)

특정 발달 단계에서만 렌더링하는 서브워커의 베이스 클래스입니다. `DevelopmentalStage` 프로퍼티를 구현하여 대상 단계를 지정해야 합니다.
