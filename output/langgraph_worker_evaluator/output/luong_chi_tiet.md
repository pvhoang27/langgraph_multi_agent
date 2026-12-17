## luong_worker_evaluator

```
Bước 1 ▶ worker
    messages: ['AI: [Worker - Vòng 1] Chào bạn,  Chúng tôi rất vui mừng thông báo đến bạn về sự kiện ra mắt sản phẩm trà sữa m…']
    output_hien_tai: Chào bạn,  Chúng tôi rất vui mừng thông báo đến bạn về sự kiện ra mắt sản phẩm trà sữa mới của thương hiệu Trà…
    so_vong_thu: 1

Bước 2 ▶ evaluator
    phan_hoi_evaluator: Output này chưa đạt tiêu chuẩn đề ra. Dưới đây là phản hồi chi tiết:  1. Tiêu đề: Email không có tiêu đề. Cần …
    diem_tot_nhat: 6

Bước 3 ▶ worker  (lần 2)
    messages: ['AI: [Worker - Vòng 2] Tiêu đề: [HOT] Giới thiệu trà sữa Oolong mật ong độc đáo - Chỉ 45k - 15/4  Chào bạn,  Bạ…']
    output_hien_tai: Tiêu đề: [HOT] Giới thiệu trà sữa Oolong mật ong độc đáo - Chỉ 45k - 15/4  Chào bạn,  Bạn đã sẵn sàng trải ngh…
    so_vong_thu: 2

Bước 4 ▶ evaluator  (lần 2)
    phan_hoi_evaluator: Output của Worker đã đáp ứng đầy đủ yêu cầu gốc và đạt tiêu chuẩn đã đặt ra. Tuy nhiên, có một số điểm cần cải…
    da_hoan_thanh: True
    diem_tot_nhat: 8

Luồng: START → worker → evaluator → worker → evaluator → END
Số lần mỗi node chạy: worker ×2, evaluator ×2
```

