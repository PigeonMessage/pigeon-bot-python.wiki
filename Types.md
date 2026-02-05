# Types Documentation

## ApiError
```python
@dataclass
class ApiError
```

**Fields:**
- `code` (int)
- `message` (str)

## ApiResponse
```python
@dataclass
class ApiResponse
```

**Fields:**
- `data` (Optional[Any])
- `error` (Optional[ApiError])

## UserPublic
```python
@dataclass
class UserPublic
```

**Fields:**
- `id` (int)
- `username` (str)
- `name` (str)
- `is_bot` (bool)
- `bio` (Optional[str])
- `avatar_url` (Optional[str])
- `is_verified` (bool)
- `last_seen_at` (Optional[str])

## ChatType
```python
ChatType = Literal["DM", "GROUP", "CHANNEL"]
```

## ChatMember
```python
@dataclass
class ChatMember
```

**Fields:**
- `chat_id` (int)
- `user_id` (int)
- `role` (str)
- `custom_nickname` (Optional[str])
- `can_send_messages` (bool)
- `can_manage_messages` (bool)
- `can_manage_members` (bool)
- `can_manage_chat` (bool)
- `joined_at` (str)
- `last_read_message_id` (Optional[int])

## Chat
```python
@dataclass
class Chat
```

**Fields:**
- `id` (int)
- `chat_type` (str)
- `name` (Optional[str])
- `description` (Optional[str])
- `avatar_url` (Optional[str])
- `owner_id` (Optional[int])
- `is_public` (bool)
- `created_at` (str)
- `updated_at` (str)
- `members` (List[ChatMember])
- `member_count` (int)

## ChatPreview
```python
@dataclass
class ChatPreview
```

**Fields:**
- `id` (int)
- `chat_type` (str)
- `name` (Optional[str])
- `description` (Optional[str])
- `avatar_url` (Optional[str])
- `is_public` (bool)
- `member_count` (int)
- `last_message` (Optional["Message"])
- `last_user` (Optional[UserPublic])
- `other_user` (Optional[UserPublic])
- `last_read_message_id` (Optional[int])
- `unread_count` (int)

## MessageAttachment
```python
@dataclass
class MessageAttachment
```

**Fields:**
- `id` (int)
- `chat_id` (int)
- `uploaded_by` (int)
- `file_type` (str)
- `file_url` (str)
- `file_name` (str)
- `file_size` (int)
- `mime_type` (str)
- `thumbnail_url` (Optional[str])
- `width` (Optional[int])
- `height` (Optional[int])
- `duration` (Optional[int])
- `created_at` (str)

## MessageReaction
```python
@dataclass
class MessageReaction
```

**Fields:**
- `id` (int)
- `message_id` (int)
- `user_id` (int)
- `emoji` (str)
- `created_at` (str)

## Message
```python
@dataclass
class Message
```

**Fields:**
- `id` (int)
- `chat_id` (int)
- `sender_id` (int)
- `reply_to_message_id` (Optional[int])
- `content` (str)
- `is_edited` (bool)
- `created_at` (str)
- `edited_at` (Optional[str])
- `attachments` (Optional[List[MessageAttachment]])
- `reactions` (Optional[List[MessageReaction]])

## WsMessageType
```python
WsMessageType = Literal[
    # client -> server
    "ping",
    "authenticate",
    "subscribe",
    "unsubscribe",
    "send_message",
    "edit_message",
    "delete_message",
    "add_reaction",
    "remove_reaction",
    "mark_as_read",
    "mark_all_as_read",
    "typing",
    "get_online_list",
    # server -> client
    "pong",
    "authenticated",
    "error",
    "new_message",
    "message_edited",
    "message_deleted",
    "reaction_added",
    "reaction_removed",
    "user_online",
    "user_offline",
    "user_typing",
    "message_read",
    "all_messages_read",
    "poll_created",
    "poll_voted",
    "poll_closed",
    "online_list",
]
```

## WsEnvelope
```python
@dataclass
class WsEnvelope
```

**Fields:**
- `type` (Union[WsMessageType, str])
- `data` (Any)

## WsAuthenticatedData
```python
@dataclass
class WsAuthenticatedData
```

**Fields:**
- `user_id` (int)

## WsErrorData
```python
@dataclass
class WsErrorData
```

**Fields:**
- `message` (str)

## WsOnlineListUser
```python
@dataclass
class WsOnlineListUser
```

**Fields:**
- `id` (int)

## WsOnlineListData
```python
@dataclass
class WsOnlineListData
```

**Fields:**
- `users` (List[WsOnlineListUser])