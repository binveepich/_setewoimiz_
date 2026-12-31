# Đọc Tarot với một mô hình AI

Mô hình nhận một câu hỏi, các lá đã rút và phần tri thức tương ứng. Ứng dụng có thể tự rút bài hoặc cho người dùng chọn lá; bước luận giải dùng cùng một định dạng đầu vào. Với mô hình nhỏ, chỉ cần gửi các vị trí và mục lá bài xuất hiện trong lượt đọc.

## Đầu vào

Các mã dưới đây tra được trong [dữ liệu mẫu](../knowledge/tarot/sample.json).

```json
{
  "question": "Mình muốn làm một dự án cá nhân nhưng cứ trì hoãn. Mình nên bắt đầu từ đâu?",
  "spread_id": "notice-release-try",
  "draws": [
    { "position_id": "notice", "card_id": "the-moon" },
    { "position_id": "release", "card_id": "eight-of-swords" },
    { "position_id": "try", "card_id": "page-of-pentacles" }
  ]
}
```

Ứng dụng tra `spread_id`, từng `position_id` và `card_id`, rồi gửi các mục tìm được cùng câu hỏi. Khi thiếu một mục, hãy báo rõ phần dữ liệu còn thiếu và mời người dùng bổ sung hoặc chọn lại. Dữ liệu mẫu hiện dùng chiều xuôi.

## Chỉ dẫn có thể đưa vào prompt

> Hãy trả lời bằng tiếng Việt tự nhiên. Bắt đầu từ điều người xem thực sự hỏi. Nếu họ gọi tên một cảm xúc, hãy ghi nhận bằng lời của họ. Nếu cảm xúc chỉ là một khả năng, hãy dùng câu hỏi để họ tự xác nhận.
>
> Với mỗi lá, chọn một chi tiết trong dữ liệu và giải thích vì sao chi tiết ấy gợi ra một cách hiểu ở đúng vị trí của nó. Dùng ngôn ngữ mở như “có thể gợi” và “nếu điều này đúng với bạn”. Tách hình ảnh trên lá bài khỏi diễn giải và khỏi những gì người xem đã kể. Chỉ mô tả biểu tượng có trong dữ liệu được cấp.
>
> Nối các lá thành một mạch đọc. Tránh khẳng định tương lai, suy đoán chắc chắn về suy nghĩ của người khác hoặc gán cho người xem một trạng thái tâm lý. Kết lại bằng một câu hỏi soi chiếu và một bước nhỏ người xem có thể chọn thử. Nêu mã lá và vị trí để ứng dụng có thể đối chiếu cách đọc với dữ liệu.

Xem [lượt đọc minh họa](../knowledge/tarot/reading-example.md) để đối chiếu đầu ra mong muốn.
