
## gitmoji
| gitmoji             | github label  | 설명                                    | 사용 예                                        |
| :------------------ | :------------ | --------------------------------------- | ---------------------------------------------- |
| sparkles: ✨        | feature        | 새로운 기능 추가                |                                                |
| ambulance: 🚑️        | hotfix        | 급하게 수정해야하는 코드                |                                                |
| wrench: 🔧           | chore         | 파일 관련 수정사항                      | 파일수정 삭제 & 기능에 영향을 끼치지 않는 수정 |
| truck: 🚚         | resource      | 코드를 변경하지 않고 리소스 추가 & 변경 | 이미지, 컬러 asset 추가                        |
| art: 🎨              | style         | 코드 스타일 수정                        |                                                |
| iphone: 📱           | design        | UI 관련 코드 수정                       |                                                |
| memo: 📝             | documentation | 문서수정                                | 예. readme                                     |
| bug: 🐛              | bug           | 버그 수정                               |                                                |
| recycle: ♻️          | refactor      | 코드 개선                               |                                                |
| white_check_mark: ✅ | test          | test 코드 작성 & 수정                   |                                                |



## PR review
리뷰를 달때, 이모지를 사용해 어떤 종류의 코멘트인지 표시
- 🔴: 수정이 급하다
- 🟡: 수정해도 되고 안해도 되고
- 🟢: 좋은 코드~칭찬의 박수👏🏻

## git branch
```swift
main
 └── develop // PR 보내는 브랜치, rebase 할 대상
        |── feat-9 // issue 의 번호
        |── feat:내용-9 // 내용을 넣는 경우
```
