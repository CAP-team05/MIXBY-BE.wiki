# api 서버 도메인 문법 구체화
## 상품 (drinks)
모두 보기 - cocktail.mixby.kro.kr:2222/drink/all

### 검색 cocktail.mixby.kro.kr:2222/drink/<검색분야>/<검색어>
<검색분야> 항목은 code, name, type 으로 검색 가능하며,
code는 <검색어> 와 완전 일치하는 상품 하나,
name, type은 <검색어> 가 포함되는 상품 리스트 출력

## 레시피 (recipes)
모두 보기 cocktail.mixby.kro.kr:2222/recipe/all

### 이미지 - cocktail.mixby.kro.kr:2222/recipe/image/<코드>
recipe <코드> 에 맞는 레시피 이미지 출력

### 검색 cocktail.mixby.kro.kr:2222/recipe/<검색분야>/<검색어>
<검색분야> 항목은 code, name, ing 으로 검색 가능하며, (ing = ingredients)
code는 <검색어> 와 완전 일치하는 상품 하나,
name, ing은 <검색어> 가 포함되는 상품 리스트 출력