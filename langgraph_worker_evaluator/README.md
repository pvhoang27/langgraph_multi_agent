# Worker-Evaluator: vòng lặp giúp AI tự sửa sai

Một **Worker** viết email marketing, một **Evaluator** (LLM riêng) chấm theo 6 tiêu chí. Chưa đạt thì Worker viết lại dựa trên nhận xét, tới khi đạt hoặc hết 4 vòng. Đây là kỹ thuật **LLM-as-a-Judge**.

## Luồng xử lý

```
START → worker → evaluator ──► END   (đạt / cần người dùng / hết 4 vòng)
          ▲          │
          └──────────┘  chưa đạt → làm lại
```

| Node | Vai trò | Ghi vào state |
|---|---|---|
| `worker` | Viết bài; từ vòng 2 đọc nhận xét cũ để sửa | `output_hien_tai`, `so_vong_thu` |
| `evaluator` | Chấm theo tiêu chuẩn, trả kết quả có cấu trúc | `da_hoan_thanh`, `can_nguoi_dung`, `phan_hoi_evaluator`, `diem_tot_nhat` |

## Khái niệm chính

### Evaluator trả kết quả có cấu trúc
```python
class KetQuaDanhGia(BaseModel):
    da_dat_tieu_chuan: bool
    can_them_thong_tin_nguoi_dung: bool
    phan_hoi_chi_tiet: str
    diem_chat_luong: int = Field(ge=1, le=10)
```
`da_dat_tieu_chuan` quyết định có lặp tiếp không; `phan_hoi_chi_tiet` là "bài sửa" Worker phải làm theo.

### 3 lối ra của vòng lặp
`dinh_tuyen_sau_evaluator` kết thúc khi: **đạt chuẩn**, hoặc **cần người dùng bổ sung** (Worker bị kẹt), hoặc **đã 4 vòng** (dừng an toàn). Còn lại thì quay về `worker`.

### Worker và Evaluator tách riêng
Worker `temperature=0.7` để sáng tạo; Evaluator `temperature=0.1` để chấm ổn định. Một LLM tự chấm bài mình viết thường dễ dãi; tách hai vai cho kết quả khách quan hơn.

## Output

```
output/
├── graph.png                     sơ đồ graph
├── luong_worker_evaluator.png    graph tô màu, ghi số vòng (worker ×N, evaluator ×N)
├── luong_chi_tiet.md             từng bước: điểm và nhận xét mỗi vòng
└── ket_qua.md                    nhận xét các vòng bị trả lại, nhận xét cuối, email cuối cùng
```

## Chạy trên Kaggle

Import `langgraph_worker_evaluator.ipynb`, Settings: **GPU T4 x2**, Internet **On** → **Run All** (khoảng 5–15 phút tùy số vòng). Cell cuối tạo `output.zip`; giải nén ngay trong thư mục này.

## Thay đổi so với bản gốc

Chỉ đổi 2 dòng tạo model sang Qwen2.5 14B qua Ollama. Phần thêm vào đều là cell mới: thiết lập, sơ đồ, xem lại lượt chạy, lưu kết quả, tải output.

## Điều đáng chú ý

Số vòng phụ thuộc vào độ khó tính của Evaluator. Model nhỏ đôi khi cho đạt ngay vòng 1 dù email chưa đủ tiêu chí (ví dụ tiêu đề quá 50 ký tự). So `ket_qua.md` với 6 tiêu chí để tự kiểm tra Evaluator chấm có đúng không.
