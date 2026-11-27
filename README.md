# Bài tập: User Flow & Wireframe tính năng "Đặt lại đơn cũ"

## Bước 1: Tính tiền (Ghi chú)

- Tiền món thực tế (đã loại Trà đá hết hàng):
  2 × 48.000đ (Cơm gà, giá mới) + 20.000đ (Nước cam) = **116.000đ**
- Điều kiện giảm phí giao hàng: tiền món ≥ 100.000đ → đơn này đủ điều kiện (116.000đ ≥ 100.000đ) → **giảm 15.000đ** phí giao hàng.
- Phí giao hàng tiêu chuẩn: 22.000đ → sau giảm: 22.000đ − 15.000đ = **7.000đ**.
- **Tổng thanh toán cuối cùng** = 116.000đ (tiền món) + 7.000đ (phí giao hàng sau giảm) = **123.000đ**.

## Bước 2: User Flow (tối đa 6 ô, 1 hình thoi)

\`\`\`mermaid
flowchart TD
    A([Bắt đầu: Nhấn "Đặt lại đơn" trong Lịch sử đơn hàng]) --> B{Món còn hàng?}
    B -- Hết --> C[Loại món khỏi giỏ + hiện thông báo]
    B -- Còn --> D[Giữ nguyên món trong giỏ]
    C --> E[Xem lại giỏ]
    D --> E
\`\`\`

Ghi chú ký hiệu: Oval = Bắt đầu/Kết thúc, Hình chữ nhật = Hành động, Hình thoi = Quyết định, Mũi tên = Luồng đi. Tổng cộng đúng 5 ô (1 oval, 1 hình thoi, 3 hình chữ nhật) — trong giới hạn tối đa 6 ô, 1 hình thoi.

## Bước 3: Wireframe màn hình "Xem lại giỏ" (đen - trắng - xám)

\`\`\`
┌─────────────────────────────────────┐
│  ⟵   Xem lại giỏ                     │
├─────────────────────────────────────┤
│ ⚠ Trà đá đã hết hàng và được gỡ khỏi │
│   giỏ hàng.                          │
├─────────────────────────────────────┤
│ Cơm gà                        x2     │
│   45.000đ  ̶(̶g̶i̶á̶ ̶c̶ũ̶)̶  →  48.000đ     │
│                                       │
│ Nước cam                      x1     │
│   20.000đ                            │
├─────────────────────────────────────┤
│ Tiền món              116.000đ       │
│ Phí giao hàng          22.000đ       │
│ Giảm phí giao hàng     -15.000đ      │
│ ─────────────────────────────────    │
│ Tổng thanh toán        123.000đ      │
├─────────────────────────────────────┤
│  [?] Vì sao có giảm phí giao hàng?   │
├─────────────────────────────────────┤
│   ┌───────────────────────────────┐  │
│   │   Đặt đơn — 123.000đ          │  │  (nút 48x48dp+)
│   └───────────────────────────────┘  │
└─────────────────────────────────────┘
\`\`\`

**Áp dụng nguyên tắc:**
- **#1 (Hiển thị trạng thái hệ thống):** dòng cảnh báo đầu trang báo rõ Trà đá đã bị gỡ; giá Cơm gà hiện cả giá cũ (gạch ngang) và giá mới để khách biết đã thay đổi.
- **#10 (Trợ giúp và tài liệu):** thêm biểu tượng "[?]" cạnh dòng "Giảm phí giao hàng" để khách bấm vào xem giải thích điều kiện giảm phí, không cần tự suy đoán.
- Nút "Đặt đơn" ở đáy màn hình, kích thước tối thiểu 48×48dp, ghi rõ tổng tiền cuối cùng (123.000đ) để khách xác nhận trước khi thanh toán.
