In this article, we will discuss about **when to use FastAPI dependencies**, and **what kind of process** should be encapsulated as a FastAPI dependency.

# What Should Be A Dependency

In my personal view, a callable object, for example, a function or class with `__call__()`, should be written into a FastAPI dependency if it satisfys:

- Will be reused frequently.
- Parameters are *"static"* and won't be changed in most of the use cases. *(We will explain this below)*
- Do not have unnecessary side effect, e.g.: Updating value in database.

## Being Reused Frequently

This is easy to understand, since the reason of creating dependencies is to reused them in FastAPI conveniently.

## Static Parameters

First let me explain what is "static" parameters, that actually **illustrate a situation of the use cases of the callable**. 

If we say a callable's parameters are "static", we mean that in most of the use cases, the **parameters of this callable could directly depend on other dependency**, or **depend on FastAPI endpoint data** *(e.g.: `Query` and `Body` user input when calling the endpoint, or `Respone`, `Request` in FastAPI)*

For example, consider a function `get_current_user_from_token`, it may have the following pattern:

```python
def get_current_user_from_token(token: Annotated[str, Depends(get_current_token_from_cookies)])
```

In this case, function `get_current_user_from_token` has a parameter `token`, and since the feature of this function is to get relavant info of **current user**, so in most of cases, **the `token` info should nearly always be retrived from request Cookies based on the functionality of this function**, which could be done by another dependency like `get_current_token_from_cookies` showed above.

## Example

One of the classical example is **getting user info based on request cookies**, in this case:

- Will be **used a lot of time**. Since we have **numerous amount of endpoints** need to **get/verify user identity** before furtuer operation.
- Parameters structure is fixed. Info should **always be retrieved from one place: request cookies**. And this behaviour is fairly unlikely to change.
	- This function may depend on, for example, two other functions: `get_current_token` and `get_db_session`. And we are quite sure that **this two dependencies will not need to be changed into other dependencies** or **overrided by passing other parameters** in most of the use cases. Simply speaking, in most of the use cases, the **parameter of this dependency could be clearly determined by other dependencies**.