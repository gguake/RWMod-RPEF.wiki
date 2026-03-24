# RaceExtension

종족 레벨의 커스터마이징을 제공하는 `DefModExtension`입니다. `ThingDef` (종족 정의)에 부착하여 사용합니다.

## XML 사용법

```xml
<ThingDef ParentName="BasePawn">
  <defName>MyCustomRace</defName>
  <!-- ... -->
  <modExtensions>
    <li Class="RPEF.RaceExtension">
      <!-- 아래 필드들을 필요에 따라 사용 -->
    </li>
  </modExtensions>
</ThingDef>
```

## 필드 목록

### thoughtReplacer — 생각 교체

특정 생각(Thought)을 다른 생각으로 교체합니다. 해당 종족의 폰이 원래 생각을 획득하려 할 때, 지정된 대체 생각으로 바뀝니다.

```xml
<thoughtReplacer>
  <!-- key: 대체할 새 ThoughtDef, value(노드명): 원래 ThoughtDef -->
  <MyRace_AteRawFood>AteRawFood</MyRace_AteRawFood>
  <MyRace_SleptOutside>SleptOutside</MyRace_SleptOutside>
</thoughtReplacer>
```

XML 형식은 `<새ThoughtDef>원래ThoughtDef</새ThoughtDef>`입니다.

### sterile — 불임

`true`로 설정하면 해당 종족은 번식 불가 상태가 됩니다.

```xml
<sterile>true</sterile>
```

### growthMomentAgeOverride — 성장 이벤트 나이 오버라이드

성장 이벤트가 발생하는 나이를 커스텀으로 지정합니다. 바닐라 기본값(3, 7, 13) 대신 사용됩니다.

```xml
<growthMomentAgeOverride>
  <li>2</li>
  <li>5</li>
  <li>10</li>
</growthMomentAgeOverride>
```

### growthPointFactorCurve — 성장 포인트 팩터 커브

생물학적 나이에 따른 성장 포인트 배율 커브입니다. `SimpleCurve` 형식으로 지정합니다.

```xml
<growthPointFactorCurve>
  <points>
    <li>(0, 1.5)</li>
    <li>(7, 1.0)</li>
    <li>(13, 0.8)</li>
  </points>
</growthPointFactorCurve>
```

### romanceFrequencyWeight — 로맨스 빈도 가중치

로맨스 시도 빈도를 조절합니다. 기본값 `1`. 값이 높을수록 로맨스를 더 자주 시도합니다.

```xml
<romanceFrequencyWeight>0.5</romanceFrequencyWeight>
```

### romanceSuccessChanceMultiplierAsInitiator — 로맨스 성공률 (시도자)

이 종족이 로맨스를 시도할 때의 성공 확률 배율입니다. 기본값 `1`.

```xml
<romanceSuccessChanceMultiplierAsInitiator>1.2</romanceSuccessChanceMultiplierAsInitiator>
```

### romanceSuccessChanceMultiplierAsRecipient — 로맨스 성공률 (대상)

이 종족이 로맨스 대상일 때의 성공 확률 배율입니다. 기본값 `1`.

```xml
<romanceSuccessChanceMultiplierAsRecipient>0.8</romanceSuccessChanceMultiplierAsRecipient>
```

## 전체 예시

```xml
<ThingDef ParentName="BasePawn">
  <defName>Alien_Fairy</defName>
  <!-- ... 기본 종족 설정 ... -->
  <modExtensions>
    <li Class="RPEF.RaceExtension">
      <thoughtReplacer>
        <Fairy_AteRawFood>AteRawFood</Fairy_AteRawFood>
      </thoughtReplacer>
      <sterile>false</sterile>
      <growthMomentAgeOverride>
        <li>2</li>
        <li>6</li>
        <li>12</li>
      </growthMomentAgeOverride>
      <romanceFrequencyWeight>1.5</romanceFrequencyWeight>
      <romanceSuccessChanceMultiplierAsInitiator>1.0</romanceSuccessChanceMultiplierAsInitiator>
      <romanceSuccessChanceMultiplierAsRecipient>1.2</romanceSuccessChanceMultiplierAsRecipient>
    </li>
  </modExtensions>
</ThingDef>
```
