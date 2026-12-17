# Nhà máy sản xuất content marketing tự động

Hệ thống viết content marketing (bài Facebook, email, caption Instagram) ghép hai mẫu multi-agent: **Supervisor** điều phối quy trình, **Worker-Evaluator** viết và chấm tới khi đạt chuẩn. Trạng thái lưu bằng **SqliteSaver** vào `content_system.db`.

## Luồng xử lý

```
START → supervisor ──► nghien_cuu_context ──► supervisor
                   └─► viet_content ──► danh_gia_content ──► END (đạt / hết 4 vòng)
                            ▲                  │
                            └──────────────────┘  chưa đạt → viết lại
```

| Node | Vai trò | Ghi vào state |
|---|---|---|
| `supervisor` | Chọn bước: nghiên cứu context hay viết | `buoc_hien_tai` |
| `nghien_cuu_context` | Insight khách hàng, USP, tone of voice, hashtag | `context_da_nghien_cuu` |
| `viet_content` | Writer viết theo format từng loại content; từ vòng 2 sửa theo nhận xét | `content_hien_tai`, `so_vong_viet` |
| `danh_gia_content` | Editor chấm theo tiêu chuẩn | `da_hoan_thanh`, `phan_hoi_danh_gia`, `diem_cao_nhat`, `content_final` |

## Ghép hai mẫu thế nào

- **Phần Supervisor** (bên trái graph): `supervisor ⇄ nghien_cuu_context`. Supervisor quyết định khi nào đủ context để chuyển sang viết.
- **Phần Worker-Evaluator** (bên phải graph): `viet_content ⇄ danh_gia_content`. Vòng lặp chạy độc lập, không quay về supervisor.

### SqliteSaver: trạng thái lưu xuống file
```python
conn = sqlite3.connect("content_system.db", check_same_thread=False)
graph_content = graph_builder.compile(checkpointer=SqliteSaver(conn))
```
Khác `MemorySaver` (mất khi tắt kernel), state của mọi lượt chạy nằm trong file SQLite. Mỗi lượt có `thread_id` riêng (`content_xxxxxxxx`). Notebook sao lưu file này vào `output/content_system.db` để mở lại trên máy.

## Output

```
output/
├── graph.png                    sơ đồ graph
├── luong_content_factory.png    graph tô màu, ghi số lần qua mỗi node
├── luong_chi_tiet.md            từng bước: quyết định supervisor, điểm và nhận xét mỗi vòng
├── ket_qua.md                   content cuối cùng, nhận xét cuối, context đã nghiên cứu
└── content_system.db            database checkpoint (mở bằng DB Browser for SQLite)
```

## Chạy trên Kaggle

Import `langgraph_content_factory.ipynb`, Settings: **GPU T4 x2**, Internet **On** → **Run All** (khoảng 10–20 phút). Cell cuối tạo `output.zip`; giải nén ngay trong thư mục này.

## Thay đổi so với bản gốc

Chỉ đổi 3 dòng tạo model sang Qwen2.5 14B qua Ollama, cài thêm gói `langgraph-checkpoint-sqlite`. Phần thêm vào đều là cell mới: thiết lập, sơ đồ, xem lại lượt chạy, lưu kết quả, tải output.

## Điều đáng chú ý

- **Lỗi gõ trong code gốc:** `nghien_cuu_context` trả về khóa `"message"` thay vì `"messages"`. LangGraph lặng lẽ bỏ qua khóa không có trong State, nên phần phân tích context **không được ghi vào lịch sử messages** (vẫn được lưu ở `context_da_nghien_cuu`). Graph vẫn chạy bình thường; đây là kiểu lỗi chỉ thấy được khi xem state từng bước.
- `buoc_tiep_theo` của supervisor là `str` tự do (bài Supervisor dùng `Literal`). Nếu model trả tên bước không có trong graph, ví dụ `"viet_bai"`, graph báo lỗi ở cạnh có điều kiện. Dùng `Literal["nghien_cuu_context", "viet_content", "HOAN_THANH"]` sẽ chặn được lỗi này.
- Supervisor chỉ còn chạy trước khi viết: khi vòng Writer-Editor bắt đầu thì không quay về supervisor nữa.
