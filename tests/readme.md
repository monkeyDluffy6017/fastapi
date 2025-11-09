# e2e 测试目录结构

tests/
├── __init__.py
├── conftest.py        # 核心：定义全局 fixtures (如 API 客户端)
│
├── helpers/
│   ├── __init__.py
│   └── api_client.py    # 封装所有 API 调用的客户端
│
└── e2e/
    ├── __init__.py
    ├── test_auth_flow.py  # 示例1：测试认证流程
    └── test_items_flow.py # 示例2：测试核心业务 (需要认证)

# 核心工具栈
| 类别 | 推荐工具 | 作用 |
| :--- | :--- | :--- |
| **核心框架** | `pytest` | 业界领先的测试运行器。利用 Fixtures (装置) 来管理依赖注入和测试生命周期。 |
| **套件管理** | `pytest` (Fixtures & Classes) | 使用 `scope="session"` 的 Fixtures 管理全局状态（如认证客户端），使用类来组织相关测试。 |
| **断言库** | `pytest` (内置 `assert`) | Pytest 增强了 Python 内置的 `assert` 语句，失败时能提供丰富的上下文和 diff，无需额外库。 |
| **配置管理** | `os.environ` (内置) | 从环境变量（由您的启动脚本设置）中读取配置（如 `TEST_BASE_URL`），实现配置与代码分离。 |
| **API 交互** | `requests` | Python 中事实上的 HTTP 客户端标准，用于构建 E2E 测试专用的 API 客户端，模拟对服务的黑盒调用。 |

# 文件内容和代码示例

1. pyproject.toml
这是现代 Python 项目管理依赖和工具配置的标配。

```
[tool.pytest.ini_options]
# Register a marker for E2E tests
markers = [
    "e2e: Marks tests as end-to-end.",
]
# Only run tests from the 'tests' directory
testpaths = [
    "tests",
]
# Add default options
addopts = "-v -s --html=report.html --self-contained-html"

# Project dependencies
[project]
name = "my-e2e-test-suite"
version = "0.1.0"
dependencies = [
    "pytest",
    "requests",
    "pytest-html", # For generating nice HTML reports
]
```

2. .env.example

这个文件告诉用户在运行测试前需要设置哪些环境变量。

```
# The base URL of the target application to test
TEST_BASE_URL=http://localhost:8080

# (Optional) Credentials for a default test user
TEST_USERNAME=test_user@example.com
TEST_PASSWORD=a_very_secure_password
```

3. tests/helpers/api_client.py (核心封装)
这是最佳实践的关键。它将 requests 的调用封装成业务方法。

```
import requests
from typing import Optional, Any

class ApiClient:
    """
    A client to encapsulate all interactions with the target API.
    """
    def __init__(self, base_url: str):
        if not base_url:
            raise ValueError("base_url must be provided")
        self.base_url = base_url.rstrip('/') # Ensure no trailing slash
        self.session = requests.Session()

    def update_auth_token(self, token: str):
        """Sets the Authorization header for all subsequent requests."""
        if token:
            self.session.headers["Authorization"] = f"Bearer {token}"
        else:
            self.session.headers.pop("Authorization", None)

    def post(self, endpoint: str, data: Optional[dict] = None, json: Optional[dict] = None) -> requests.Response:
        """Helper for POST requests."""
        url = f"{self.base_url}{endpoint}"
        return self.session.post(url, data=data, json=json)

    def get(self, endpoint: str, params: Optional[dict] = None) -> requests.Response:
        """Helper for GET requests."""
        url = f"{self.base_url}{endpoint}"
        return self.session.get(url, params=params)

    # --- Business-level methods ---
    # These methods make your tests much cleaner.

    def login(self, username: str, password: str) -> requests.Response:
        """
        Attempts to log in and automatically updates the session token if successful.
        """
        creds = {"username": username, "password": password}
        response = self.post("/api/v1/auth/login", json=creds)

        # If login is successful, automatically set the token for future requests
        if response.status_code == 200:
            token = response.json().get("data", {}).get("token")
            self.update_auth_token(token)

        return response

    def get_items(self) -> requests.Response:
        """Fetches all items. Requires authentication."""
        return self.get("/api/v1/items")

    def create_item(self, name: str, description: str) -> requests.Response:
        """Creates a new item. Requires authentication."""
        payload = {"name": name, "description": description}
        return self.post("/api/v1/items", json=payload)
```

4. tests/conftest.py (Pytest Fixtures)
这是 pytest 的"魔法"所在。Fixtures 负责提供测试所需的一切，例如配置和客户端实例。

```
import os
import pytest
from tests.helpers.api_client import ApiClient

# --- Configuration Fixtures ---

@pytest.fixture(scope="session")
def base_url() -> str:
    """
    Provides the base URL for the API, read from an environment variable.
    Fails the test session if the variable is not set.
    """
    url = os.environ.get("TEST_BASE_URL")
    if url is None:
        pytest.fail("TEST_BASE_URL environment variable is not set. "
                    "Please set it before running tests.")
    return url

@pytest.fixture(scope="session")
def test_user_credentials() -> tuple:
    """Provides default test user credentials from env vars."""
    username = os.environ.get("TEST_USERNAME", "default_user")
    password = os.environ.get("TEST_PASSWORD", "default_pass")
    return username, password

# --- Client Fixtures ---

@pytest.fixture(scope="session")
def api_client(base_url: str) -> ApiClient:
    """
    A session-scoped API client.
    This client is *not* authenticated.
    """
    return ApiClient(base_url=base_url)

@pytest.fixture(scope="session")
def authenticated_client(base_url: str, test_user_credentials: tuple) -> ApiClient:
    """
    A session-scoped, *authenticated* API client.
    It logs in once at the beginning of the test session.
    """
    username, password = test_user_credentials
    client = ApiClient(base_url=base_url)

    # Perform login
    try:
        response = client.login(username, password)
        response.raise_for_status() # Raise an exception for 4xx/5xx errors
        print(f"\nSuccessfully logged in as {username} for E2E tests.")
    except Exception as e:
        pytest.fail(f"Failed to authenticate test user {username}. Error: {e}")

    return client
```

5. tests/e2e/test_auth_flow.py (测试用例示例 1)
这个文件测试认证逻辑本身。

```
import pytest
from tests.helpers.api_client import ApiClient

@pytest.mark.e2e
class TestAuthFlow:

    def test_login_success(self, api_client: ApiClient, test_user_credentials: tuple):
        """
        Tests a successful login.
        We use the 'api_client' (unauthenticated) fixture here.
        """
        # Arrange
        username, password = test_user_credentials

        # Act
        response = api_client.login(username, password)

        # Assert
        assert response.status_code == 200
        response_data = response.json()
        assert "token" in response_data.get("data", {})
        assert response_data.get("message") == "Login successful"

    def test_login_failed_bad_password(self, api_client: ApiClient, test_user_credentials: tuple):
        """Tests a failed login with a bad password."""
        # Arrange
        username, _ = test_user_credentials

        # Act
        response = api_client.login(username, "wrongpassword123")

        # Assert
        assert response.status_code == 401 # Unauthorized
        response_data = response.json()
        assert "Invalid username or password" in response_data.get("error")
```

6. tests/e2e/test_items_flow.py (测试用例示例 2)
这个文件测试需要认证的核心业务逻辑。

```
import pytest
from tests.helpers.api_client import ApiClient

@pytest.mark.e2e
class TestItemsFlow:
    """
    Tests the /items endpoints.
    These tests use the 'authenticated_client' fixture,
    which is pre-authenticated.
    """

    def test_create_and_get_item(self, authenticated_client: ApiClient):
        """Tests creating a new item and then fetching it."""
        # Arrange: Define new item data
        item_name = "E2E Test Item"
        item_desc = "Created by an E2E test"

        # Act: Create the item
        create_response = authenticated_client.create_item(name=item_name, description=item_desc)

        # Assert: Creation was successful
        assert create_response.status_code == 201 # Created
        created_data = create_response.json().get("data", {})
        assert created_data["name"] == item_name

        # Act: Get all items to find the new one
        get_response = authenticated_client.get_items()

        # Assert: Get was successful and the item exists
        assert get_response.status_code == 200
        items_list = get_response.json().get("data", [])

        assert any(
            item["name"] == item_name and item["id"] == created_data["id"]
            for item in items_list
        ), "The newly created item was not found in the items list."
```

