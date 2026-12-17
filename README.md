# Multi-Agent với LangGraph

Ba dự án multi-agent xây bằng **LangGraph**, đi từ hai mẫu thiết kế cơ bản tới một hệ thống ghép cả hai. Chạy bằng model miễn phí (Qwen2.5 14B qua Ollama) trên GPU miễn phí của Kaggle, không cần API key.

| Thư mục | Dự án | Mẫu thiết kế |
|---|---|---|
| [`langgraph_supervisor/`](langgraph_supervisor/) | Tư vấn kinh doanh: nghiên cứu → phân tích → đề xuất | **Supervisor**: một AI điều phối, giao việc cho các agent chuyên môn |
| [`langgraph_worker_evaluator/`](langgraph_worker_evaluator/) | Viết email marketing có người chấm | **Worker-Evaluator**: làm → chấm → làm lại tới khi đạt |
| [`langgraph_content_factory/`](langgraph_content_factory/) | Nhà máy content marketing | **Ghép cả hai**, lưu trạng thái bằng SQLite |

Nên học theo thứ tự trên: dự án thứ ba dùng lại cả hai mẫu của hai dự án đầu.

## Cấu trúc

```
langgraph_multi_agent/
├── README.md
├── langgraph_multi_agent_kaggle.ipynb   ← chạy CẢ 3 dự án trong một phiên Kaggle
├── langgraph_supervisor/
│   ├── langgraph_supervisor.ipynb
│   ├── README.md
│   └── output/
├── langgraph_worker_evaluator/
│   ├── langgraph_worker_evaluator.ipynb
│   ├── README.md
│   └── output/
└── langgraph_content_factory/
    ├── langgraph_content_factory.ipynb
    ├── README.md
    └── output/
```

## Mỗi notebook có gì

| Phần | Nội dung |
|---|---|
| Thiết lập | Cài thư viện, Ollama, tải `qwen2.5:14b` |
| Code | Code bài học, chỉ đổi dòng tạo model sang Ollama |
| Sơ đồ graph | Ảnh graph ngay sau khi compile |
| **Xem lại lượt chạy** | Đọc **lịch sử checkpoint** để dựng lại từng bước: node nào chạy, chạy lần thứ mấy, đổi state gì; vẽ graph **tô màu và ghi số lần đi qua mỗi node** (`worker ×3`). Không gọi lại model |
| Lưu kết quả | Kết quả đầy đủ ra file Markdown (code gốc chỉ in vài trăm ký tự) |
| Tải output | Nén `output/` thành `output.zip` |

## Chạy riêng hay chạy chung?

| | Notebook riêng | `langgraph_multi_agent_kaggle.ipynb` |
|---|---|---|
| Tải model | Mỗi notebook tải một lần (~9 GB) | **Chỉ tải một lần** cho cả 3 |
| Thời gian | 10–20 phút mỗi dự án | 20–40 phút cả 3 |
| Thao tác | Run All | Run All |

Các dự án không có giao diện web, nên chạy được bằng **Save Version → Save & Run All (Commit)**: tắt máy đi làm việc khác, quay lại xem kết quả ở tab Output.

## Chạy notebook chung trên Kaggle

1. **File → Import Notebook**, chọn `langgraph_multi_agent_kaggle.ipynb`.
2. **Settings:** Accelerator = **GPU T4 x2**, Internet = **On**.
3. **Run All** (hoặc Save & Run All Commit).
4. Tải `output.zip` ở cell cuối (hoặc tab **Output** của version), giải nén **ngay trong thư mục này**: file tự vào đúng `output/` của từng dự án.
