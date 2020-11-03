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

# Issue list API

## request

### URL

```jsx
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

> get fliter 추후 추가 필요!!! 

# Issue create API
> 이슈 생성 로직 추후 구현 (이슈 생성시 마일스톤, 레이블 등 동시 생성 로직 필요)
## request

### URL

```jsx
POST /api/issue
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|isFirst|Boolean|코멘트 status|O|
|content|String|코멘트 내용|O|
|createrId|Int|생성자 ID|O|
|issueId|Int|이슈 ID|O|


### JSON example
```
{
    "isFirst": true,
    "content": "create",
    "createrId": 1,
    "issueId": 1
}
```
## response

```
{
    "id": 6,
    "isFirst": true,
    "content": "create",
    "createrId": 1,
    "issueId": 1,
    "updatedAt": "2020-11-03T06:51:41.207Z",
    "createdAt": "2020-11-03T06:51:41.207Z"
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
