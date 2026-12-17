# Supervisor Pattern: một AI điều phối đội ngũ AI chuyên biệt

Nhóm tư vấn kinh doanh gồm 3 agent chuyên môn và 1 **Supervisor** điều phối. Người dùng đưa yêu cầu (ví dụ: mở quán cà phê ở Đà Nẵng với 500 triệu), Supervisor lần lượt giao việc tới khi có đủ báo cáo.

## Luồng xử lý

```
START → supervisor ──► agent_nghien_cuu ──┐
           ▲       ├─► agent_phan_tich ───┤
           │       ├─► agent_de_xuat ─────┤
           │       └─► END (HOAN_THANH)   │
           └──────────────────────────────┘
```

| Node | Vai trò | Ghi vào state |
|---|---|---|
| `supervisor` | Đọc trạng thái, chọn agent tiếp theo | `agent_hien_tai`, `so_vong` |
| `agent_nghien_cuu` | Nghiên cứu thị trường, đối thủ, xu hướng | `ket_qua_nghien_cuu` |
| `agent_phan_tich` | Phân tích SWOT dựa trên nghiên cứu | `ket_qua_phan_tich` |
| `agent_de_xuat` | Chiến lược, các bước, timeline, KPI | `ket_qua_de_xuat` |

Mỗi agent làm xong đều **quay về supervisor**, nên supervisor chạy nhiều lần: thường 4 lần cho 3 agent.

## Khái niệm chính

### Structured Output để điều hướng graph
```python
class QuyetDinhSupervisor(BaseModel):
    agent_tiep_theo: Literal["agent_nghien_cuu", "agent_phan_tich", "agent_de_xuat", "HOAN_THANH"]
    ly_do: str
    huong_dan_cu_the: str

llm_supervisor = ChatOpenAI(...).with_structured_output(QuyetDinhSupervisor)
```
Supervisor không trả lời bằng văn bản tự do mà trả về **object có kiểu**. `Literal` giới hạn đúng 4 giá trị, nên hàm định tuyến đọc `agent_tiep_theo` là biết chắc đi nhánh nào.

### Chốt an toàn
`so_vong >= 6` thì supervisor tự kết thúc, kể cả khi LLM chưa chọn `HOAN_THANH`. Vòng lặp có LLM quyết định luôn cần giới hạn.

### Checkpointer
`compile(checkpointer=MemorySaver())` lưu state sau mỗi node theo `thread_id`. Notebook dùng chính lịch sử này để xem lại lượt chạy.

## Output

```
output/
├── graph.png              sơ đồ graph
├── luong_supervisor.png   graph tô màu, ghi số lần qua mỗi node
├── luong_chi_tiet.md      từng bước: node nào chạy, đổi state gì
└── bao_cao.md             báo cáo đầy đủ: nghiên cứu, phân tích, đề xuất
```

## Chạy trên Kaggle

Import `langgraph_supervisor.ipynb`, Settings: **GPU T4 x2**, Internet **On** → **Run All** (khoảng 10–15 phút). Cell cuối tạo `output.zip`; giải nén ngay trong thư mục này.

## Thay đổi so với bản gốc

Chỉ đổi 2 dòng tạo model: `model="gpt-4o-mini"` → `model=MODEL_NAME` (Qwen2.5 14B qua Ollama). Phần thêm vào đều là cell mới: thiết lập, sơ đồ, xem lại lượt chạy, lưu kết quả, tải output.

## Điều đáng chú ý

- `agent_nghien_cuu` tìm `huong_dan` (chỉ dẫn mới nhất của supervisor) nhưng **không dùng** trong prompt, nên `huong_dan_cu_the` của supervisor không tới được worker.
- Cell chạy thử gốc chỉ in 300 ký tự mỗi phần; báo cáo đầy đủ nằm ở `output/bao_cao.md`.
