Phân tích Line Coverage vs Branch Coverage

1. Tại sao Line Coverage cao (90%) nhưng vẫn còn nhiều bug logic?

Line Coverage chỉ đo **số dòng mã được thực thi**, không đo **tính đúng đắn của logic**. Một dòng `if (x > 0) return true; else return false;` được coi là "đã cover" chỉ cần chạy qua dòng đó một lần, dù chỉ kiểm tra nhánh `true` mà bỏ qua nhánh `false`. Các lỗi logic nằm ở nhánh chưa được kiểm tra sẽ không bị phát hiện, dẫn đến bug lọt qua staging.

2. Phân biệt Line Coverage và Branch Coverage

| Tiêu chí | Line Coverage | Branch Coverage |
|---|---|---|
| Đo lường | Số dòng code được thực thi / tổng số dòng | Số nhánh (rẽ nhánh) được thực thi / tổng số nhánh |
| Phát hiện | Code chết, hàm chưa gọi | Lỗi logic ở cả nhánh true/false của if, case của switch |
| Mức độ | Thô, dễ đạt 90%+ | Sâu, khó đạt cao hơn |

3. Tại sao Branch Coverage quan trọng hơn?

Branch Coverage buộc phải kiểm tra tất cả các hướng rẽ nhánh của chương trình (if/else, switch, try/catch, toán tử ba ngôi). Nếu chỉ đo Line Coverage, một nhánh `else` bị lãng quên hoàn toàn vẫn cho coverage ảo. Branch Coverage mới đảm bảo mọi ngã rẽ logic đều được kiểm thử.

4. Ví dụ minh họa

Ví dụ 1: Điều kiện if-else (Java)

```java
public String processOrder(double amount) {
    String result;
    if (amount > 100) {
        result = "Discount applied";  
    } else {
        result = "No discount";      
    }
    return result;
}
```

- Line Coverage cao: Test chỉ gọi processOrder(150) → chạy qua dòng 1,3,7 → coverage 3/5 dòng = 60%, nhưng có thể báo cao nếu ghép với code khác.
- Thiếu sót: Nhánh else (dòng 5) chưa bao giờ được kiểm tra → không biết logic "No discount" có đúng không.
- Branch Coverage phát hiện: Yêu cầu test cả processOrder(50) và processOrder(150) → bao phủ cả 2 nhánh.

### Ví dụ 2: Switch-case với điều kiện lồng (JavaScript)

```javascript
function getShippingCost(method, isExpress) {
    let cost = 0;
    if (method === "standard") {        
        cost = 5;
    } else if (method === "air") {    
        cost = 10;
        if (isExpress) {                 
            cost += 5;                  
        }
    } else {                             
        cost = 20;
    }
    return cost;                       
}
```

- Line Coverage cao: Test getShippingCost("standard", false) → chạy dòng 2,3,11 → 3/7 dòng = 42% (báo thấp). Nhưng nếu viết thêm test getShippingCost("air", false) → chạy thêm dòng 4,5,6,11 → 6/7 dòng = 85%.
- Thiếu sót: Dòng 6 if (isExpress) chỉ được chạy nhưng chưa bao giờ vào nhánh true (dòng 7). Lỗi logic ở dòng 7 (cost += 5 chẳng hạn sai công thức) không bị phát hiện. Nhánh else của dòng 9 cũng chưa test.
- Branch Coverage phát hiện: Yêu cầu test đủ:
  - getShippingCost("standard", false) → nhánh standard
  - getShippingCost("air", false) → nhánh air + isExpress = false
  - getShippingCost("air", true) → nhánh air + isExpress = true
  - getShippingCost("ocean", false) → nhánh else
