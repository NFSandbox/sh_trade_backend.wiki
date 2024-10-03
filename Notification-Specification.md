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

Currently allowed `content_type`:

- `text`
- `markdown`
- `url_action`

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

# Benefits

By storing `content_type` using a separate column and using discriminator, we could get:

- Better SQL-level filtering & querying
- Better OpenAPI doc support

Be careful about Horizontal Privilege Escalation. User should only have access to the notifications related to himself.

# Todos

Currently the notification system does NOT support Boardcast Message. Which means each message have a One-To-One structure.

# Refs

- [Pydantic - Union by Discriminator](https://docs.pydantic.dev/latest/concepts/unions/#union-validation-errors)