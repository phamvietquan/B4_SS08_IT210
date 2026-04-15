# 🔐 BÀI 4 – CROSS-FIELD VALIDATION (MẬT KHẨU KHỚP)

---

# 🧠 PHẦN 1 – PHÂN TÍCH & ĐỀ XUẤT GIẢI PHÁP

## 1. Input / Output

### 🔹 Input:

DTO gồm 3 trường:

* `username`
* `password`
* `confirmPassword`

### 🔹 Output:

* Hợp lệ:

    * password == confirmPassword → PASS
* Không hợp lệ:

    * 2 giá trị không giống nhau → FAIL
    * null → cần xử lý tránh lỗi

---

## 2. Phân tích bài toán

👉 Đây là **Cross-field validation**
→ So sánh **2 field trong cùng 1 object**

⚠️ Không thể dùng:

* `@NotNull`
* `@Size`
* `@NotBlank`

👉 Vì các annotation này chỉ check **từng field riêng lẻ**

---

## 3. Giải pháp 1 – Xử lý trong Controller (if-else)

```java
if (!dto.getPassword().equals(dto.getConfirmPassword())) {
    return "Password không khớp";
}
```

### ❌ Nhược điểm:

* Dễ gây NullPointerException nếu password = null
* Logic nằm trong Controller → vi phạm Clean Code
* Khó tái sử dụng

---

## 4. Giải pháp 2 – Class-Level Custom Validation

### ✅ Ý tưởng:

* Tạo annotation: `@PasswordMatches`
* Gắn lên class DTO
* Validator sẽ nhận toàn bộ object

```java
@PasswordMatches
public class RegisterDTO { ... }
```

---

## 5. Pseudocode

```text
function isValid(object):

    password = object.password
    confirm = object.confirmPassword

    if password == null OR confirm == null:
        return true   // để @NotNull xử lý

    return password.equals(confirm)
```

---

# ⚖️ PHẦN 2 – SO SÁNH GIẢI PHÁP

| Tiêu chí               | Controller (if-else) | Custom Annotation |
| ---------------------- | -------------------- | ----------------- |
| Boilerplate code       | Nhiều                | Ít                |
| Tái sử dụng            | Không                | Có                |
| Clean Code             | ❌ Vi phạm            | ✅ Chuẩn           |
| Separation of Concerns | ❌                    | ✅                 |
| Dễ bảo trì             | ❌                    | ✅                 |

---

## 🎯 Kết luận

👉 Chọn: **Custom Class-Level Validation**

Lý do:

* Tách biệt rõ trách nhiệm
* Tái sử dụng được
* Chuẩn kiến trúc Spring

---

# ⚙️ PHẦN 3 – TRIỂN KHAI

---

## 1. DTO

```java
package com.fintech.wallet.dto;

import com.fintech.wallet.validation.annotation.PasswordMatches;
import jakarta.validation.constraints.NotBlank;

@PasswordMatches
public class RegisterDTO {

    @NotBlank
    private String username;

    @NotBlank
    private String password;

    @NotBlank
    private String confirmPassword;

    // getter setter
}
```

---

## 2. Annotation

```java
package com.fintech.wallet.validation.annotation;

import com.fintech.wallet.validation.validator.PasswordMatchesValidator;
import jakarta.validation.Constraint;
import jakarta.validation.Payload;

import java.lang.annotation.*;

@Constraint(validatedBy = PasswordMatchesValidator.class)
@Target({ ElementType.TYPE })
@Retention(RetentionPolicy.RUNTIME)
public @interface PasswordMatches {

    String message() default "Mật khẩu không khớp";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};
}
```

---

## 3. Validator

```java
package com.fintech.wallet.validation.validator;

import com.fintech.wallet.dto.RegisterDTO;
import com.fintech.wallet.validation.annotation.PasswordMatches;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class PasswordMatchesValidator
        implements ConstraintValidator<PasswordMatches, RegisterDTO> {

    @Override
    public boolean isValid(RegisterDTO dto, ConstraintValidatorContext context) {

        if (dto == null) {
            return true;
        }

        String password = dto.getPassword();
        String confirm = dto.getConfirmPassword();

        // tránh NullPointerException
        if (password == null || confirm == null) {
            return true;
        }

        return password.equals(confirm);
    }
}
```

---

## 4. Controller

```java
@PostMapping("/register")
public String register(@Valid @RequestBody RegisterDTO dto,
                       BindingResult result) {

    if (result.hasErrors()) {
        return result.getAllErrors().toString();
    }

    return "Đăng ký thành công";
}
```

---

# 🔥 BEST PRACTICE

* Class-level annotation dùng cho:

    * So sánh field
    * Logic liên quan nhiều field
* Không xử lý null trong validator
* Dùng `@NotBlank` cho từng field riêng

---

# ✅ KẾT LUẬN CUỐI

* Bài toán yêu cầu **Cross-field validation**
* Giải pháp tốt nhất: **Custom Class-Level Annotation**
* Đảm bảo:

    * Clean Code
    * Tái sử dụng
    * Không lỗi NullPointerException

---
