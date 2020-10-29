# Issue API 개요

|METHOD|URL|DESCRIPITION||
|:---:|:---:|:---:|:---:|
|GET|/api/issue|issue list를 가져오기|issue list api|
|POST|/api/issue|issue를 생성|issue create api|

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
|author|String|"aaa@github.com"|X|
|assignee|String|"aaa@github.com"|X|
|comment|String|"aaa@github.com"|X|
|label|String|"label-name"|X|
|milestone|String|"milestone-name"|X|

## response

### key
|NAME|TYPE|DESCRIPITION|
|:---:|:---:|:---:|
|result|Array|이슈 리스트|

### result
|NAME|TYPE|DESCRIPITION|
|:---:|:---:|:---:|
|id|Int|이슈 식별자|
|title|String|이슈 제목|

# Issue create API
## request

### URL

```jsx
POST /api/issue
```
### Body

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|title|String|issue 제목|O|
|ex)null|String|issue NULL|X|

## response

### key

|NAME|TYPE|DESCRIPITION|
|:---:|:---:|:---:|
|result|Boolean|생성완료식별|