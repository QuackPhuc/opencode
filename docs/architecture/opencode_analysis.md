# Phân tích Thiết kế và Kiến trúc của OpenCode

## 1. Tổng quan
OpenCode là một AI coding agent mã nguồn mở. Dự án hướng tới việc cung cấp một agent AI mạnh mẽ với trải nghiệm Terminal UI (TUI) vượt trội, tích hợp đa nền tảng (Web, Desktop, CLI) và độc lập với các provider AI cụ thể (hỗ trợ OpenAI, Anthropic, Gemini, cục bộ qua Ollama, v.v.). Nó cũng hỗ trợ LSP (Language Server Protocol) out-of-the-box.

## 2. Cấu trúc Monorepo
Dự án được tổ chức theo mô hình Monorepo (sử dụng pnpm/bun workspaces), chia thành nhiều sub-packages để tái sử dụng mã nguồn và tách biệt module:
- `packages/opencode`: Core business logic và API server (headless). Xử lý AI agent, tools, sessions, và db.
- `packages/console/app`: UI frontend chia sẻ, viết bằng SolidJS.
- `packages/desktop`: Native desktop app wrapper xây dựng bằng Tauri (đóng gói ứng dụng web).
- `packages/web`: Giao diện web chạy trực tiếp trên browser.
- `packages/sdk`: Các công cụ phát triển phần mềm (SDK) để mở rộng agent.
- `packages/plugin`: Nền tảng plugin để mở rộng chức năng hệ thống.

## 3. Kiến trúc Core
Hệ thống tuân theo thiết kế **Client/Server Architecture**:
- **API Server (Headless)**: Xử lý mọi logic nghiệp vụ liên quan đến việc giao tiếp với LLMs, quản lý state (sessions, permissions), execute bash/scripts, và thao tác với file system cục bộ. API server phơi bày các Hono endpoints/WebSockets.
- **Clients**: Các giao diện người dùng như TUI (`packages/opencode/src/cli/cmd/tui`), Web (`packages/console`), và Desktop (`packages/desktop`) đóng vai trò là "dumb" client. Chúng hiển thị thông tin và gửi yêu cầu tới server. Giao tiếp qua RPC/WebSocket cho phép stream text trực tiếp từ LLM.

## 4. Công nghệ sử dụng
- **Ngôn ngữ**: Toàn bộ dự án viết bằng TypeScript.
- **Backend & Tooling**: Bun (đóng vai trò runtime, package manager và test runner). Hono được sử dụng để định tuyến web.
- **State Management & Effects**: Sử dụng mạnh mẽ **Effect-TS**. Effect quản lý dependency injection (`Layer.provide`), error handling và async operations, mang lại kiểu dữ liệu (types) chặt chẽ cho toàn bộ side effects.
- **Cơ sở dữ liệu**: Drizzle ORM cùng SQLite (để lưu trữ cục bộ session, nhật ký, cấu hình).
- **Frontend**: SolidJS (cho performance tối đa với virtual DOM nhỏ) kết hợp với OpenTUI (cho giao diện terminal).

## 5. Tổ chức Agent và Tooling

### Hệ thống Agent (Agent System)
Hệ thống định nghĩa sẵn nhiều agent khác nhau (tại `packages/opencode/src/agent/agent.ts`), mỗi agent có một vai trò chuyên biệt:
- `build` (Primary): Agent mặc định có full quyền (đọc, ghi file, thực thi bash).
- `plan`: Agent dạng read-only, sử dụng để phân tích và lên kế hoạch (deny file edits, phải ask permission trước khi chạy bash).
- `explore`: Sub-agent chuyên tìm kiếm (`grep`, `glob`, `read`) siêu nhanh.
- `general`: Sub-agent cho các tasks multi-step phức tạp.

Việc phân quyền được kiểm soát chặt chẽ qua module `Permission`, giúp xác định rõ Agent nào được truy cập tool nào ở mức độ nào (`allow`, `deny`, `ask`).

### Hệ thống Công cụ (Tool Mechanism)
Agent thực hiện hành động thông qua các "Tools" (`packages/opencode/src/tool/*`).
- **Định nghĩa Tool**: Mỗi tool (VD: `BashTool`, `ReadTool`, `EditTool`) định nghĩa `id`, `description`, `parameters` (dựa trên Zod) và hàm `execute()`.
- **Registry**: `registry.ts` quản lý toàn bộ tool. Tool sẽ được truyền động (dynamically injected) vào prompt tuỳ thuộc vào permission của agent hiện tại.
- **Cơ chế thực thi**: Tool được execute an toàn với Context (chứa `sessionID`, `messageID`, `worktree`), kết quả được tra về LLM, nếu quá dài sẽ có cơ chế `truncate` (cắt gọn).

## 6. Phân tích Best Practices & Thiết kế (Ưu và Nhược)

### Ưu điểm (Tại sao nó tốt?)
1. **Kiến trúc Effect-TS an toàn**: Sử dụng Effect-TS giúp việc inject dependencies (Config, Plugins, Tools) rất mềm dẻo. Lỗi không bao giờ bị "swallow" ẩn mà được ép khai báo ở type level, giảm bugs ở runtime.
2. **Client-Server Decoupled**: Thiết kế này cực kỳ linh hoạt. Agent có thể chạy trên máy trạm cục bộ, trong khi user điều khiển từ điện thoại (Remote access qua app).
3. **Phân quyền Agent rõ ràng**: Việc cô lập `plan` (chỉ đọc) với `build` (đọc ghi) giúp bảo mật codebase cục bộ khỏi những hallucination nguy hiểm của AI. Model phải xin phép (`ask`) khi gặp các thao tác không được allow.
4. **Tool Abstraction tốt**: Bằng cách bọc API (`@ai-sdk`) lại, framework này không bị dính chặt vào OpenAI hay Anthropic. Đổi provider rất dễ dàng. Tool schema được serialize bằng Zod tự động ra JSON schema để LLM đọc.

### Nhược điểm (Những điểm yếu / Cần lưu ý)
1. **Độ phức tạp (Steep Learning Curve)**: `Effect-TS` không phải là standard trong giới TS backend. Cú pháp `yield* Effect.gen(...)`, `Layer.provide()` làm rào cản đóng góp (contribution barrier) của hệ thống này khá cao.
2. **Setup nặng nề**: Chứa cùng lúc Code chạy Native App (Rust/Tauri), Terminal, Web, Server trong một monorepo làm thời gian build, setup môi trường local tốn nhiều resource và dễ đụng độ platform specific bugs (ví dụ `@parcel/watcher` hay `node-pty` trên các hệ điều hành khác nhau).
3. **Over-engineering cho Simple Tasks**: Nếu chỉ muốn viết 1 tool script nhỏ, bạn phải bọc nó qua nhiều tầng abstraction (Effect, Zod, Registry) thay vì 1 function thường.

## 7. Tổng Kết
OpenCode là một kho tàng tham khảo xuất sắc về cách xây dựng nền tảng Agent-based linh hoạt và bền vững. Việc decouple UI khỏi Core Execution, quản lý quyền truy cập cực đoan theo tầng Agent, và xử lý side-effects bằng functional programming (Effect-TS) giúp mã nguồn của hệ thống rất vững chắc (robust). Đây là template hoàn hảo cho bất kỳ ai muốn tự xây dựng một công cụ LLM-based tích hợp sâu vào OS và File System.

### Chi Tiết Từng Agent (`agent.ts`)
1. **`build`** (Primary Agent):
   - Vai trò: Agent mặc định cho các công việc phát triển, viết code.
   - Permissions: Được phép truy cập vào hầu hết mọi tools, kể cả các tools thay đổi nội dung file (`edit`, `write`, `patch`) và thực thi bash script. Quyền lực mạnh nhất.
2. **`plan`** (Primary Agent):
   - Vai trò: Lên kế hoạch, khám phá codebase và đặt câu hỏi. Không thực hiện việc thay đổi mã nguồn.
   - Permissions: Bị từ chối (`deny`) mọi tool có khả năng chỉnh sửa. Yêu cầu permission (`ask`) trước khi được chạy bash script. Phù hợp để review lỗi hoặc tóm tắt code mà không lo LLM ghi đè file hỏng.
3. **`explore`** (Sub-agent):
   - Vai trò: Chuyên gia tìm kiếm tốc độ cao. Dùng khi user/system cần traverse codebase nhanh chóng để tìm files/hàm.
   - Permissions: Cấm hầu hết (`* deny`) ngoại trừ các lệnh search: `grep`, `glob`, `read`, `bash` (cho ls/find), `codesearch`, `websearch`.
4. **`general`** (Sub-agent):
   - Vai trò: Xử lý các task đa bước phức tạp hoặc nghiên cứu vấn đề rộng.
   - Permissions: Rộng rãi, ngoại trừ không được ghi Todo (`todowrite: deny`).
5. **Các Agent nội bộ (Internal/Hidden Agents)**:
   - **`compaction`**, **`title`**, **`summary`**: Các agent chuyên biệt được sử dụng nội bộ để xử lý vòng đời của session: tạo tóm tắt log, nén bớt token khi context quá dài, đặt tên title cho cuộc hội thoại.

### Chi Tiết Từng Tool (`src/tool/*`)
1. **Tool Thao tác Hệ thống & File (`bash.ts`, `read.ts`, `edit.ts`, `write.ts`, `apply_patch.ts`)**:
   - `bash`: Cho phép LLM thực thi trực tiếp các command Unix/Windows trên terminal nội bộ của OpenCode.
   - `read`: Đọc nội dung file với xử lý syntax highlighter và truncate (khi file quá lớn).
   - `edit` / `write` / `apply_patch`: Các tool cho phép AI ghi nội dung, cập nhật trực tiếp vào file. Sử dụng Diff pattern để chỉ thay thế đúng dòng cần thiết thay vì ghi toàn bộ file, rất tiết kiệm token.
2. **Tool Tìm kiếm (`grep.ts`, `glob.ts`, `codesearch.ts`)**:
   - `grep`: Wrap lệnh Ripgrep cục bộ, cho ra kết quả cực nhanh.
   - `glob`: Wrap lại lệnh tìm đường dẫn file dựa vào ký tự đại diện wildcard (`**/*.ts`).
   - `codesearch`: Tìm kiếm codebase.
3. **Tool Web & Mở rộng (`webfetch.ts`, `websearch.ts`, `mcp-exa.ts`)**:
   - `webfetch`: Lấy nội dung từ url (scraping dạng văn bản, đọc tài liệu online).
   - `websearch`: Tìm kiếm thông tin mở qua search engine (hữu ích để search debug error).
   - MCP tools (`mcp-exa.ts`): Cung cấp tính năng cắm rút mở rộng Model Context Protocol (VD kết nối Jira, Github, v.v. qua open standard).
4. **Tool Chuyên môn & Quy trình (`skill.ts`, `plan.ts`, `task.ts`, `question.ts`)**:
   - `skill`: Cho phép agent "load" một bộ skill template cụ thể (VD skill về review React code) để inject vào system prompt.
   - `task`: Sub-agent routing. Cho phép Agent chính "triệu hồi" (delegate) công việc cho Agent phụ (như `explore`, `general`). Rất quan trọng để tối ưu hóa parallel multi-agent execution.
   - `question`: Yêu cầu input từ con người khi AI gặp bế tắc.
   - `plan`: Tool hỗ trợ chuyển đổi state/mode giữa các chế độ plan và execute.
