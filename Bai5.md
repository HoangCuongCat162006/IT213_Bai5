# Bài 5: Kiến trúc & Code — Thiết kế Loosely Coupled

## 1. Lớp `FeedbackAnalysisService`

```java
package com.example.service;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.stereotype.Service;

@Service
public class FeedbackAnalysisService {

    private final ChatModel chatModel;

    public FeedbackAnalysisService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public String analyzeFeedback(String feedbackText) {
        ChatResponse response = ChatClient.create(chatModel)
                .prompt()
                .user(feedbackText)
                .call()
                .chatResponse();

        return response.getResult().getOutput().getText();
    }
}
```

## 2. Vì sao inject `ChatModel` là Loosely Coupled?

`ChatModel` là **interface** cung cấp các chức năng chung để giao tiếp với mô hình AI.

Service chỉ phụ thuộc vào interface:

```java
private final ChatModel chatModel;
```

thay vì phụ thuộc trực tiếp vào:

```java
OllamaChatModel
```

hoặc:

```java
OpenAiChatModel
```

Nhờ đó, Service **không cần biết** đang sử dụng Ollama hay OpenAI/OpenRouter.

Khi chuyển từ Ollama sang OpenAI, chỉ cần thay đổi cấu hình hoặc bean được Spring inject, **không cần sửa logic của `FeedbackAnalysisService`**.

Đây chính là tư duy **Programming to Interface**, giúp giảm coupling, dễ bảo trì và dễ mở rộng.

## 3. Xử lý xung đột Bean khi có cả Ollama và OpenAI

Nếu cả hai starter cùng tạo bean `ChatModel`, Spring có thể không biết phải inject bean nào và gây lỗi:

```text
NoUniqueBeanDefinitionException
```

Có hai cách xử lý phổ biến.

### Cách 1: Sử dụng `@Profile`

Tạo bean Ollama chỉ khi chạy profile `local`:

```java
@Bean
@Profile("local")
public ChatModel ollamaChatModel(OllamaChatModel model) {
    return model;
}
```

Tạo bean OpenAI chỉ khi chạy profile `cloud`:

```java
@Bean
@Profile("cloud")
public ChatModel openAiChatModel(OpenAiChatModel model) {
    return model;
}
```

Khi chạy:

```bash
--spring.profiles.active=local
```

→ sử dụng Ollama.

Khi chạy:

```bash
--spring.profiles.active=cloud
```

→ sử dụng OpenAI/OpenRouter.

Đây là cách **phù hợp nhất với bài toán Hybrid AI theo môi trường**.

### Cách 2: Sử dụng `@Primary`

Nếu cả hai bean cùng tồn tại nhưng muốn chọn một bean làm mặc định:

```java
@Bean
@Primary
public ChatModel defaultChatModel() {
    return ollamaChatModel;
}
```

Spring sẽ ưu tiên bean có `@Primary` khi inject `ChatModel`.

Tuy nhiên, cách này phù hợp khi **cả hai model thực sự cần tồn tại cùng lúc**. Với bài toán Local/Cloud theo profile, `@Profile` rõ ràng và dễ quản lý hơn.

## Kết luận

Nên sử dụng:

**`ChatModel` + `@Profile`**

vì:

* Service không phụ thuộc implementation cụ thể.
* Dễ chuyển đổi Ollama ↔ OpenAI/OpenRouter.
* Không cần sửa code nghiệp vụ.
* Tránh lỗi `Ambiguous Bean Definition`.
* Phù hợp với kiến trúc **Loosely Coupled** và mô hình triển khai đa môi trường.