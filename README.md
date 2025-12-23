# Ollama Chat

这是一个基于 FastAPI 和 Vue.js 的全栈聊天应用程序，它使用 Ollama 在本地运行大型语言模型。该项目包括一个用于处理聊天的后端服务器和一个用于用户交互的前端界面。

## 功能

- **实时聊天**：使用 WebSocket 实现客户端和服务器之间的实时双向通信。
- **模型选择**：用户可以从下拉菜单中选择不同的语言模型（例如，DeepSeek 7B、DeepSeek 1.5B）。
- **流式响应**：从语言模型流式传输响应，以实现更快的感知响应时间。
- **响应式用户界面**：使用 Element Plus 构建的现代且响应迅速的用户界面。

## 技术栈

### 后端

- **FastAPI**：一个现代、快速（高性能）的 Python web 框架，用于构建 API。
- **Uvicorn**：一个 ASGI 服务器，用于运行 FastAPI 应用程序。
- **Requests**：一个简单的 Python HTTP 库，用于向 Ollama API 发出请求。

### 前端

- **Vue.js 3**：一个用于构建用户界面的渐进式 JavaScript 框架。
- **Vite**：一个构建工具，旨在为现代 web 项目提供更快的开发体验。
- **Element Plus**：一个基于 Vue 3 的桌面端组件库。



## API 使用示例

项目中的 `Untitled-1.py` 文件提供了一个 Python 脚本示例，用于演示如何直接通过 HTTP 请求与 Ollama API 进行交互。该脚本展示了如何发送一个包含模型名称和用户消息的请求，并以流式方式处理返回的响应。这对于测试或在不使用项目提供的前端界面的情况下与语言模型进行交互非常有用。
## 项目结构
.
├── backend/
│   └── main.py         # FastAPI 后端
└── frontend/
├── src/
│   ├── App.vue     # 主要的 Vue 组件
│   └── main.js     # 前端入口点
├── index.html      # HTML 入口文件
└── package.json    # 前端依赖



## 如何运行

### 先决条件

- Python 3.7+
- Node.js 和 npm
- Ollama（确保它正在运行并已下载所需的模型）

### 后端

1. **导航到后端目录**：
   ```bash
   cd backend
   ```
2. **安装依赖**：
   ```bash
   pip install fastapi uvicorn requests
   ```
3. **运行后端服务器**：
 

 ### 前端


1. **导航到前端目录**：
    ```bash
    cd frontend
    ```
2. **安装依赖**：
    ```bash
    npm install
    ```
3. **运行前端开发服务器**：
    ```bash
    npm run dev
    ```




###  前端与LLM交互部分

前端通过 WebSocket 与后端进行通信，以实现实时聊天功能。交互流程如下：

1.  **WebSocket 连接**：
    -   在 `App.vue` 组件挂载时，`connectWebSocket` 函数会初始化一个到 `ws://localhost:8000/ws/chat` 的 WebSocket 连接。
    -   如果连接意外关闭，系统会尝试每秒自动重新连接。

2.  **发送消息**：
    -   当用户在输入框中输入消息并点击“发送”或按 Enter 键时，`sendMessage` 函数会被调用。
    -   该函数会检查 WebSocket 连接是否处于打开状态。如果连接正常，它会将消息内容和所选模型（例如，`deepseek-r1:7b`）打包成一个 JSON 对象，并通过 WebSocket 发送到后端。

3.  **接收消息**：
    -   `ws.onmessage` 事件监听器负责处理从后端收到的消息。
    -   后端以流式方式发送响应。前端会持续接收文本片段，并将它们追加到聊天记录中，直到收到一个带有 `{"status": "done"}` 的 JSON 对象，表示消息传输完成。
    -   如果收到包含 `error` 字段的 JSON 对象，则会在界面上显示错误消息。

4.  **错误处理**：
    -   `ws.onerror` 事件监听器会捕获任何 WebSocket 连接错误，并在界面上显示一条错误消息。

