# Individual reflection — Phạm Lê Hoàng Nam (2A202600416)

## 1. Role
Fullstack Engineer (UI/UX, Frontend & Backend) & Product Spec Contributor. Phụ trách thiết kế và phát triển toàn bộ hệ thống Front-end và Back-end cho Prototype VinFast AI Chatbot. Đồng thời tham gia đóng góp chuyên môn vào bản đặc tả sản phẩm (SPEC) để nối liền yêu cầu của hệ thống Agent với thiết kế giao diện thực tế.

## 2. Đóng góp cụ thể
- **Tham gia định hình SPEC (`spec-final.md`):** Đóng góp trực tiếp vào cấu trúc SPEC, cụ thể ở việc chuyển hóa 4 kịch bản người dùng (4 Paths) thành trải nghiệm thực tế; thiết kế các cơ chế "Trích dẫn nguồn" để xử lý Hallucination và làm nổi bật các nút hành động (CTA) phục vụ cho kịch bản bán hàng.
- **Phát triển Frontend (`app.js`, `index.html`, `style.css`):** Thiết kế UI tối giản (Dark OLED + Brutalist), xây dựng các tính năng nâng cao trải nghiệm ứng dụng AI như: Chain of Thought Panel (hiển thị luồng suy luận AI), Streaming tokens, Tool Status Strip, hiển thị trích dẫn nguồn (Citations Block) và Confidence Badge.
- **Xây dựng API Backend (`main.py`):** Xây dựng FastAPI app, thiết lập endpoint `/chat` với cơ chế Server-Sent Events (SSE) để kết nối LangGraph Agent và stream dữ liệu real-time xuống client. Implement hệ thống caching và cơ chế tính toán điểm tin cậy động (confidence score).
- **Hệ thống Fallback LLM (`llm_fallback.py`):** Xây dựng chiến lược khởi tạo mô hình ngôn ngữ xếp tầng linh hoạt từ nhiều nhà cung cấp (OpenRouter → Claude → OpenAI → GitHub Models → Gemini) để tăng tính ổn định của hệ thống, bao gồm cả chế độ MockFallback không cần API Key phục vụ Demo.
- **Viết tài liệu `how-to-use-prototype.md`:** Viết hướng dẫn chi tiết về cấu trúc dự án, cách setup môi trường, giải thích kiến trúc SSE và luồng hoạt động của Agent.

## 3. SPEC mạnh/yếu
- **Mạnh nhất:** Spec làm rất chi tiết phần "4 Paths" (User Stories) và "Top 3 failure modes", thiết lập rõ mức độ chấp nhận rủi ro và các kịch bản fallback nếu AI phản hồi sai lệch về chính sách hay giá xe. Khung ROI cũng chỉ ra lý do áp dụng kiến trúc RAG với Agent.
- **Yếu nhất:** Về mặt Frontend/UX, Spec chưa đề cập rõ ràng đến phương pháp thử nghiệm hay các metric cho UI (ví dụ A/B Testing giữa giao diện chat thường vs giao diện có chứa quá trình suy luận - CoT panel) để biết liệu có làm user cảm thấy rối thông tin hay không.

## 4. Đóng góp khác
- Triển khai tính năng lưu trữ tiến trình hội thoại ở Frontend (bằng LocalStorage qua `thread_id`) thay vì phải dùng Database riêng biệt, giúp rút ngắn thời gian chuẩn bị prototype.
- Phát triển các cấu trúc Mock Data (`mock_data.json`) để mô phỏng dữ liệu xe và phản hồi từ tool trong trường hợp không gọi được Database hay API thật.

## 5. Điều học được
- **Hiểu sâu về Streaming trong GenAI:** Việc chờ LLM sinh câu trả lời thường tốn thời gian. Việc phân tách logic gửi SSE events (`start`, `thinking`, `tool_end`, `token`, `done`) đã mang lại bài học lớn về việc làm thế nào giữ user tương tác ngay cả khi latency của backend cao.
- **Quản lý rủi ro trên diện rộng:** Hệ thống LLM Fallback (tự động chuyển qua provider khác nếu lỗi) cho thấy tính cần thiết thiết yếu để bảo đảm sản phẩm hoạt động trơn tru trong thực tiễn, vượt ra ngoài việc chỉ chạy code "happy path".

## 6. Nếu làm lại
- Thay vì tự viết hệ thống quản lý hội thoại trên frontend bằng local storage, sẽ thử tích hợp React/Next.js kết hợp Redux/Zustand để quản lý state tốt hơn.
- Viết unit test cho các luồng SSE stream trên FastAPI để tự động cover lỗi khi kết nối LangGraph bị ngắt giữa chừng.

## 7. AI giúp gì / AI sai gì
- **Giúp:** Tận dụng AI tạo mã scaffold rất nhanh cho cấu trúc FastAPI, giao diện SSE stream ở phía Client (JS thuần) và gợi ý cách thiết lập luồng async/await hiệu quả. Đặc biệt, AI hỗ trợ việc thiết kế UI với CSS thuần (Dark mode) một cách thẩm mỹ mà không cần framework phức tạp.
- **Sai/mislead:** Khi xử lý Stream Async của LangGraph (`graph.astream`), AI đôi khi đưa ra code có tính năng sinh token không theo thứ tự đúng hoặc định dạng payload gửi về client không đồng nhất. Quá trình xử lý SSE đòi hỏi phải cấu trúc lại payload gửi xuống `event` dict (`thinking`, `tool_end`, v.v.) qua thủ công để app không bị crash do lỗi parse JSON ở Frontend.
