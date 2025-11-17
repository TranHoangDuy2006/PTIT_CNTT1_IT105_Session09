# Xác định kiểu quan hệ và mô tả

## 1. Một sinh viên có một mã sinh viên duy nhất

- **Mối quan hệ:** 1-1 (Một-một)
- **Lý do:** Mỗi sinh viên chỉ có một mã sinh viên duy nhất và mỗi mã sinh viên chỉ thuộc về một sinh viên.
- **Biểu diễn:**
  - SinhVien 1---1 MaSinhVien

## 2. Một khách hàng có thể đặt nhiều đơn hàng

- **Mối quan hệ:** 1-N (Một-nhiều)
- **Lý do:** Một khách hàng có thể có nhiều đơn hàng, nhưng mỗi đơn hàng chỉ thuộc về một khách hàng.
- **Biểu diễn:**
  - KhachHang 1---N DonHang

## 3. Một sinh viên có thể học nhiều môn học, và mỗi môn học có nhiều sinh viên

- **Mối quan hệ:** N-N (Nhiều-nhiều)
- **Lý do:** Một sinh viên có thể đăng ký nhiều môn học, và mỗi môn học có thể có nhiều sinh viên tham gia.
- **Biểu diễn:**
  - SinhVien N---N MonHoc
  - (Cần bảng trung gian: DangKy)

### Sơ đồ mô tả quan hệ N-N

SinhVien N---< DangKy >---N MonHoc
