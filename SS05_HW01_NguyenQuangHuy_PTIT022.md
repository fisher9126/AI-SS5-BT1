# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án lựa chọn: **Phương án B**

## 2. Phân tích lý do Phương án B tối ưu nhất

Phương án B là prompt hoàn chỉnh nhất, đáp ứng đầy đủ **5 thành phần cấu trúc Prompt chuẩn** và áp dụng đúng kỹ thuật **Chain-of-thought (CoT)**:

| Thành phần Prompt | Phương án B thể hiện |
|---|---|
| **Vai trò (Role)** | "Java Developer chuyên nghiệp kiêm chuyên gia tài chính" — xác định rõ chuyên môn kép |
| **Ngữ cảnh (Context)** | Cung cấp đầy đủ bối cảnh nghiệp vụ: giảm trừ bản thân 11M, người phụ thuộc 4.4M/người, bảo hiểm 10.5% |
| **Nhiệm vụ (Task)** | Yêu cầu cụ thể: viết class Java tính thuế TNCN lũy tiến |
| **Ràng buộc (Constraint)** | Java 17, kiểu BigDecimal tránh sai số làm tròn, 7 bậc thuế với mức thuế suất cụ thể |
| **Định dạng đầu ra (Format)** | Quy trình CoT 4 bước rõ ràng: phân tích → công thức → dry-run → sinh mã |

**Điểm mạnh cốt lõi của Phương án B:**

- **Áp dụng đúng CoT:** Yêu cầu AI "đừng viết code ngay" mà phải suy luận từng bước trước. Điều này buộc AI phải tư duy có hệ thống, giảm thiểu lỗi logic so với việc sinh code trực tiếp.
- **Dữ liệu đầu vào đầy đủ:** Liệt kê chi tiết 7 bậc thuế với ngưỡng và thuế suất cụ thể — AI không phải tự "đoán" hay lấy từ dữ liệu huấn luyện (có thể lỗi thời hoặc sai).
- **Dry-run với ví dụ cụ thể:** Yêu cầu chạy thử bằng tay với tổng thu nhập 30 triệu, 1 người phụ thuộc — giúp kiểm chứng tính đúng đắn của thuật toán trước khi sinh code.
- **Ràng buộc kỹ thuật chính xác:** Dùng BigDecimal thay vì double/float để tránh sai số làm tròn tiền tệ — đây là best practice trong tính toán tài chính Java.

## 3. Phân tích loại trừ các phương án còn lại

### Phương án A — Loại

> "Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."

**Nhược điểm:**

- **Thiếu hoàn toàn kỹ thuật CoT:** Không yêu cầu AI phân tích từng bước, chỉ yêu cầu "viết hàm" trực tiếp (zero-shot).
- **Không cung cấp dữ liệu bậc thuế:** Phụ thuộc vào dữ liệu huấn luyện của AI về "biểu thuế Việt Nam hiện hành" — có thể lỗi thời, sai ngưỡng hoặc sai thuế suất.
- **Không ràng buộc kỹ thuật:** Không chỉ định kiểu dữ liệu (có thể dùng double gây sai số), không chỉ định phiên bản Java.
- **"Hãy tối ưu nhất" quá mơ hồ:** Tối ưu về gì? Hiệu năng? Độ chính xác? Khả năng bảo trì? AI sẽ tự suy diễn theo hướng không kiểm soát được.
- **Không có vai trò, không có ví dụ kiểm chứng:** Thiếu 4/5 thành phần của một prompt hiệu quả.

### Phương án C — Loại

> "Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."

**Nhược điểm:**

- **Sai trọng tâm — ưu tiên hiệu năng thay vì độ chính xác:** Bài toán tính thuế TNCN cần chính xác tuyệt đối, không cần "cực nhanh". Biểu thuế chỉ có 7 bậc — xử lý song song (parallel stream) là hoàn toàn thừa thãi và phản tác dụng.
- **Nguy cơ lỗi logic nghiêm trọng:** Thuế lũy tiến từng phần yêu cầu tính **tuần tự** từ bậc 1 đến bậc 7. Parallel Stream có thể gây ra kết quả sai do thứ tự xử lý không đảm bảo (race condition trong tính toán lũy tiến).
- **Không áp dụng CoT:** Không yêu cầu phân tích từng bước, chỉ yêu cầu viết code thẳng.
- **Không cung cấp dữ liệu bậc thuế cụ thể:** Giống phương án A, để AI tự đoán.
- **Không ràng buộc kiểu dữ liệu:** Không yêu cầu BigDecimal, có thể sinh code dùng double gây sai số tài chính.

## 4. Mã nguồn Java hoàn chỉnh (sinh từ Prompt Phương án B)

### 4.1. Phân tích xác định thu nhập tính thuế (CoT Bước 1)

```
Thu nhập tính thuế = Tổng thu nhập 
                     - Bảo hiểm bắt buộc (10.5% × Tổng thu nhập)
                     - Giảm trừ bản thân (11,000,000 VND)
                     - Giảm trừ người phụ thuộc (4,400,000 × số người phụ thuộc)

Nếu thu nhập tính thuế < 0 thì thuế = 0.
```

### 4.2. Công thức tính thuế từng bậc (CoT Bước 2)

```
Bậc 1: Thu nhập từ 0 → 5,000,000         → Thuế = phần thuộc bậc × 5%
Bậc 2: Thu nhập từ 5,000,000 → 10,000,000    → Thuế = phần thuộc bậc × 10%
Bậc 3: Thu nhập từ 10,000,000 → 18,000,000   → Thuế = phần thuộc bậc × 15%
Bậc 4: Thu nhập từ 18,000,000 → 32,000,000   → Thuế = phần thuộc bậc × 20%
Bậc 5: Thu nhập từ 32,000,000 → 52,000,000   → Thuế = phần thuộc bậc × 25%
Bậc 6: Thu nhập từ 52,000,000 → 80,000,000   → Thuế = phần thuộc bậc × 30%
Bậc 7: Thu nhập trên 80,000,000              → Thuế = phần thuộc bậc × 35%
```

### 4.3. Dry-run: Tổng thu nhập 30 triệu, 1 người phụ thuộc, không bảo hiểm (CoT Bước 3)

```
Bước 1: Tính bảo hiểm = 0 (đề bài: không bảo hiểm)
Bước 2: Giảm trừ bản thân = 11,000,000
Bước 3: Giảm trừ người phụ thuộc = 4,400,000 × 1 = 4,400,000
Bước 4: Thu nhập tính thuế = 30,000,000 - 0 - 11,000,000 - 4,400,000 = 14,600,000

Bước 5: Tính thuế lũy tiến:
  - Bậc 1: min(14,600,000, 5,000,000) = 5,000,000 × 5%  = 250,000
  - Bậc 2: min(14,600,000 - 5,000,000, 5,000,000) = 5,000,000 × 10% = 500,000
  - Bậc 3: min(14,600,000 - 10,000,000, 8,000,000) = 4,600,000 × 15% = 690,000
  - Bậc 4 trở đi: 0 (đã hết thu nhập tính thuế)

Tổng thuế TNCN = 250,000 + 500,000 + 690,000 = 1,440,000 VND
```

### 4.4. Mã nguồn Java hoàn chỉnh (CoT Bước 4)

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105");

    private static final BigDecimal[][] TAX_BRACKETS = {
        { new BigDecimal("5000000"),  new BigDecimal("0.05") },
        { new BigDecimal("10000000"), new BigDecimal("0.10") },
        { new BigDecimal("18000000"), new BigDecimal("0.15") },
        { new BigDecimal("32000000"), new BigDecimal("0.20") },
        { new BigDecimal("52000000"), new BigDecimal("0.25") },
        { new BigDecimal("80000000"), new BigDecimal("0.30") },
        { null,                       new BigDecimal("0.35") }
    };

    public static BigDecimal calculateTaxableIncome(BigDecimal grossIncome, int dependents, boolean hasInsurance) {
        BigDecimal insurance = hasInsurance
                ? grossIncome.multiply(INSURANCE_RATE).setScale(0, RoundingMode.HALF_UP)
                : BigDecimal.ZERO;

        BigDecimal dependentDeduction = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents));

        BigDecimal taxableIncome = grossIncome
                .subtract(insurance)
                .subtract(PERSONAL_DEDUCTION)
                .subtract(dependentDeduction);

        return taxableIncome.max(BigDecimal.ZERO);
    }

    public static BigDecimal calculateTax(BigDecimal taxableIncome) {
        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal previousLimit = BigDecimal.ZERO;

        for (BigDecimal[] bracket : TAX_BRACKETS) {
            BigDecimal upperLimit = bracket[0];
            BigDecimal rate = bracket[1];

            BigDecimal taxableInBracket;

            if (upperLimit == null) {
                taxableInBracket = taxableIncome.subtract(previousLimit).max(BigDecimal.ZERO);
            } else {
                BigDecimal bracketRange = upperLimit.subtract(previousLimit);
                BigDecimal remainingIncome = taxableIncome.subtract(previousLimit);
                taxableInBracket = remainingIncome.min(bracketRange).max(BigDecimal.ZERO);
            }

            totalTax = totalTax.add(taxableInBracket.multiply(rate).setScale(0, RoundingMode.HALF_UP));

            if (upperLimit != null) {
                previousLimit = upperLimit;
            }

            if (taxableIncome.compareTo(previousLimit) <= 0 && upperLimit != null) {
                break;
            }
        }

        return totalTax;
    }

    public static void main(String[] args) {
        BigDecimal grossIncome = new BigDecimal("30000000");
        int dependents = 1;
        boolean hasInsurance = false;

        BigDecimal taxableIncome = calculateTaxableIncome(grossIncome, dependents, hasInsurance);
        BigDecimal tax = calculateTax(taxableIncome);

        System.out.println("Tong thu nhap:       " + grossIncome + " VND");
        System.out.println("Thu nhap tinh thue:   " + taxableIncome + " VND");
        System.out.println("Thue TNCN phai nop:   " + tax + " VND");
    }
}
```

**Kết quả chạy thử:**
```
Tong thu nhap:       30000000 VND
Thu nhap tinh thue:   14600000 VND
Thue TNCN phai nop:   1440000 VND
```

Kết quả khớp với phép tính dry-run ở Bước 3, xác nhận thuật toán hoạt động chính xác.
