Tại sao chọn LangGraph thay vì Chat thuần LLM?

Kiểm soát luồng (Flow Control): Cần phân biệt rạch ròi giữa việc hỏi thông tin xe (Researcher) và hỏi đường (Trip Planner) để tránh gọi nhầm công cụ tốn Token.

Bảo mật thương hiệu (Guardrails): Cần một Node trung gian để phát hiện và ngăn chặn người dùng hỏi về Tesla hay BYD trước khi LLM kịp sinh phản hồi.

Tính module hóa: Dễ dàng bảo trì và nâng cấp từng Node .