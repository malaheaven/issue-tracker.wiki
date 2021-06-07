
## iOS API 요구사항

다른 팀이 적은 이슈 목록 받아오기

- 이슈 리스트 받아오기
```Swift
issueList [{
    title: "일하기 싫다"
    issueNumber: 3
    description: "최소한의 비용으로 최대한의 효율을"
    milestone: "내일 내일 하다 보면 어느샌가 되있다"
    label: "있었는데요. 없었습니다."
},
{
    title: "나는 오늘 행복합니다"
    issueNumber: 4
    description: "내일도 행복하려구요"
    milestone: "죽을 때까지 행복하고 싶어요"
    label: "굉장한 띵언이네요"
}]
```

- 이슈 클릭시

```Swift
class DetailIssue {
    var title: String
    var author: String
    var issueNumber: Int
    var isOpen: Bool
    var comments: [Comment]
}

class Comment {
    var author: String
    var minuteago: String
    var description: String
}
```

- 새로운 이슈 작성

```Swift
class Issue {
    var title: String
    var description: String
}
```
