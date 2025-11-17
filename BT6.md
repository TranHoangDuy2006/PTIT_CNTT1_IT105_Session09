# Chuẩn hóa dữ liệu đến 3NF

## Dữ liệu ban đầu chưa chuẩn hóa

| Mã hóa đơn | Tên khách hàng | Số điện thoại | Danh sách sản phẩm      | Tổng tiền |
|------------|----------------|---------------|------------------------|-----------|
| HD001      | An             | 0912345678    | Bút bi, Vở, Thước      | 50,000    |
| HD002      | Bình           | 0987654321    | Sách, Bút chì          | 80,000    |

---

## Bước 1: Chuẩn hóa 1NF

- Tách các giá trị lặp trong "Danh sách sản phẩm" thành từng dòng riêng biệt.

| Mã hóa đơn | Tên khách hàng | Số điện thoại | Sản phẩm  | Tổng tiền |
|------------|----------------|---------------|-----------|-----------|
| HD001      | An             | 0912345678    | Bút bi    | 50,000    |
| HD001      | An             | 0912345678    | Vở        | 50,000    |
| HD001      | An             | 0912345678    | Thước     | 50,000    |
| HD002      | Bình           | 0987654321    | Sách      | 80,000    |
| HD002      | Bình           | 0987654321    | Bút chì   | 80,000    |

- **PK:** (Mã hóa đơn, Sản phẩm)

---

## Bước 2: Chuẩn hóa 2NF

- Tách thông tin khách hàng ra bảng riêng (vì mỗi khách hàng có thể có nhiều hóa đơn).

### Bảng Hóa đơn

| Mã hóa đơn (PK) | Tổng tiền |
|-----------------|-----------|
| HD001           | 50,000    |
| HD002           | 80,000    |

### Bảng Khách hàng

| Số điện thoại (PK) | Tên khách hàng |
|--------------------|----------------|
| 0912345678         | An             |
| 0987654321         | Bình           |

### Bảng Chi tiết hóa đơn

| Mã hóa đơn (FK) | Sản phẩm  |
|-----------------|-----------|
| HD001           | Bút bi    |
| HD001           | Vở        |
| HD001           | Thước     |
| HD002           | Sách      |
| HD002           | Bút chì   |

- **PK:** (Mã hóa đơn, Sản phẩm)
- **FK:** Mã hóa đơn tham chiếu bảng Hóa đơn

---

## Bước 3: Chuẩn hóa 3NF

- Tách bảng Sản phẩm riêng nếu cần quản lý thêm thông tin sản phẩm.

### Bảng Sản phẩm

| Tên sản phẩm (PK) |
|-------------------|
| Bút bi            |
| Vở                |
| Thước             |
| Sách              |
| Bút chì           |

### Bảng Chi tiết hóa đơn (cập nhật)

| Mã hóa đơn (FK) | Tên sản phẩm (FK) |
|-----------------|-------------------|
| HD001           | Bút bi            |
| HD001           | Vở                |
| HD001           | Thước             |
| HD002           | Sách              |
| HD002           | Bút chì           |

---

**Tóm tắt:**

- Các bảng sau chuẩn hóa: Hóa đơn, Khách hàng, Sản phẩm, Chi tiết hóa đơn.
- Ghi rõ PK (khóa chính) và FK (khóa ngoại) ở từng bảng.
