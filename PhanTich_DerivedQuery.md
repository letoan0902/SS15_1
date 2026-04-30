# Phân Tích Lỗi Derived Query - ProductRepository

## Code gốc (có lỗi)

```java
List<Product> findByCategoryAndPriceLessThan(String category, Double maxPrice);
```

---

## Phần 1 — Phân tích 2 sai sót

### Lỗi 1: `PriceLessThan` → phải là `PriceLessThanEqual`

- `LessThan` sinh ra SQL `price < maxPrice`, tức là chỉ lấy giá **nhỏ hơn** thôi.
- Nhưng đề bài yêu cầu **nhỏ hơn hoặc bằng** → phải dùng `LessThanEqual` (`price <= maxPrice`).
- Nên sản phẩm có giá đúng bằng 10 triệu sẽ bị bỏ sót.

### Lỗi 2: Thiếu điều kiện kiểm tra tồn kho

- Đề bài yêu cầu sản phẩm phải **còn hàng** (`stockQuantity > 0`).
- Nhưng method hiện tại không có điều kiện nào kiểm tra `stockQuantity` cả.
- Nên sản phẩm hết hàng vẫn hiển thị ra cho khách.

---

## Test Case chứng minh

### Dữ liệu mẫu

| id | name | category | price | stockQuantity |
|---|---|---|---|---|
| 1 | iPhone 15 | Điện thoại | 10.000.000 | 5 |
| 2 | Samsung S24 | Điện thoại | 9.500.000 | 0 |
| 3 | Xiaomi 14 | Điện thoại | 8.000.000 | 12 |

**Input:** category = `"Điện thoại"`, maxPrice = `10.000.000`

**Code cũ trả về:** Samsung S24, Xiaomi 14 → **SAI** vì:
- iPhone 15 (giá đúng 10tr, còn hàng) bị loại do dùng `<`
- Samsung S24 (hết hàng) lại hiển thị do thiếu check tồn kho

**Kết quả đúng:** iPhone 15, Xiaomi 14

---

## Phần 2 — Code đã sửa

```java
List<Product> findByCategoryAndPriceLessThanEqualAndStockQuantityGreaterThan(
        String category, Double maxPrice, Integer minStock);
```

Gọi hàm: truyền `minStock = 0` để chỉ lấy sản phẩm còn hàng.
