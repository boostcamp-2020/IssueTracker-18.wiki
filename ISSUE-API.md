# API 개요

|METHOD|URL|DESCRIPITION||
|:---:|:---:|:---:|:---:|
|GET|/api/issue/list|issue list를 가져오기|issue list api|
|POST|/api/issue/create|issue를 생성|issue create api|

# issue list API

## request

### URL

```jsx
GET /api/issue/list
```

### Parameter

|NAME|TYPE|DESCRIPITION|REQUIRED|
|:---:|:---:|:---:|:---:|
|status|String|issue filter|O|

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
POST /api/issue/create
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