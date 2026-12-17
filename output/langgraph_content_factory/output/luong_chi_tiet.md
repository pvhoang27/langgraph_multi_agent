## luong_content_factory

```
Bước 1 ▶ supervisor
    messages: ['AI: [Supervisor] → nghien_cuu_context: Chưa có thông tin context để bắt đầu viết content.']
    buoc_hien_tai: nghien_cuu_context

Bước 2 ▶ nghien_cuu_context
    context_da_nghien_cuu: 1. Insight về đối tượng mục tiêu: - Tâm lý: Quan tâm đến sức khỏe và sắc đẹp, yêu thích các sản phẩm thiên nhi…

Bước 3 ▶ supervisor  (lần 2)
    messages: ['AI: [Supervisor] → viet_content: Đã có context nghiên cứu, chưa có content viết.']
    buoc_hien_tai: viet_content

Bước 4 ▶ viet_content
    messages: ['AI: [Writer - Vòng 1] 🌟 Bạn đã bao giờ cảm thấy tuyệt vọng vì làn da không đều màu và thâm nám sau mụn chưa? 🌟…']
    content_hien_tai: 🌟 Bạn đã bao giờ cảm thấy tuyệt vọng vì làn da không đều màu và thâm nám sau mụn chưa? 🌟  Herbio Serum Vitamin…
    so_vong_viet: 1

Bước 5 ▶ danh_gia_content
    phan_hoi_danh_gia: Có thể thêm một chút emoji để tăng sự gần gũi và thân thiện. Giọng văn đã gần gũi nhưng có thể thêm một chút c…
    da_hoan_thanh: True
    diem_cao_nhat: 8
    content_final: 🌟 Bạn đã bao giờ cảm thấy tuyệt vọng vì làn da không đều màu và thâm nám sau mụn chưa? 🌟  Herbio Serum Vitamin…

Luồng: START → supervisor → nghien_cuu_context → supervisor → viet_content → danh_gia_content → END
Số lần mỗi node chạy: supervisor ×2, nghien_cuu_context ×1, viet_content ×1, danh_gia_content ×1
```

