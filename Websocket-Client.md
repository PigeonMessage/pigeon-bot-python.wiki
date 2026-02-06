# WebSocket Client Documentation

## EventManager Class
```python
class EventManager
```
Simple event manager for handling WebSocket events.

### Constructor
```python
def __init__(self)
```

### Methods

#### on
```python
def on(self, event: str)
```
Decorator to register an event handler.

**Parameters:**
- `event` (str): Event name

**Returns:**
- Decorator function

#### emit
```python
def emit(self, event: str, *args, **kwargs)
```
Emit an event to all registered handlers.

**Parameters:**
- `event` (str): Event name
- `*args`: Positional arguments for handlers
- `**kwargs`: Keyword arguments for handlers

#### remove_listener
```python
def remove_listener(self, event: str, handler: Callable)
```
Remove a specific event handler.

**Parameters:**
- `event` (str): Event name
- `handler` (Callable): Handler function to remove

#### remove_all_listeners
```python
def remove_all_listeners(self, event: Optional[str] = None)
```
Remove all listeners for an event or all events.

**Parameters:**
- `event` (Optional[str]): Event name (if None, remove all listeners)

## WebSocketClient Class
```python
class WebSocketClient
```
WebSocket client for Pigeon Messenger.

### Constructor
```python
def __init__(self, config: ClientConfig)
```

**Parameters:**
- `config` (ClientConfig): Client configuration

### Properties

#### connected
```python
@property
def connected(self) -> bool
```
Check if the WebSocket is connected.

**Returns:**
- `bool`: Connection status

#### authenticated
```python
@property
def authenticated(self) -> bool
```
Check if the client is authenticated.

**Returns:**
- `bool`: Authentication status

### Methods

#### connect
```python
async def connect(self)
```
Connect to the WebSocket server.

#### disconnect
```python
async def disconnect(self)
```
Disconnect from the WebSocket.

#### send_message
```python
async def send_message(
    self,
    chat_id: int,
    content: str,
    reply_to: Optional[int] = None,
    attachment_ids: Optional[List[int]] = None,
)
```
Send a message.

**Parameters:**
- `chat_id` (int): Chat ID
- `content` (str): Message content
- `reply_to` (Optional[int]): Message ID to reply to
- `attachment_ids` (Optional[List[int]]): List of attachment IDs

#### edit_message
```python
async def edit_message(self, message_id: int, content: str)
```
Edit a message.

**Parameters:**
- `message_id` (int): Message ID
- `content` (str): New message content

#### delete_message
```python
async def delete_message(self, message_id: int)
```
Delete a message.

**Parameters:**
- `message_id` (int): Message ID

#### add_reaction
```python
async def add_reaction(self, message_id: int, emoji: str)
```
Add a reaction to a message.

**Parameters:**
- `message_id` (int): Message ID
- `emoji` (str): Emoji to add

#### remove_reaction
```python
async def remove_reaction(self, message_id: int, emoji: str)
```
Remove a reaction from a message.

**Parameters:**
- `message_id` (int): Message ID
- `emoji` (str): Emoji to remove

#### set_typing
```python
async def set_typing(self, chat_id: int, is_typing: bool = True)
```
Set typing status.

**Parameters:**
- `chat_id` (int): Chat ID
- `is_typing` (bool): Typing status

#### get_online_list
```python
async def get_online_list(self) -> List[Dict[str, int]]
```
Get the list of online users.

**Returns:**
- `List[Dict[str, int]]`: List of online users