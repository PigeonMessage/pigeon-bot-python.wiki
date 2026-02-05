# Entities Documentation

## BaseEntity Class
```python
class BaseEntity(ABC)
```
Base class for all entity classes.

## MessageEntity Class
```python
class MessageEntity(BaseEntity)
```
Entity representing a message.

### Constructor
```python
def __init__(self, client: "PigeonClient", data: Message)
```
Initializes MessageEntity with client and message data.

**Parameters:**
- `client` (PigeonClient): Client instance
- `data` (Message): Message data

### Properties

#### data
```python
@property
def data(self) -> Message
```
Get the raw message data.

**Returns:**
- `Message`: Raw message data

#### id
```python
@property
def id(self) -> int
```
Get the message ID.

**Returns:**
- `int`: Message ID

#### chat_id
```python
@property
def chat_id(self) -> int
```
Get the chat ID.

**Returns:**
- `int`: Chat ID

#### sender_id
```python
@property
def sender_id(self) -> int
```
Get the sender ID.

**Returns:**
- `int`: Sender ID

#### content
```python
@property
def content(self) -> str
```
Get the message content.

**Returns:**
- `str`: Message content

#### reply_to_message_id
```python
@property
def reply_to_message_id(self) -> Optional[int]
```
Get the ID of the message this reply is to.

**Returns:**
- `Optional[int]`: Reply message ID

### Methods

#### edit
```python
async def edit(self, content: str) -> None
```
Edit the message content.

**Parameters:**
- `content` (str): New message content

#### delete
```python
async def delete(self) -> None
```
Delete the message.

#### add_reaction
```python
async def add_reaction(self, emoji: str) -> None
```
Add a reaction to the message.

**Parameters:**
- `emoji` (str): Emoji to add as reaction

#### remove_reaction
```python
async def remove_reaction(self, emoji: str) -> None
```
Remove a reaction from the message.

**Parameters:**
- `emoji` (str): Emoji to remove

#### reply
```python
async def reply(
    self, 
    content: str, 
    attachment_ids: Optional[List[int]] = None
) -> None
```
Reply to this message.

**Parameters:**
- `content` (str): Reply message content
- `attachment_ids` (Optional[List[int]]): List of attachment IDs

## UserEntity Class
```python
class UserEntity(BaseEntity)
```
Entity representing a user.

### Constructor
```python
def __init__(self, client: "PigeonClient", data: UserPublic)
```
Initializes UserEntity with client and user data.

**Parameters:**
- `client` (PigeonClient): Client instance
- `data` (UserPublic): User data

### Properties

#### id
```python
@property
def id(self) -> int
```
Get the user ID.

**Returns:**
- `int`: User ID

#### data
```python
@property
def data(self) -> UserPublic
```
Get the raw user data.

**Returns:**
- `UserPublic`: Raw user data

### Methods

#### fetch
```python
async def fetch(self) -> "UserEntity"
```
Fetch fresh user data from the API.

**Returns:**
- `UserEntity`: Updated UserEntity instance

## ChatEntity Class
```python
class ChatEntity(BaseEntity)
```
Entity representing a chat.

### Constructor
```python
def __init__(self, client: "PigeonClient", data: Union[Chat, ChatPreview])
```
Initializes ChatEntity with client and chat data.

**Parameters:**
- `client` (PigeonClient): Client instance
- `data` (Union[Chat, ChatPreview]): Chat data

### Properties

#### id
```python
@property
def id(self) -> int
```
Get the chat ID.

**Returns:**
- `int`: Chat ID

#### data
```python
@property
def data(self) -> Union[Chat, ChatPreview]
```
Get the raw chat data.

**Returns:**
- `Union[Chat, ChatPreview]`: Raw chat data

### Methods

#### fetch_full
```python
async def fetch_full(self) -> "ChatEntity"
```
Fetch full chat data from the API.

**Returns:**
- `ChatEntity`: Updated ChatEntity instance

#### fetch_members
```python
async def fetch_members(self) -> List[ChatMember]
```
Fetch chat members.

**Returns:**
- `List[ChatMember]`: List of chat members

#### fetch_messages
```python
async def fetch_messages(
    self,
    limit: Optional[int] = None,
    before_id: Optional[int] = None,
    after_id: Optional[int] = None,
) -> List[Message]
```
Fetch messages from the chat.

**Parameters:**
- `limit` (Optional[int]): Maximum number of messages
- `before_id` (Optional[int]): Get messages before this ID
- `after_id` (Optional[int]): Get messages after this ID

**Returns:**
- `List[Message]`: List of messages

#### send_message
```python
async def send_message(
    self,
    content: str,
    reply_to: Optional[int] = None,
    attachment_ids: Optional[List[int]] = None,
) -> None
```
Send a message to the chat.

**Parameters:**
- `content` (str): Message content
- `reply_to` (Optional[int]): Message ID to reply to
- `attachment_ids` (Optional[List[int]]): List of attachment IDs

#### remove_member
```python
async def remove_member(self, user_id: int) -> None
```
Remove a member from the chat.

**Parameters:**
- `user_id` (int): User ID to remove

#### upload_attachment
```python
async def upload_attachment(self, form_data) -> MessageAttachment
```
Upload an attachment to the chat.

**Parameters:**
- `form_data`: Form data containing attachment

**Returns:**
- `MessageAttachment`: Uploaded attachment information