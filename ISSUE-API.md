# Issue API 개요

|METHOD|URL|DESCRIPITION|
|:---:|:---:|:---:|
|GET|/api/issue|필터링된 이슈 목록 가져오기|
|POST|/api/issue|이슈 생성|comment create api|
|POST|/api/issue/:issueId/labels| 이슈에 레이블 추가 |
|POST|/api/issue/:issueId/assignees|이슈에 어사인 추가|
|PATCH|/api/issue/:issueId|이슈의 대한 내용 업데이트|
|DELETE|/api/issue/:issueId|이슈 삭제하기|
|DELETE|/api/issue/label|이슈에있는 레이블 삭제하기|
|DELETE|/api/issue/assignee|이슈에있는 어사인 삭제하기|

# Issue GET API

## request

### URL

```
GET /api/issue
```
### Parameter

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|isOpen|Boolean|true or false|X|
|createrId|Int|creater id|X|
|assigneeId|Int|assignee id|X|
|commenterId|Int|commenter id|X|
|labelId|Int|label id|X|
|milestoneId|Int|milestone id|X|
## response
```
[
    {
        "id": 1,
        "title": "first issue",
        "isOpen": true,
        "createdAt": "2020-11-03T07:12:41.000Z",
        "updatedAt": "2020-11-03T07:12:41.000Z",
        "createrId": 1,
        "milestoneId": 1,
        "creater": {
            "id": 1,
            "email": "kyle@example.com",
            "imageUrl": null,
            "name": null,
            "createdAt": "2020-11-03T07:12:41.000Z",
            "updatedAt": "2020-11-03T07:12:41.000Z"
        },
        "milestone": {
            "id": 1,
            "title": "first week",
            "description": "first description",
            "dueDate": null,
            "isOpen": true,
            "createdAt": "2020-11-03T07:12:41.000Z",
            "updatedAt": "2020-11-03T07:12:41.000Z"
        },
        "labels": [
            {
                "id": 1,
                "title": "iOS",
                "description": null,
                "color": "red",
                "createdAt": "2020-11-03T07:12:41.000Z",
                "updatedAt": "2020-11-03T07:12:41.000Z"
            },
            {
                "id": 2,
                "title": "web",
                "description": null,
                "color": "blue",
                "createdAt": "2020-11-03T07:12:41.000Z",
                "updatedAt": "2020-11-03T07:12:41.000Z"
            }
        ]
    }
]
```


# Issue create API
## request

### URL

```jsx
POST /api/issue
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|title|String|이슈 제목|O|
|firstComent|JSON|코멘트 정보|O|
|createrId|Int|생성자 ID|O|
|labelIds|Array(Int)|할당된 레이블 정보|X|
|assigneeIds|Array(Int)|담당자 정보|X|
|milestoneId|Int|할당 마일스톤|X|


### JSON example
```
{
    "title": "목요일의 테스트",
    "firstComment":
    {
        "isFirst": true,
        "content": "first comment"
    },
    "labelIds": [1, 2, 3],
    "assigneeIds": [1, 2, 3],
    "milestoneId": 1,
    "createrId": 1
}
```
## response

```
{
    {
    "isOpen": true,
    "id": 14,
    "title": "목요일의 테스트",
    "comments": [
        {
            "id": 13,
            "isFirst": true,
            "content": "first comment",
            "issueId": 14,
            "updatedAt": "2020-11-05T07:35:42.144Z",
            "createdAt": "2020-11-05T07:35:42.144Z"
        }
    ],
    "milestoneId": 1,
    "updatedAt": "2020-11-05T07:35:42.128Z",
    "createdAt": "2020-11-05T07:35:42.128Z"
}
}
```

# Issue update API
## request

### URL

```jsx
PATCH /api/issue/:issueId
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|title|String|title 내용|O|


### JSON example
```
{
    "title": "title example"
}
```

## response

```
{
    "numOfaffectedRows": 1
}
```

# Issue delete API
## request

### URL

```jsx
DELETE /api/issue/:issueId
```
## response

```
{
    "numOfaffectedRows":1
}
```

# Issue-Label create API
## request

### URL

```jsx
POST /api/issue/:issueId/labels
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:--------:|:-------:|
|labels|Array(Int)|label ID list|O|

### JSON example
```
{
    "labels" : [1,2,3]
}
```
## response

```
[
    {
        "issueId": 3,
        "labelId": 1,
        "createdAt": "2020-11-03T09:24:25.129Z",
        "updatedAt": "2020-11-03T09:24:25.129Z"
    },
    {
        "issueId": 3,
        "labelId": 2,
        "createdAt": "2020-11-03T09:24:25.129Z",
        "updatedAt": "2020-11-03T09:24:25.129Z"
    },
    {
        "issueId": 3,
        "labelId": 3,
        "createdAt": "2020-11-03T09:24:25.129Z",
        "updatedAt": "2020-11-03T09:24:25.129Z"
    }
]
```

# Issue-Label delete API
## request

### URL

```jsx
DELETE /api/issue/:issueId/label
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|labelId|Int|label ID|O|

### JSON example
```
{
    "labelId": 1
}
```
## response

```
{
    "numOfaffectedRows": 1
}
```

# Issue-Assignee create API
## request

### URL

```jsx
POST /api/issue/:issueId/assignees
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:--------:|:-------:|
|assignees|Array(Int)|assignee ID list|O|

### JSON example
```
{
    "assignees" : [1,2,3]
}
```
## response

```
[
    {
        "issueId": 3,
        "userId": 1,
        "createdAt": "2020-11-03T09:24:09.470Z",
        "updatedAt": "2020-11-03T09:24:09.470Z"
    },
    {
        "issueId": 3,
        "userId": 2,
        "createdAt": "2020-11-03T09:24:09.470Z",
        "updatedAt": "2020-11-03T09:24:09.470Z"
    },
    {
        "issueId": 3,
        "userId": 3,
        "createdAt": "2020-11-03T09:24:09.470Z",
        "updatedAt": "2020-11-03T09:24:09.470Z"
    }
]
```


# Issue-Assignee delete API
## request

### URL

```jsx
DELETE /api/issue/:issueId/assignee
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|userId|Int|user ID|O|

### JSON example
```
{
    "userId": 1
}
```
## response

```
{
    "numOfaffectedRows": 1
}
```
