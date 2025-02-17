
# Compatibility Suite

## OpenAPI

### Genereal Operation Parameters

#### 1. add new endpoint <a name="add-new-path"></a>
Add enpoint with one method

| path to the change          | change id              | link             | severity      | 
| :-------------------------- | :--------------------- | :--------------- | :--------     | 
| paths.[**\<path\>**]        | add-new-path           |                  | non-breaking  |


**Example:**

Before:
``` yaml
openapi: 3.0
...
paths:
    /pets:
        post:
            ...
```

After:
``` yaml
openapi: 3.0
...
paths:
    /pets:
        post:
            ...
    /petstore:
        get:
            ...
```

***

#### 2. remove endpoint
Remove endpoint with one method

| path to the change          | change id              | link             | severity      | 
| :-------------------------- | :--------------------- | :--------------- | :--------     | 
| paths.[**\<path\>**]        | remove-path            |                  | breaking      |


**Example:**

Before:
``` yaml
openapi: 3.0
...
paths:
    /pets:
        post:
            ...
    /petstore:
        get:
            ...
```

After:
``` yaml
openapi: 3.0
...
paths:
    /pets:
        post:
            ...
```

***

#### 3. add new method <a name="add-new-method"></a>

| path to the change          | change id              | link             | severity      | 
| :-------------------------- | :--------------------- | :--------------- | :--------     | 
| paths.[*].[**\<method\>**]  | add-new-method         |                  | non-breaking  |


**Example:**

Before:
``` yaml
openapi: 3.0
...
paths:
  /pets:
    post:
      ...
```

After:
``` yaml
openapi: 3.0
...
paths:
  /pets:
    post:
      ...
    get:
      ..
```

***

#### 4. remove method
Remove non-deprecated method 

| path to the change          | change id              | link             | severity      | 
| :-------------------------- | :--------------------- | :--------------- | :--------     | 
| paths.[*].[**\<method\>**]  | remove-method         |                  | breaking  |


**Example:**

Before:
``` yaml
openapi: 3.0
...
paths:
  /pets:
    post:
      ...
    get:
      ...
```

After:
``` yaml
openapi: 3.0
...
paths:
  /pets:
    post:
      ...
```

***

#### 5. add tag
Add tag to the operation

| path to the change                 | change id              | link             | severity      | 
| :--------------------------        | :--------------------- | :--------------- | :--------     | 
| paths.[\*].[\*].tags.**\<value>\** | add-tag                |                  | annotation    |


**Example:**

Before:
``` yaml
openapi: 3.0
tags:
  - name: tag1
paths:
  /pets:
    post:
      summary: Returns a list of pets.
      responses:
        "200":
          description: Ok
```

After:
``` yaml
openapi: 3.0
tags:
 - name: tag1
...
paths:
  /pets:
    post:
      tags:
        - tag1
      summary: Returns a list of pets.
      responses:
        "200":
          description: Ok
```
