Welcome to the graphify wiki!

Biến codebase thành đồ thị tri thức — query thay vì grep
/graphify - duy nhất một lệnh, cả dự án bạn (code, docs, PDF, hình ảnh, video) được biến thành đồ thị tri thức truy vấn ngay trên trình duyệt.
Graphify là một kỹ năng (skill) tích hợp vào Claude Code, Cursor, Codex, Gemini CLI, VS Code Copilot Chat, Aider, OpenClaw, và hơn 15 trợ lý lập trình khác. Thay vì dò tìm trong hàng ngàn tệp, bạn truy vấn đồ thị để tìm mối quan hệ giữa các hàm, lớp, biến, tài liệu và ngay cả nội dung PDF hay hình ảnh. Được hỗ trợ bởi Graphify Labs — dự án đã được Y Combinator S26 đầu tư.
✨ Điểm nổi bật
- Truy vấn thay vì grep: tìm mối quan hệ giữa các thực thể trong code, tài liệu, PDF, hình ảnh, video thông qua câu truy vấn tự nhiên.
- Phân tích AST cục bản định: mỗi cạnh (edge) trong đồ thị được giải thích rõ ràng, không dựa trên vector store hay mô hình ngẫu nhiên.
- Hỗ trợ đa nền tảng AI: tích hợp sẵn với Claude Code, Cursor, Codex, Gemini CLI, Copilot, Aider, OpenClaw, và nhiều trợ lý khác.
- Xuất 3 đầu ra ngay lập tức: graph.html (đồ thị tương tác trên trình duyệt), GRAPH_REPORT.md (báo cáo tóm tắt), graph.json (toàn bộ đồ thị để truy vấn lại).
- Không cần vector store: toàn bộ xử lý dựa trên phân tích cú pháp và cấu trúc thực thể, đảm bảo tính xác định và tái lặp.
- Hỗ trợ đa định dạng: code nguồn, tài liệu, lược đồ SQL, cấu hình, PDF, hình ảnh, video.
- Kiến trúc minh bạch: chạy graphify export callflow-html để sinh sơ đồ kiến trúc Mermaid.
- Cài đặt nhanh: hỗ trợ uv, pipx, pip, và cài đặt qua Homebrew (macOS), winget (Windows), hoặc apt (Linux).
💡 Vì sao đáng chú ý
Graphify khác biệt vì nó không dựa vào vector store hay LLM sinh ngẫu nhiên — mỗi mối quan hệ trong đồ thị đều được suy ra từ phân tích AST chính xác, giúp kết quả truy vấn luôn đáng tin cậy. Phù hợp với các nhóm phát triển muốn hiểu sâu dự án hiện tại, khám phá code cũ, hoặc tích hợp tri thức dự án vào workflow AI một cách có hệ thống.