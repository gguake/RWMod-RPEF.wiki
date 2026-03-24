# XML Import 기능

`HasImport` 어트리뷰트를 사용하여 XML Def 간에 콘텐츠를 임포트(병합)할 수 있는 기능입니다.

## 개요

RimWorld의 `XmlInheritance` 시스템에 Harmony 패치를 적용하여, XML 노드에 `HasImport="true"` 어트리뷰트가 있으면 하위 노드들의 `ImportPath` 어트리뷰트를 처리합니다. XPath 표현식을 사용하여 다른 Def의 콘텐츠를 가져옵니다.

## 사용법

### 1. 대상 Def에 HasImport 지정

임포트 기능을 사용할 Def의 루트 노드에 `HasImport="True"`를 추가합니다.

### 2. ImportPath로 콘텐츠 가져오기

하위 노드에 `ImportPath` 어트리뷰트를 지정하면, 해당 XPath 경로의 콘텐츠가 현재 노드에 병합됩니다.

### 실제 사용 예시 (RWMod-Vivi)

Human 종족의 hediffGiverSets와 recipes를 Vivi 종족에 임포트:

```xml
<ThingDef ParentName="BasePawn" HasImport="True">
  <defName>VV_Vivi</defName>
  <!-- ... 종족 정의 ... -->
  <race>
    <!-- Human의 hediffGiverSets를 가져오고, Vivi 전용 항목 추가 -->
    <hediffGiverSets ImportPath="Defs/ThingDef[@Name=&quot;Human&quot;]/race/hediffGiverSets">
      <li>VV_Vivi</li>
    </hediffGiverSets>
  </race>

  <!-- Human의 recipes를 그대로 가져옴 -->
  <recipes ImportPath="Defs/ThingDef[@Name=&quot;Human&quot;]/recipes">
  </recipes>
</ThingDef>
```

위 예시에서:
- `hediffGiverSets`: Human의 hediffGiverSets 내용을 가져온 뒤, `VV_Vivi` 항목을 추가로 병합
- `recipes`: Human의 recipes 내용을 그대로 가져옴 (빈 노드이므로 임포트된 내용만 사용)

## 동작 방식

1. `XmlInheritance.TryRegister()` 호출 시 Prefix 패치가 개입
2. 노드의 `HasImport` 어트리뷰트 존재 여부 확인
3. `HasImport="True"`이면 모든 하위 노드를 재귀적으로 순회
4. `ImportPath` 어트리뷰트가 있는 노드를 발견하면:
   - XPath 표현식으로 전체 XML 문서에서 대상 노드 검색
   - 검색된 노드의 `InnerXml`을 현재 노드에 추가 (병합)
5. 처리 후 원래의 `TryRegister` 로직이 계속 실행됨

## XPath 표현식 참고

| 표현식 | 설명 |
|---|---|
| `Defs/ThingDef[@Name="Human"]/race/hediffGiverSets` | Name이 "Human"인 ThingDef의 race/hediffGiverSets |
| `Defs/ThingDef[defName="SomeDef"]/comps` | defName이 "SomeDef"인 ThingDef의 comps |

XML 내에서 따옴표는 `&quot;`로 이스케이프합니다.

## 주의사항

- 임포트된 콘텐츠는 기존 콘텐츠에 **추가**됩니다 (덮어쓰기가 아님)
- 재귀적으로 처리되므로 중첩된 노드에서도 `ImportPath`를 사용할 수 있습니다
- `ParentName`을 통한 상속과 별개로 동작하며, 상속으로 가져올 수 없는 특정 필드만 선택적으로 임포트할 때 유용합니다
