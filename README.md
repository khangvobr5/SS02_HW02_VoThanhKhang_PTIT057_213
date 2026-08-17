### 1. Tokenization là gì? Vì sao tiếng Việt thường tốn nhiều token hơn tiếng Anh?

**Tokenization** là quá trình chia văn bản đầu vào thành các **token** để mô hình AI có thể xử lý. Token không nhất thiết tương ứng với một từ hoàn chỉnh mà có thể là một từ, một phần của từ, ký tự hoặc cụm ký tự.

Ví dụ đơn giản:

```text
"Hello world"
→ có thể được tách thành một số token nhỏ.
```

Sau khi tokenization, mô hình sẽ xử lý các token này thay vì trực tiếp xử lý câu chữ như con người nhìn thấy.

Tiếng Việt thường có thể tốn nhiều token hơn tiếng Anh trên một số tokenizer của LLM vì dữ liệu huấn luyện và cách tokenizer xây dựng vocabulary thường có mức tối ưu hóa khác nhau cho từng ngôn ngữ. Tiếng Anh có rất nhiều từ và cụm từ xuất hiện thường xuyên nên tokenizer có thể biểu diễn chúng bằng ít token hơn. Trong khi đó, tiếng Việt có dấu, nhiều từ ghép và các cách kết hợp từ đa dạng nên một số từ/cụm từ có thể bị chia thành nhiều token nhỏ hơn.

Tuy nhiên, đây **không phải quy luật tuyệt đối**. Số token thực tế phụ thuộc vào tokenizer và model cụ thể. Trong bài toán này, đề bài đã cho sẵn giả định **8.000 từ tiếng Việt tương đương khoảng 12.000 tokens**, nên ta sử dụng con số 12.000 tokens để tính toán.

---

### 2. Điều gì xảy ra khi gửi toàn bộ tài liệu đến Ollama?

Model Qwen2.5-Coder:7B trong đề bài có **Context Window = 8.192 tokens**.

Trong khi đó:

* Tài liệu: khoảng **12.000 tokens**
* Prompt tóm tắt: còn phát sinh thêm một số tokens
* Context Window: chỉ **8.192 tokens**

Như vậy:

**12.000 > 8.192**

Chưa tính prompt, riêng tài liệu đã vượt giới hạn context khoảng:

**12.000 - 8.192 = 3.808 tokens**

Do đó, nếu gửi toàn bộ tài liệu và prompt trong một request thì request sẽ **vượt quá Context Window** của model.

Context Window có thể hiểu đơn giản là **dung lượng thông tin tối đa mà model có thể nhận và xử lý trong một lần**. Nó bao gồm cả phần input và các token liên quan đến output theo giới hạn của hệ thống.

Khi vượt quá giới hạn, tùy cách cấu hình Ollama/model, request có thể bị từ chối hoặc context có thể bị giới hạn/cắt bớt. Nếu phần tài liệu bị cắt, model sẽ không còn nhìn thấy toàn bộ nội dung.

Hậu quả là bản tóm tắt có thể:

* Bỏ sót nội dung ở đầu hoặc cuối tài liệu.
* Không bao quát được toàn bộ tài liệu.
* Mất mối liên hệ giữa các phần.
* Tóm tắt không chính xác hoặc thiếu ý quan trọng.

Vì vậy, vấn đề ở đây không phải do tài liệu bị lỗi mà do **lượng token đầu vào lớn hơn Context Window mà model có thể xử lý**.

---

### 3. Giải pháp kỹ thuật

#### Giải pháp 1: Chunking + MapReduce

Đây là giải pháp phù hợp nhất khi tài liệu dài hơn Context Window.

Thay vì gửi 12.000 tokens một lần, ta chia tài liệu thành nhiều **chunk** nhỏ, ví dụ mỗi chunk khoảng 3.000–4.000 tokens.

Quy trình có thể thực hiện như sau:

**Bước 1:** Chia tài liệu thành các đoạn nhỏ.

```text
Document
   ↓
Chunk 1
Chunk 2
Chunk 3
Chunk 4
```

**Bước 2:** Cho model tóm tắt từng chunk riêng:

```text
Chunk 1 → Summary 1
Chunk 2 → Summary 2
Chunk 3 → Summary 3
Chunk 4 → Summary 4
```

**Bước 3:** Ghép các bản tóm tắt lại và tiếp tục cho model tóm tắt lần cuối:

```text
Summary 1
Summary 2
Summary 3
Summary 4
       ↓
Final Summary
```

Cách này gọi là **MapReduce summarization**. Ưu điểm là mỗi request đều nằm trong giới hạn Context Window, đồng thời vẫn có thể xử lý toàn bộ tài liệu.

Nhược điểm là cần thực hiện nhiều lần gọi model và có khả năng một số chi tiết bị mất dần qua các lần tóm tắt.

---

#### Giải pháp 2: Tăng Context Window của Ollama

Nếu phần cứng đủ mạnh, có thể cấu hình model sử dụng Context Window lớn hơn thay vì giữ mặc định 8.192 tokens.

Ví dụ có thể cấu hình trong Modelfile theo hướng:

```text
PARAMETER num_ctx 16384
```

Khi đó context được tăng lên **16.384 tokens**, lớn hơn 12.000 tokens của tài liệu trong đề bài.

Tuy nhiên, cần lưu ý rằng tăng Context Window sẽ làm **tăng nhu cầu RAM/VRAM và chi phí tính toán**, đặc biệt khi model phải xử lý context dài. Vì vậy không nên mặc định tăng lên mức rất lớn nếu phần cứng không đáp ứng được.

Ngoài ra, vẫn cần chừa dung lượng cho prompt và phần output. Không nên chỉ tính vừa đủ 12.000 tokens cho tài liệu.

---

### 4. Kết luận

Trong trường hợp này, tài liệu có khoảng **12.000 tokens**, trong khi Context Window chỉ có **8.192 tokens**, nên việc gửi toàn bộ tài liệu trong một request sẽ gây **tràn Context Window**.

Nếu ưu tiên khả năng chạy ổn định trên máy local, em chọn **Chunking + MapReduce** vì không cần tăng yêu cầu phần cứng quá nhiều và vẫn xử lý được toàn bộ tài liệu.

Nếu máy có đủ RAM/VRAM, có thể **tăng `num_ctx` lên 16.384 hoặc cao hơn** để model có thể nhận tài liệu dài hơn trong một lần. Tuy nhiên phải tính cả prompt và output để tránh tiếp tục vượt giới hạn.

Tóm lại, vấn đề cốt lõi là **số token của input phải nằm trong giới hạn Context Window của model**. Khi tài liệu quá dài, cần chia nhỏ tài liệu hoặc tăng Context Window phù hợp thay vì gửi toàn bộ nội dung trong một request.
