# Configuration Documentation

## ClientConfig Class
```python
@dataclass
class ClientConfig
```
Configuration for the Pigeon client.

### Constructor
```python
def __init__(
    self,
    token: str,
    base_url: Optional[str] = None,
    ws_url: Optional[str] = None,
    auto_reconnect: bool = True,
    reconnect_interval_ms: int = 5000
)
```

**Fields:**
- `token` (str): Bot authentication token (required)
- `base_url` (Optional[str]): Base HTTP URL for API requests (default: "http://localhost:8000")
- `ws_url` (Optional[str]): WebSocket URL for real-time connections (default: derived from base_url)
- `auto_reconnect` (bool): Enable automatic reconnection (default: True)
- `reconnect_interval_ms` (int): Reconnection delay in milliseconds (default: 5000)

## Constants

### DEFAULT_BASE_URL
```python
DEFAULT_BASE_URL = "http://localhost:8000"
```
Default base URL for HTTP API.

### DEFAULT_API_PREFIX
```python
DEFAULT_API_PREFIX = "/api/v1"
```
Default API path prefix.

### DEFAULT_WS_PATH
```python
DEFAULT_WS_PATH = "/ws"
```
Default WebSocket path.

## Utility Functions

### resolve_base_url
```python
def resolve_base_url(config: ClientConfig) -> str
```
Resolve the base URL from config.

**Parameters:**
- `config` (ClientConfig): Client configuration

**Returns:**
- `str`: Resolved base URL

### resolve_api_url
```python
def resolve_api_url(config: ClientConfig, path: str) -> str
```
Resolve the full API URL for a given path.

**Parameters:**
- `config` (ClientConfig): Client configuration
- `path` (str): API endpoint path

**Returns:**
- `str`: Complete API URL

### resolve_ws_url
```python
def resolve_ws_url(config: ClientConfig) -> str
```
Resolve the WebSocket URL from config.

**Parameters:**
- `config` (ClientConfig): Client configuration

**Returns:**
- `str`: Complete WebSocket URL