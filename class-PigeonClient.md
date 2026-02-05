# class PigeonClient

## Class Overview
```python
class PigeonClient
```
Main client for interacting with Pigeon Messenger.

## Constructor
```python
def __init__(self, config: ClientConfig)
```
Initializes the PigeonClient with configuration.

**Parameters:**
- `config` (ClientConfig): Client configuration containing bot token

**Raises:**
- `ValueError`: If bot token is not provided

## Properties

### connected
```python
@property
def connected(self) -> bool
```
Check if the WebSocket is connected.

**Returns:**
- `bool`: Connection status

### authenticated
```python
@property
def authenticated(self) -> bool
```
Check if the client is authenticated.

**Returns:**
- `bool`: Authentication status

## HTTP Methods

### get_user
```python
async def get_user(self, id: int) -> UserPublic
```
Get user by ID.

**Parameters:**
- `id` (int): User ID

**Returns:**
- `UserPublic`: User information

### get_me
```python
async def get_me(self) -> UserPublic
```
Get the current bot user.

**Returns:**
- `UserPublic`: Current user information

### get_chat
```python
async def get_chat(self, id: int) -> Chat
```
Get chat by ID.

**Parameters:**
- `id` (int): Chat ID

**Returns:**
- `Chat`: Chat information

### get_my_chats
```python
async def get_my_chats(self) -> List[ChatPreview]
```
Get all chats for the current user.

**Returns:**
- `List[ChatPreview]`: List of chat previews

### get_chat_members
```python
async def get_chat_members(self, chat_id: int) -> List[ChatMember]
```
Get members of a chat.

**Parameters:**
- `chat_id` (int): Chat ID

**Returns:**
- `List[ChatMember]`: List of chat members

### get_messages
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

### upload_attachment
```python
async def upload_attachment(
    self, 
    chat_id: int, 
    form_data
) -> MessageAttachment
```
Upload an attachment to a chat.

**Parameters:**
- `chat_id` (int): Chat ID
- `form_data`: Form data containing attachment

**Returns:**
- `MessageAttachment`: Uploaded attachment information

### remove_member
```python
async def remove_member(self, chat_id: int, user_id: int) -> None
```
Remove a member from a chat.

**Parameters:**
- `chat_id` (int): Chat ID
- `user_id` (int): User ID to remove

## WebSocket Methods

### connect
```python
async def connect(self) -> None
```
Connect to the WebSocket server.

### disconnect
```python
async def disconnect(self) -> None
```
Disconnect from the WebSocket server.

### send_message
```python
async def send_message(
    self,
    chat_id: int,
    content: str,
    reply_to: Optional[int] = None,
    attachment_ids: Optional[List[int]] = None,
) -> None
```
Send a message.

**Parameters:**
- `chat_id` (int): Chat ID
- `content` (str): Message content
- `reply_to` (Optional[int]): Message ID to reply to
- `attachment_ids` (Optional[List[int]]): List of attachment IDs

### edit_message
```python
async def edit_message(self, message_id: int, content: str) -> None
```
Edit a message.

**Parameters:**
- `message_id` (int): Message ID
- `content` (str): New message content

### delete_message
```python
async def delete_message(self, message_id: int) -> None
```
Delete a message.

**Parameters:**
- `message_id` (int): Message ID

### add_reaction
```python
async def add_reaction(self, message_id: int, emoji: str) -> None
```
Add a reaction to a message.

**Parameters:**
- `message_id` (int): Message ID
- `emoji` (str): Emoji to add as reaction

### remove_reaction
```python
async def remove_reaction(self, message_id: int, emoji: str) -> None
```
Remove a reaction from a message.

**Parameters:**
- `message_id` (int): Message ID
- `emoji` (str): Emoji to remove

### set_typing
```python
async def set_typing(self, chat_id: int, is_typing: bool = True) -> None
```
Set typing status.

**Parameters:**
- `chat_id` (int): Chat ID
- `is_typing` (bool): Typing status

### get_online_list
```python
async def get_online_list(self) -> List[dict]
```
Get the list of online users.

**Returns:**
- `List[dict]`: List of online users

## Event Handling Methods

### on_event
```python
def on_event(self, event_name: str)
```
Decorator to register event handlers.

**Parameters:**
- `event_name` (str): Event name

**Returns:**
- Decorator function

### add_event_listener
```python
def add_event_listener(self, event_name: str, handler: Callable) -> None
```
Add an event listener.

**Parameters:**
- `event_name` (str): Event name
- `handler` (Callable): Event handler function

### remove_event_listener
```python
def remove_event_listener(self, event_name: str, handler: Callable) -> None
```
Remove an event listener.

**Parameters:**
- `event_name` (str): Event name
- `handler` (Callable): Event handler function to remove

### remove_all_event_listeners
```python
def remove_all_event_listeners(self, event_name: Optional[str] = None) -> None
```
Remove all event listeners.

**Parameters:**
- `event_name` (Optional[str]): Event name (if None, remove all listeners for all events)

## Convenience Methods

### create_message_entity
```python
def create_message_entity(self, message_data: Union[Message, Dict[str, Any]]) -> MessageEntity
```
Create a MessageEntity from message data.

**Parameters:**
- `message_data` (Union[Message, Dict[str, Any]]): Message data

**Returns:**
- `MessageEntity`: Message entity object

### create_user_entity
```python
def create_user_entity(self, user_data: Union[UserPublic, Dict[str, Any]]) -> UserEntity
```
Create a UserEntity from user data.

**Parameters:**
- `user_data` (Union[UserPublic, Dict[str, Any]]): User data

**Returns:**
- `UserEntity`: User entity object

### create_chat_entity
```python
def create_chat_entity(self, chat_data: Union[Chat, ChatPreview, Dict[str, Any]]) -> ChatEntity
```
Create a ChatEntity from chat data.

**Parameters:**
- `chat_data` (Union[Chat, ChatPreview, Dict[str, Any]]): Chat data

**Returns:**
- `ChatEntity`: Chat entity object

## Client Lifecycle Methods

### __aenter__
```python
async def __aenter__(self)
```
Async context manager entry.

**Returns:**
- `PigeonClient`: Client instance

### __aexit__
```python
async def __aexit__(self, exc_type, exc_val, exc_tb)
```
Async context manager exit.

### start
```python
async def start(self) -> None
```
Start the client and set up enhanced features.

### close
```python
async def close(self) -> None
```
Close the client and clean up resources.

## Private Methods

### _setup_message_entity_wrapping
```python
async def _setup_message_entity_wrapping(self)
```
Set up automatic wrapping of message data in MessageEntity.