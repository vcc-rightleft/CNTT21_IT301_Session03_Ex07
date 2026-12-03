
# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---|---|
| 1 | 10600000 | 10000000 |
| 2 | 11200000 | 10000000 |
| 3 | 11800000 | 10000000 |

Vì sao năm 1 vẫn đúng:

Vì số dư đầu năm thứ nhất bằng số tiền gửi ban đầu.
Từ năm thứ hai, chương trình vẫn tính lãi trên số tiền
gửi ban đầu thay vì số dư của năm trước.

Do đó, chương trình đang tính lãi đơn thay vì lãi kép.

## 2. Phần ghép đúng

    previous = balance_after(principal, rate, years - 1)
    return previous + previous * rate // 100

Tiền lãi phải được tính dựa trên số dư của năm trước.
Kết quả đúng sau 3 năm là 11910160 đồng.

## 3. years = 0 và cơ sở đúng

Khi years = 0, lời gọi tiếp theo của mã cũ là:

    balance_after(principal, rate, -1)

Giá trị years tiếp tục giảm:

    0 -> -1 -> -2 -> -3 -> ...

Điều kiện years == 1 không bao giờ được thỏa mãn,
dẫn đến lỗi RecursionError.

Sửa trường hợp cơ sở:

    if years == 0:
        return principal

Vì sau 0 năm, số dư bằng số tiền gửi ban đầu.

## 4. Chạy tay history(10000000, 6, 2)

| Tầng (years) | Kết quả |
|---|---|
| 0 | [10000000] |
| 1 | None |
| 2 | AttributeError |

Tầng years = 0 trả về danh sách [10000000].

Tầng years = 1 thực hiện:

    return [10000000].append(10600000)

Phương thức append() thêm phần tử vào danh sách
nhưng trả về None.

Do đó, tầng years = 1 trả về None.

Tầng years = 2 tiếp tục gọi append() trên None,
gây ra lỗi AttributeError.

## 5. history sau khi sửa; số lời gọi

    def history(principal, rate, years):
        if years == 0:
            return [principal]

        result = history(principal, rate, years - 1)
        previous = result[-1]
        result.append(previous + previous * rate // 100)

        return result

Độ phức tạp thời gian là O(n^2).

- Độ phức tạp thời gian: O(n).
- Độ phức tạp bộ nhớ phụ: O(n).

## 6. Làm tròn từng năm và làm tròn ở cuối

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---|---|---|---|---|
| 999 đồng | 7% | 2 | 1142 đồng | 1143 đồng |

Cách Làm tròn từng năm.

Năm 1:

    999 + 999 * 7 // 100 = 1068

Năm 2:

    1068 + 1068 * 7 // 100 = 1142

Cách Làm tròn ở cuối.

    999 * 107**2 // 100**2 = 1143

