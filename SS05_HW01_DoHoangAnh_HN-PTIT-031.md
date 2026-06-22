# BÀI TẬP 1: Phân tích và Lựa chọn

## Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought

---

## 1. Đáp án lựa chọn

**Chọn phương án B.**

Phương án B là Prompt tối ưu nhất vì chỉ rõ vai trò, nhiệm vụ, dữ liệu nghiệp vụ, ràng buộc kỹ thuật, quy trình kiểm tra từng bước và định dạng đầu ra. Các bậc thuế trong bài làm này được áp dụng theo **bảng giả định của đề bài**.

---

## 2. Phân tích lý do chọn phương án B

### 2.1. Phù hợp kỹ thuật suy luận theo các bước

Bài toán thuế TNCN có nhiều bước phụ thuộc nhau. Nếu sai từ bước xác định thu nhập tính thuế thì toàn bộ số thuế cuối cùng sẽ sai. Phương án B yêu cầu AI thực hiện theo trình tự rõ ràng:

1. Xác định thu nhập tính thuế sau khi trừ giảm trừ bản thân, giảm trừ người phụ thuộc và bảo hiểm.
2. Tách từng phần thu nhập vào đúng bậc thuế lũy tiến.
3. Chạy thử bằng tay với số liệu cụ thể để kiểm tra ranh giới và kết quả.
4. Chỉ sinh mã Java sau khi đã có phân tích và kết quả kiểm chứng.

Trình tự này giúp người dùng đối chiếu được phép tính ở từng giai đoạn, hạn chế lỗi nhảy bậc thuế, tính toàn bộ thu nhập ở một mức thuế hoặc sai số khi xử lý tiền tệ.

### 2.2. Đủ 5 thành phần của một Prompt hiệu quả

| Thành phần | Thể hiện trong phương án B                             | Ý nghĩa                                                        |
| ---------- | ------------------------------------------------------ | -------------------------------------------------------------- |
| Vai trò    | Java Developer chuyên nghiệp kiêm chuyên gia tài chính | Hướng AI vừa chú ý kỹ thuật Java vừa bám đúng logic tài chính. |
| Mục tiêu   | Viết class Java tính thuế TNCN lũy tiến                | Xác định sản phẩm cần tạo là mã nguồn Java hoàn chỉnh.         |
| Ngữ cảnh   | Các khoản giảm trừ và 7 bậc thuế giả định              | Cung cấp đầy đủ dữ liệu để AI không tự suy đoán quy tắc.       |
| Ràng buộc  | Java 17, `BigDecimal`, giữ đúng bậc thuế               | Ngăn sai số do `double` và bảo đảm tương thích kỹ thuật.       |
| Định dạng  | Phân tích, công thức, dry-run rồi mới viết code        | Giúp đầu ra có thể kiểm tra trước khi đưa vào chương trình.    |

### 2.3. Kiểm chứng bằng dry-run

Với ví dụ trong Prompt B:

- Tổng thu nhập: `30.000.000 VND`
- Người phụ thuộc: `1`
- Không bảo hiểm: `0 VND`
- Giảm trừ bản thân: `11.000.000 VND`
- Giảm trừ người phụ thuộc: `4.400.000 VND`

Thu nhập tính thuế:

```text
30.000.000 - 11.000.000 - 4.400.000 - 0
= 14.600.000 VND
```

Thuế lũy tiến:

```text
5.000.000 x 5% = 250.000 VND
5.000.000 x 10% = 500.000 VND
4.600.000 x 15% = 690.000 VND

Tổng thuế = 1.440.000 VND
```

Kết quả dry-run là `1.440.000 VND`. Đây là mốc đối chiếu để kiểm tra mã Java sau khi sinh.

---

## 3. Lý do loại trừ các phương án còn lại

### Phương án A

> "Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."

Phương án A quá chung chung. Prompt không nêu rõ các mức giảm trừ, không đưa bậc thuế cụ thể, không yêu cầu `BigDecimal`, không có ví dụ kiểm thử và cũng không quy định định dạng đầu ra. AI có thể tự giả định dữ liệu, dùng `double` gây sai số tiền tệ hoặc áp dụng nhầm ranh giới giữa các bậc thuế.

### Phương án C

> "Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."

Phương án C tập trung sai trọng tâm. Tính thuế TNCN chỉ có số lượng bậc thuế cố định, nên hiệu năng không phải vấn đề chính; tính đúng nghiệp vụ và tránh sai số mới quan trọng. `Stream API` song song không giúp xử lý tốt hơn ranh giới thuế, còn có thể làm mã nguồn khó đọc, khó kiểm tra và không cần thiết cho một phép tính nhỏ.

---

## 4. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public final class PersonalIncomeTaxCalculator {

    private static final BigDecimal ZERO = BigDecimal.ZERO;

    private static final BigDecimal PERSONAL_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    private static final BigDecimal[] BRACKET_AMOUNTS = {
            new BigDecimal("5000000"),
            new BigDecimal("5000000"),
            new BigDecimal("8000000"),
            new BigDecimal("14000000"),
            new BigDecimal("20000000"),
            new BigDecimal("28000000")
    };

    private static final BigDecimal[] TAX_RATES = {
            new BigDecimal("0.05"),
            new BigDecimal("0.10"),
            new BigDecimal("0.15"),
            new BigDecimal("0.20"),
            new BigDecimal("0.25"),
            new BigDecimal("0.30")
    };

    private static final BigDecimal HIGHEST_TAX_RATE =
            new BigDecimal("0.35");

    private PersonalIncomeTaxCalculator() {
    }

    public static BigDecimal calculateTax(
            BigDecimal grossIncome,
            int dependentCount,
            boolean hasMandatoryInsurance
    ) {
        validateInput(grossIncome, dependentCount);

        BigDecimal insuranceDeduction = hasMandatoryInsurance
                ? grossIncome.multiply(INSURANCE_RATE)
                : ZERO;

        BigDecimal dependentDeduction = DEPENDENT_DEDUCTION
                .multiply(BigDecimal.valueOf(dependentCount));

        BigDecimal taxableIncome = grossIncome
                .subtract(PERSONAL_DEDUCTION)
                .subtract(dependentDeduction)
                .subtract(insuranceDeduction);

        if (taxableIncome.compareTo(ZERO) <= 0) {
            return ZERO.setScale(0, RoundingMode.HALF_UP);
        }

        return calculateProgressiveTax(taxableIncome)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private static BigDecimal calculateProgressiveTax(
            BigDecimal taxableIncome
    ) {
        BigDecimal remainingIncome = taxableIncome;
        BigDecimal totalTax = ZERO;

        for (int i = 0; i < BRACKET_AMOUNTS.length; i++) {
            if (remainingIncome.compareTo(ZERO) <= 0) {
                return totalTax;
            }

            BigDecimal taxablePart = remainingIncome.min(BRACKET_AMOUNTS[i]);

            totalTax = totalTax.add(
                    taxablePart.multiply(TAX_RATES[i])
            );

            remainingIncome = remainingIncome.subtract(taxablePart);
        }

        if (remainingIncome.compareTo(ZERO) > 0) {
            totalTax = totalTax.add(
                    remainingIncome.multiply(HIGHEST_TAX_RATE)
            );
        }

        return totalTax;
    }

    private static void validateInput(
            BigDecimal grossIncome,
            int dependentCount
    ) {
        if (grossIncome == null || grossIncome.compareTo(ZERO) < 0) {
            throw new IllegalArgumentException(
                    "Tong thu nhap phai la gia tri khong am."
            );
        }

        if (dependentCount < 0) {
            throw new IllegalArgumentException(
                    "So nguoi phu thuoc khong duoc am."
            );
        }
    }

    public static void main(String[] args) {
        BigDecimal tax = calculateTax(
                new BigDecimal("30000000"),
                1,
                false
        );

        System.out.println("Thue TNCN phai nop: "
                + tax.toPlainString() + " VND");
    }
}
```

---

## 5. Kết quả chạy thử

Với dữ liệu:

```text
grossIncome = 30.000.000 VND
dependentCount = 1
hasMandatoryInsurance = false
```

Kết quả in ra:

```text
Thue TNCN phai nop: 1440000 VND
```

Mã nguồn dùng `BigDecimal` để tránh sai số của kiểu số thực `double`. Thuế được tính lần lượt theo từng phần thu nhập thuộc mỗi bậc, bảo đảm đúng nguyên tắc thuế lũy tiến.
