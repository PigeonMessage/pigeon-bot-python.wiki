# HTTP Client Documentation

## GetMessagesQuery Class
```python
@dataclass
class GetMessagesQuery
```

**Fields:**
- `limit` (Optional[int]): Maximum number of messages
- `before_id` (Optional[int]): Get messages before this ID
- `after_id` (Optional[int]): Get messages after this ID

## HttpClient Class
```python
class HttpClient
```
HTTP client for the Pigeon API.

### Constructor
```python
def __init__(self, config: ClientConfig)
```

**Parameters:**
- `config` (ClientConfig): Client configuration

### Methods

#### close
```python
async def close(self)
```
Close the HTTP session.

#### get_user
```python
async def get_user(self, id: int) -> UserPublic
```
Get user by ID.

**Parameters:**
- `id` (int): User ID

**Returns:**
- `UserPublic`: User information

#### get_me
```python
async def get_me(self) -> UserPublic
```
Get the current bot user.

**Returns:**
- `UserPublic`: Current user information

#### get_chat
```python
async def get_chat(self, id: int) -> Chat
```
Get chat by ID.

**Parameters:**
- `id` (int): Chat ID

**Returns:**
- `Chat`: Chat information

#### get_my_chats
```python
async def get_my_chats(self) -> List[ChatPreview]
```
Get all chats for the current user.

**Returns:**
- `List[ChatPreview]`: List of chat previews

#### get_chat_members
```python
async def get_chat_members(self, chat_id: int) -> List[ChatMember]
```
Get members of a chat.

**Parameters:**
- `chat_id` (int): Chat ID

**Returns:**
- `List[ChatMember]`: List of chat members

#### remove_member
```python
async def remove_member(self, chat_id: int, user_id: int) -> None
```
Remove a member from a chat.

**Parameters:**
- `chat_id` (int): Chat ID
- `user_id` (int): User ID to remove

#### get_messages
```python
async def get_messages(
    self, 
    chat_id: int, 
    query: Optional[GetMessagesQuery] = None
) -> List[Message]
```
Get messages from a chat.

**Parameters:**
- `chat_id` (int): Chat ID
- `query` (Optional[GetMessagesQuery]): Query parameters

**Returns:**
- `List[Message]`: List of messages

#### upload_attachment
```python
async def upload_attachment(
    self, 
    chat_id: int, 
    form_data: aiohttp.FormData
) -> MessageAttachment
```
Upload an attachment to a chat.

**Parameters:**
- `chat_id` (int): Chat ID
- `form_data` (aiohttp.FormData): Form data containing attachment

**Returns:**
- `MessageAttachment`: Uploaded attachment information