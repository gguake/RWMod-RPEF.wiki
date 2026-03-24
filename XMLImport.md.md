# XML Import 기능

`HasImport` 어트리뷰트를 사용하여 XML Def 간에 콘텐츠를 임포트(병합)할 수 있는 기능입니다.

## 개요

RimWorld의 `XmlInheritance` 시스템에 Harmony 패치를 적용하여, XML 노드에 `HasImport="true"` 어트리뷰트가 있으면 하위 노드들의 `ImportPath` 어트리뷰트를 처리합니다. XPath 표현식을 사용하여 다른 Def의 콘텐츠를 가져옵니다.

## 사용법

### 1. 대상 Def에 HasImport 지정

임포트 기능을 사용할 Def의 루트 노드에 `HasImport="true"`를 추가합니다.

```xml
<ThingDef HasImport="true">
  <defName>MyRaceDef</defName>
  <!-- ... -->
</ThingDef>
```

### 2. ImportPath로 콘텐츠 가져오기

하위 노드에 `ImportPath` 어트리뷰트를 지정하면, 해당 XPath 경로의 콘텐츠가 현재 노드에 병합됩니다.

```xml
<ThingDef HasImport="true">
  <defName>MyRaceDef</defName>
  <comps ImportPath="//ThingDef[defName='Human']/comps/*">
    <!-- Human의 comps 내용이 여기에 병합됩니다 -->
    <li Class="MyMod.CustomComp">
      <!-- 추가 컴포넌트 -->
    </li>
  </comps>
</ThingDef>
```

## 동작 방식

1. `XmlInheritance.TryRegister()` 호출 시 Prefix 패치가 개입
2. 노드의 `HasImport` 어트리뷰트 존재 여부 확인
3. `HasImport="true"`이면 모든 하위 노드를 재귀적으로 순회
4. `ImportPath` 어트리뷰트가 있는 노드를 발견하면:
   - XPath 표현식으로 전체 XML 문서에서 대상 노드 검색
   - 검색된 노드의 `InnerXml`을 현재 노드에 추가 (병합)
5. 처리 후 원래의 `TryRegister` 로직이 계속 실행됨

## 주의사항

- `ImportPath`는 XPath 표현식이므로 `//`, `[]`, 조건식 등을 사용할 수 있습니다
- 임포트된 콘텐츠는 기존 콘텐츠에 **추가**됩니다 (덮어쓰기가 아님)
- 재귀적으로 처리되므로 중첩된 노드에서도 `ImportPath`를 사용할 수 있습니다
