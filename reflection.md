# Individual reflection — Trần Văn Tuấn (2A202600498)

## 1. Role
UX Designer + Prompt Engineer. Phụ trách thiết kế luồng hội thoại (Conversation Flow), xây dựng hệ thống Agentic Chatbot và quản lý dữ liệu tri thức nội bộ.

## 2. Đóng góp cụ thể
- Thiết kế kiến trúc **Multi-Agent** bằng LangGraph, điều phối luồng xử lý từ lúc nhận câu hỏi đến khi phản hồi thông qua các Node chức năng (Router, Researcher, Summarizer).
- Xây dựng và tối ưu hóa **System Prompt** cho `read_local_knowledge_node`, thiết kế chiến lược trích xuất dữ liệu thô (Raw Data Only) để đảm bảo độ chính xác tuyệt đối khi tra cứu thông số xe.
- Viết tools lấy dữ liệu toàn bộ của tất cả các xe vinfat 
## 3. SPEC mạnh/yếu
- **Mạnh nhất: Guardrails ** — Thiết kế bộ lọc từ khóa và logic để chatbot từ chối trả lời về các hãng xe đối thủ, bảo vệ hình ảnh thương hiệu VinFast. 
    - Trả lời được toàn bộ xe mới nhất của vinfast và cập nhật theo thời gian thực bằng cách cập nhật Tavily mỗi ngày 

- **Yếu nhất: UX Feedback** — Do tập trung nhiều vào logic xử lý của Agent, phần giao diện phản hồi cho người dùng (UI) đôi khi còn khô khan, chưa có các gợi ý (Suggestion chips) để dẫn dắt người dùng hỏi tiếp.

## 4. Đóng góp khác
- Xây dựng tính năng **Crowdsourcing** trên giao diện Gradio, cho phép người dùng đóng góp dữ liệu trạm sạc mới để giải quyết vấn đề thiếu hụt dữ liệu đầu vào cho hệ thống.
- Thiết kế cơ chế **Semantic Cache** đơn giản để ghi nhớ các câu hỏi thường gặp, giúp giảm chi phí gọi API và tăng tốc độ phản hồi cho người dùng.

## 5. Điều học được
Làm dự án này mình mới hiểu: AI không cần phải "thông minh" một cách tổng quát, nó cần được **định hướng (Steering)**. Việc chia nhỏ các tác vụ ra từng Node trong Graph giúp kiểm soát AI tốt hơn nhiều so với việc dùng một Prompt dài duy nhất. Kỹ năng quan trọng nhất không phải là viết Prompt hay, mà là biết cách chia nhỏ bài toán (Task Decomposition) cho AI.

## 6. Nếu làm lại
Sẽ đầu tư thêm thời gian để tích hợp **Evaluation Pipeline**. Hiện tại việc đánh giá Prompt vẫn dựa trên cảm tính ("thấy trả lời đúng"). Nếu làm lại, mình sẽ tạo một tập dataset gồm 50 câu hỏi mẫu và chấm điểm tự động để biết chính xác phiên bản Prompt nào thực sự hiệu quả hơn.

## 7. AI giúp gì / AI sai gì
- **Giúp:** Claude giúp mình viết Regex để phân loại ý định người dùng (Intent Classification) trong hàm `router_node` cực kỳ nhanh và chính xác.
- **Sai/mislead:** AI từng gợi ý mình nạp toàn bộ file PDF thông số xe vào Prompt. Tuy nhiên, khi test thực tế, việc này gây tốn token và AI thường xuyên bị "hallucination" (ảo tưởng) thông số giữa các dòng xe. Bài học: Phải dùng **Hybrid RAG** (kết hợp JSON nội bộ) thay vì chỉ trông chờ vào context của LLM.
