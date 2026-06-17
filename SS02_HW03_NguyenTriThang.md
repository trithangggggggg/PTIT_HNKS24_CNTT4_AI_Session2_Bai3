Phần giải thích nguyên lý sinh lỗi ảo giác của AI

Lỗi ảo giác (hallucination) xảy ra khi AI được cung cấp thông tin sai hoặc mang tính dẫn dắt. Trong trường hợp này, prompt đã giả định rằng phương thức StringUtils.hasSpecialCharacters() tồn tại trong Apache Commons Lang. Vì AI có xu hướng dự đoán và hoàn thành theo ngữ cảnh được cung cấp, nó có thể tự tạo ra lời gọi tới phương thức không có thật thay vì kiểm tra xem API đó có thực sự tồn tại hay không. Kết quả là đoạn mã được sinh ra sẽ gây lỗi biên dịch.

Để hạn chế hiện tượng này, cần yêu cầu AI chỉ sử dụng các API chính thức, đã được kiểm chứng và giải thích cơ sở hoặc tài liệu chứng minh phương thức đó thực sự tồn tại.

Prompt tối ưu mới do bạn thiết kế

Hãy viết một hàm Java kiểm tra xem chuỗi đầu vào có chứa ký tự đặc biệt hay không. Chỉ sử dụng các API chính thức của Java hoặc thư viện phổ biến đã được kiểm chứng. Không được tự tạo phương thức không tồn tại. Hãy giải thích ngắn gọn cơ sở sử dụng API đó và chỉ rõ lớp hoặc tài liệu chính thức chứng minh phương thức được sử dụng là có thật. Sau đó viết mã nguồn Java hoàn chỉnh.

Đoạn mã nguồn Java do AI sinh ra
import java.util.regex.Pattern;

public class StringValidator {

    // Chứa ký tự ngoài chữ cái, chữ số và khoảng trắng
    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^a-zA-Z0-9 ]");

    public static boolean hasSpecialCharacters(String input) {
        if (input == null) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(hasSpecialCharacters("Hello123"));   // false
        System.out.println(hasSpecialCharacters("Hello@123"));  // true
        System.out.println(hasSpecialCharacters("Java!"));      // true
    }
}

Cơ sở sử dụng:

Lớp java.util.regex.Pattern là API chính thức của Java.
Phương thức Pattern.compile() dùng để tạo biểu thức chính quy.
Phương thức matcher() tạo đối tượng Matcher.
Phương thức find() kiểm tra xem chuỗi có chứa phần khớp với biểu thức hay không.

Các phương thức trên đều thuộc thư viện chuẩn Java và thực sự tồn tại nên không gây lỗi biên dịch.