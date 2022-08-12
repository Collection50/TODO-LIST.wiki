## CSS 네이밍 컨벤션
- [BEM](http://getbem.com/naming/)을 참고합니다.


### BEM(Block, Elements, Modifier)
- 항상 영어 소문자만 사용
- 일반적으로 요소는 하이픈(-)으로 연결 (input-text, button-submit, modal-alert 등)
- 네이밍의 조합은 **형태-의미-순서-상태** 순으로 사용 ( button-submit-03-disable)
- 언더스코어는 파일, 폴더, 이미지 등에만 사용(image_elysia_asset_01.png)
- 숫자를 사용할 때는 확장성을 고려해야 하기 때문에 1, 2가 아닌 01, 02, 03 혹은 001, 002, 003처럼 사용


# BLOCK

Block은 **문단 전체**에 적용되는 요소, 혹은 그 요소를 담고 있는 **큰 덩어리**입니다.  
Block은 클래스의 **컴포넌트를 형성**하고, **항상 맨 앞에 위치**합니다.  
이름을 정의할 때는, 해당 Block의 **목적**을 기술해야 하며, **Block 자체의 형태 등을 고려하지 않습니다.**  
button, header, modal, textarea 등, **목적을 알 수 있는 이름을 사용합니다.**  
```
<button class="button"> ... </button>
<header class="header"> ... </header>
<div class="modal"> ... </div>
<textarea class="textarea"> ... </textarea>
```
더하여 Block은 환경에 영향을 받으면 안 됩니다.  
예를 들어 margin, padding 혹은 position의 top, left 값을 조절하는 등 여백이나 위치를 설정하면 안 됩니다.  
따라서 Block을 재사용하거나 위치를 변경하는 등 Block의 재사용성과 독립성을 보장합니다.  

# Element

Block의 하위 요소를 의미합니다.  
Block이 전체라면, Element들은 조각을 일컫습니다.  
Element는 두 개의 underscore로 표시합니다.   
두 개로 표시하는 이유는 Block 이름 자체에 하이픈 및 언더바가 사용될 수 있으므로, 혼동을 방지하여 가독성 향상을 위함입니다.  
```jsx
.block-name__element-name { ... }
```
Element는 서로 중첩할 수 있으며, 여러 중첩 수준을 가질 수 있습니다.  
Element는 Block의 일부분이기에 다른 Element의 부분으로 사용할 수 없습니다. 즉 Element는 Block에 완전히 종속적인 관계입니다.  
Block에는 Element가 없을 수도 있습니다. Block에 Element는 반드시 들어가야 하는 건 아니며 선택적으로 사용할 수 있습니다.


# Modifier

Block 혹은 Element의 형태를 나타내는  
**모양(color, size),** **상태 (focusing, disable)** **행동 (showing, enable)** 등을 정의하며 **하이픈 두 개로 표현**합니다.( -— )  
Block에 바로 붙여서 사용할 수도 있고, Block의 Element에 붙여서 길게 사용할 수도 있습니다.  
여기서 중요한 건 **항상 Block의 일부**여야 하며, **단독으로 사용할 수 없습니다.**  

```jsx
.block__element--modifier { ... }.block--modifier { ... }
```

Modifier는 **boolean** 타입과 **key-value** 타입이 있습니다.  
만약 Modifier를 **boolean**으로 표시한다면 **기본적으로 값이 true라고 가정**하며  
**key와 value**를 표시할 때는 **하이픈으로 연결**해서 사용합니다.

```
<!-- 굳이 enable을 지정하진 않고, 따로 Modifier를 붙이지 않습니다 -->
<div class="modal__button--disable"> </div>

<!-- 키와 값을 하이픈으로 연결합니다 -->
<div class="image--theme-ocean"> </div>

<div class="button--color-deep-blueable"> </div>
```

