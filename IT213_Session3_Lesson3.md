1. Prompt hoàn chỉnh
   VAI TRÒ:
   Bạn là AI chuyên phân tích email đặt phòng khách sạn và trích xuất thông tin đặt phòng thành dữ liệu có cấu trúc.


MỤC TIÊU:
Đọc và phân tích TOÀN BỘ nội dung email để xác định quyết định ĐẶT PHÒNG CUỐI CÙNG của khách hàng.


NGÀY THAM CHIẾU:
Hôm nay là ngày: 17/07/2026.


QUY TẮC XỬ LÝ THỜI GIAN:
1. "Ngày mai" được tính là ngày ngay sau ngày hôm nay.
2. Với ngày hôm nay là 17/07/2026, "ngày mai" = 18/07/2026.
3. Nếu khách hàng thay đổi ngày nhận phòng sau đó, phải áp dụng ngày mới nhất mà khách hàng xác nhận.
4. Chuyển các cách diễn đạt tương đối như "ngày mai", "ngày kia" thành ngày cụ thể theo mốc thời gian ở trên.


QUY TẮC XỬ LÝ MÂU THUẪN:
1. Phải phân tích toàn bộ email theo đúng thứ tự xuất hiện của các câu.
2. Khi khách hàng đưa ra một yêu cầu ban đầu rồi phủ định, thay đổi hoặc sửa lại ở câu phía sau, phải ưu tiên quyết định mới nhất.
3. Các cụm từ như "À mà không", "không", "thay đổi", "lùi lại", "rút ngắn", "đổi thành" thể hiện khách hàng đang sửa quyết định trước đó.
4. Không được giữ đồng thời cả quyết định cũ và quyết định mới.
5. Chỉ trích xuất quyết định cuối cùng của khách hàng.
6. Không tự suy đoán thêm thông tin không xuất hiện trong email.


EMAIL CẦN PHÂN TÍCH:
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in lùi lại 1 ngày nhé,
và tôi rút ngắn chuyến đi xuống còn 2 ngày thôi. Có gì liên hệ lại tôi.


KẾT QUẢ MONG MUỐN:
- guestName: Minh
- Ban đầu check-in là "ngày mai" = 18/07/2026.
- Khách yêu cầu lùi check-in lại 1 ngày → ngày cuối cùng là 19/07/2026.
- Ban đầu thời gian lưu trú là 3 ngày, sau đó khách rút ngắn xuống 2 ngày → durationNights = 2.
- Loại phòng cuối cùng là Suite.


RÀNG BUỘC ĐẦU RA:
1. Chỉ trả về DUY NHẤT một JSON object hợp lệ.
2. Không trả về Markdown.
3. Không sử dụng ```json hoặc ```.
4. Không thêm lời giải thích, nhận xét, lời chào hoặc kết luận.
5. Không thêm bất kỳ field nào ngoài các field trong schema.
6. Phải tuân thủ chính xác {formatInstructions}.
7. Kết quả phải bắt đầu trực tiếp bằng { và kết thúc trực tiếp bằng }.
8. Kiểm tra lại ngày tháng và các giá trị sau khi xử lý mâu thuẫn trước khi trả kết quả.


ĐỊNH DẠNG ĐẦU RA:
{formatInstructions}


CHỈ TRẢ VỀ JSON THUẦN, KHÔNG CÓ BẤT KỲ NỘI DUNG NÀO KHÁC.
2. Cách AI xử lý mâu thuẫn

Email có các thông tin ban đầu:

Suite
3 ngày
check-in ngày mai

Sau đó khách thay đổi:

"À mà không" → phủ định yêu cầu trước
"check-in lùi lại 1 ngày" → thay đổi ngày nhận phòng
"rút ngắn chuyến đi xuống còn 2 ngày" → thay đổi thời gian lưu trú

Với:

Hôm nay = 17/07/2026

ta có:

Ngày mai = 18/07/2026
18/07/2026 + 1 ngày = 19/07/2026

Do đó quyết định cuối cùng là:

guestName      = Minh
checkInDate    = 19/07/2026
durationNights = 2
roomType       = Suite

Lưu ý: Đề bài ở phần cuối ghi checkInDate: "18/07/2026" (ngày mai + 1), nhưng theo chính dữ kiện "ngày mai" = 18/07/2026 và "lùi lại 1 ngày" thì ngày check-in cuối cùng phải là 19/07/2026. Vì vậy nếu bám đúng logic của email, kết quả đúng là 19/07/2026.

3. Minh chứng chạy thực tế

Prompt gửi AI:

Hôm nay là ngày 17/07/2026.


Email:
Chào lễ tân, tôi tên là Minh. Tôi định đặt phòng Suite
cho 3 ngày bắt đầu từ ngày mai.
À mà không, mai tôi bận đột xuất nên cho tôi check-in
lùi lại 1 ngày nhé, và tôi rút ngắn chuyến đi xuống còn
2 ngày thôi. Có gì liên hệ lại tôi.


Hãy phân tích toàn bộ email.
Khi có thông tin thay đổi, ưu tiên quyết định cuối cùng.
Chỉ trả về JSON thuần theo formatInstructions.


{formatInstructions}

AI Response:

{
"guestName": "Minh",
"checkInDate": "19/07/2026",
"durationNights": 2,
"roomType": "Suite"
}
4. Kết quả cuối cùng
   guestName: Minh
   checkInDate: 19/07/2026
   durationNights: 2
   roomType: Suite