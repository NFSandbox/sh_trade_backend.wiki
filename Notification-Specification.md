
# ORM Class

All different types of notifications should all be stored in the same table. And JSON could be considered when storing polymorphic content.

| Field           | Info                              |
|-----------------|-----------------------------------|
| notification_id | ID of this notification           |
| sender_id       | Sender id                         |
| receiver_id     | Receiver id                       |
|content|JSON content info of this message|
| read_time            | If this message has been marked read|
| created_at      | Created time of this notification |

Note that `content` field should be able to work with `Descriminator` in Pydantic. The `content_type` will be used as discriminator flag field.

# Pydantic Model

## NotificationContentOut

The first step is to create a **list of Pydantic classes to validate `content` field** of the ORM class.

We should use a list of derived class as the Discriminator Union type.

- TextNotification
	- UrlActionNotification
	- MarkdownNotification
	- ...

![IMG_2239](https://github.com/user-attachments/assets/33b112ce-67c9-4e89-b99f-b5d6e6d74da6)

All classes used as a validator model of `content` should have a unique `content_type` string Literal:

```python
class NotificationContentOut(BaseModel):
	# should be unique across all notification content out model class.
    content_type: Literal["text"] = "text"
    ...
```

Currently supported `content_type` field:

- `text`
- `markdown`
- `url_action`

For more info about these content type, check out the **docstrings of their discriminator class**.

## NotificationOut

The second step is to create a Pydantic class **with a discriminator field `content`** to **validate the whole `Notification` ORM class.**

```python
NotificationContentOutUnion = (
    NotificationContentOut
    | MarkDownNotificationContentOut
    | URLActionNotificationContentOut
    | ...
)

class NotificationOut(BaseModel):

    notification_id: int
    ...
    content: NotificationContentOutUnion = Field(discriminator="content_type")
```

# Endpoints

- `/get`
- `/read`
- `/read_all`

## Internal Endpoints

- `get_message`
- `send_message`
- `read_message`
- `boardcast_message`

When using Notification functionalities, the process should not be directly added to providers. Instead, sending message in the endpoint functions _(As the same when we need to handle some validity checking)_

# Callbacks

## Basics

The `NotificationSender` Python class allow us to add callbacks to different "signal"s.

The **callback should be provided with a key**, or if `None`, use the `function.__name__` as the key. **Key should be unique in a certain "signal"**. In detail, the callbacks of different signals are stored in a `dict[str, CallbackFn]` structure:

```
cls.callbacks = {
    "before": {
        "callback_1": callable(),
        ...
    },
    "upon": {},
    "after": {},
}
```

Callback manager **will NOT try to catch any exceptions caused by callback functions**.

## Signals

The basic flow is as below:

1. [Init] Initialize temp variables
2. **[Trigger]** Trigger "before" callback signal
3. Validate send args
4. Generate ORM class instance
5. **[Trigger]** Trigger "upon" callback signal
6. Commit to database
7. **[Trigger]** Trigger "after" signal
8. Clear temp variables
9. Return 

- `before` Sender and receiver determined
- `upon` ORM class instance generated, but not add to database
- `after` ORM class added to database, committed

## Callback Function

### Callback Type

Callbacks function comply with following type:

```python
CallbackFnType = Callable[[NotificationSender], Awaitable[Any] | Any]
```

This means both **sync** and **async** function are supported.

For callable and async detection,`is_callable()` and `inspect.is_awaitable()` is used.

### Recommended Usage

The recommend workflow is changing `curr_*` members of received `NotificationSender` instance. For example, if we want to stop message sent to user with id `1`, then we could write a callback function like below:

```python
def do_not_send_to_user_1(sender: NotificationSender):
    if sender.curr_receiver.user_id == 1:
        return False
    return None
```

Another example, redirect message from user `1` to `2`

```python
def do_not_send_to_user_1(sender: NotificationSender):
    if sender.curr_receiver.user_id == 1:
        sender.curr_receiver = get_user_by_id_sync(2)
    return None
```

### Returns

If the **return value satisfy `<ret_value> == False`**, the notification sending process will be interrput, **however the callback function with the same "signal" will be executed**.

# Benefits

By storing `content_type` using a separate column and using discriminator, we could get:

- Better SQL-level filtering & querying
- Better OpenAPI doc support

Be careful about Horizontal Privilege Escalation. User should only have access to the notifications related to himself.

# Todos

Currently the notification system does NOT support Boardcast Message. Which means each message have a One-To-One structure.

# Refs

- [Pydantic - Union by Discriminator](https://docs.pydantic.dev/latest/concepts/unions/#union-validation-errors)