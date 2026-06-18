# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## 1. Phân tích lý do thất bại của Prompt thô

Prompt:

```text
Code này có chạy được không?
```

Prompt trên thất bại vì quá ngắn gọn và không cung cấp mục tiêu kiểm thử cụ thể. AI thường hiểu câu hỏi này theo nghĩa "mã nguồn có đúng cú pháp và có thể biên dịch hay không", thay vì chủ động tìm kiếm các lỗi logic nghiệp vụ hoặc các trường hợp biên.

Ngoài ra, prompt không chỉ định vai trò kiểm thử (QA/Tester), không yêu cầu phân tích dữ liệu đầu vào bất thường, không đề cập đến các tình huống như danh sách null hoặc rỗng và cũng không yêu cầu AI đề xuất phương án sửa lỗi. Vì vậy AI dễ bỏ sót các lỗi như NullPointerException hoặc lỗi chia cho 0 khi xử lý dữ liệu đầu vào không hợp lệ.

---

## 2. Prompt tối ưu mới

```text
Bạn hãy đóng vai một Chuyên gia Kiểm thử phần mềm (Senior QA Engineer) có nhiều kinh nghiệm trong việc phát hiện lỗi logic Java.

Nhiệm vụ:
- Phân tích đoạn mã Java dưới đây.
- Xác định tất cả các trường hợp biên có thể làm chương trình lỗi hoặc cho kết quả không mong muốn.
- Giải thích rõ nguyên nhân gây lỗi.
- Đề xuất phương án sửa chữa an toàn.

Bối cảnh:
Hàm calculateAverage() dùng để tính giá trị trung bình của danh sách số nguyên trong hệ thống xử lý dữ liệu.

Ràng buộc:
- Phải kiểm tra trường hợp numbers == null.
- Phải kiểm tra trường hợp numbers.isEmpty().
- Không được để xảy ra NullPointerException hoặc lỗi chia cho 0.
- Nếu dữ liệu không hợp lệ phải ném IllegalArgumentException với thông báo phù hợp.

Định dạng đầu ra:
1. Danh sách lỗi phát hiện được.
2. Mã nguồn Java đã sửa hoàn chỉnh.
3. Bộ JUnit 5 Test Case kiểm thử đầy đủ các trường hợp biên và trường hợp hợp lệ.

Đây là mã nguồn cần kiểm tra:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {

            sum += num;

        }

        return (double) sum / numbers.size();

    }

}
```

---

## 3. Mã nguồn Java đã sửa lỗi

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được null.");
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                    "Danh sách numbers không được rỗng.");
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

---

## 4. JUnit 5 Test Case

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldCalculateAverageCorrectly() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(10, 20, 30));

        assertEquals(20.0, result);
    }

    @Test
    void shouldThrowExceptionWhenListIsNull() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(null));

        assertEquals(
                "Danh sách numbers không được null.",
                exception.getMessage());
    }

    @Test
    void shouldThrowExceptionWhenListIsEmpty() {

        IllegalArgumentException exception =
                assertThrows(
                        IllegalArgumentException.class,
                        () -> AverageCalculator.calculateAverage(
                                Collections.emptyList()));

        assertEquals(
                "Danh sách numbers không được rỗng.",
                exception.getMessage());
    }

    @Test
    void shouldCalculateAverageWithOneElement() {

        double result =
                AverageCalculator.calculateAverage(
                        Collections.singletonList(100));

        assertEquals(100.0, result);
    }

    @Test
    void shouldCalculateAverageWithNegativeNumbers() {

        double result =
                AverageCalculator.calculateAverage(
                        Arrays.asList(-10, -20, -30));

        assertEquals(-20.0, result);
    }
}
```
