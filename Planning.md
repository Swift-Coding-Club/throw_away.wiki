### 1. (Home) 상품 리스트 화면
<img src="https://github.com/Swift-Coding-Club/throw_away/blob/main/images/planning/home.png" width="100%"/>

### 2. 상품 추가 화면
<img src="https://github.com/Swift-Coding-Club/throw_away/blob/main/images/planning/addProduct.png" width="50%"/>

### 3. 통계 화면
<img src="https://github.com/Swift-Coding-Club/throw_away/blob/main/images/planning/stats.png" width="50%"/>

<h3>버리지 못한 물건</h3>
<p><code>isCleanedUp = false</code> 인 물건 전체</p>
<h3>늦게 버린 물건</h3>
<p><code>isCleanedUp = true</code> 이면서, 사용자가 목표한 날짜보다 실제 버린날짜가 늦은 물건</p>
<p>⇒ 날짜 데이터가 2개 필요하다</p>

Attribute | 설명 | 입력 이벤트
-- | -- | --
cleaningDay | (목표하는)청소한 날짜 | 상품 입력(수정)화면에서 사용자가 목표한 날 설정
cleanedUpDay | 실제로 청소된 날짜 | 리스트 화면에서 사용자가 비움처리를 했다.



### 4. 설정 화면
<img src="https://github.com/Swift-Coding-Club/throw_away/blob/main/images/planning/settings.png" width="100%"/>