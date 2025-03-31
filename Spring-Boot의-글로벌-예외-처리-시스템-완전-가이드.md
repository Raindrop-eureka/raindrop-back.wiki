# Spring Boot의 글로벌 예외 처리 시스템 완전 가이드

예외 처리는 모든 애플리케이션에서 중요한 부분이지만, 특히 웹 애플리케이션에서는 사용자에게 적절한 오류 메시지를 반환하기 위해 더욱 중요합니다. Spring Boot에서는 이러한 예외 처리를 체계적으로 할 수 있는 다양한 기능을 제공합니다. 이 글에서는 예제 코드를 통해 Spring Boot에서의 글로벌 예외 처리 시스템을 처음부터 끝까지 상세히 설명하겠습니다.

## 1. 예외 처리의 기본 개념

예외 처리는 프로그램 실행 중 발생하는 예외적인 상황을 다루는 메커니즘입니다. 웹 애플리케이션에서는 이런 예외 상황이 발생했을 때:

1. 적절한 HTTP 상태 코드를 반환해야 합니다.
2. 클라이언트에게 이해하기 쉬운 오류 메시지를 제공해야 합니다.
3. 개발자가 문제를 분석할 수 있도록 로그를 남겨야 합니다.

Spring Boot는 이러한 요구사항을 충족시키기 위한 강력한 예외 처리 메커니즘을 제공합니다.

## 2. 예외 클래스 계층 구조

제공된 코드에서는 다음과 같은 예외 클래스 계층 구조를 볼 수 있습니다:

```
RuntimeException
└── BusinessException (기본 비즈니스 예외)
    ├── ResourceNotFoundException (리소스를 찾을 수 없는 예외)
    └── UnauthorizedException (인증이 필요한 예외)
```

이러한 계층 구조는 예외를 카테고리별로 분류하고 처리하는 데 도움이 됩니다.

### 2.1 BusinessException

`BusinessException`은 모든 비즈니스 로직 관련 예외의 기본 클래스입니다:

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}
```

이 클래스는 단순히 메시지를 받아 `RuntimeException`에 전달합니다. `RuntimeException`을 상속받았기 때문에 예외 발생 시 메소드 시그니처에 `throws` 절을 명시할 필요가 없습니다.

### 2.2 ResourceNotFoundException

`ResourceNotFoundException`은 요청된 리소스(예: 데이터베이스 레코드)를 찾을 수 없을 때 발생하는 예외입니다:

```java
public class ResourceNotFoundException extends BusinessException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

이 예외는 HTTP 404 (Not Found) 상태와 연관됩니다.

### 2.3 UnauthorizedException

`UnauthorizedException`은 인증이 필요한 리소스에 접근할 때 발생하는 예외입니다:

```java
public class UnauthorizedException extends BusinessException {
    public UnauthorizedException(String message) {
        super(message);
    }
}
```

이 예외는 HTTP 401 (Unauthorized) 상태와 연관됩니다.

## 3. 오류 코드 관리 (ErrorCode)

예외와 함께 표준화된 오류 코드를 사용하면 클라이언트가 오류를 더 쉽게 처리할 수 있습니다. `ErrorCode` enum은 이러한 오류 코드를 정의합니다:

```java
@Getter
public enum ErrorCode {
    // 공통 에러
    INVALID_INPUT_VALUE(HttpStatus.BAD_REQUEST, "E001", "잘못된 입력값입니다"),
    RESOURCE_NOT_FOUND(HttpStatus.NOT_FOUND, "E002", "리소스를 찾을 수 없습니다"),
    UNAUTHORIZED(HttpStatus.UNAUTHORIZED, "E003", "인증이 필요합니다"),

    // 메시지 관련 에러
    SCENE_NOT_FOUND(HttpStatus.NOT_FOUND, "M001", "해당 씬을 찾을 수 없습니다"),
    NO_MESSAGES_FOUND(HttpStatus.NOT_FOUND, "M002", "해당 씬에 메시지가 없습니다"),
    SCENE_OWNER_MISMATCH(HttpStatus.FORBIDDEN, "M003", "씬의 소유자가 아닙니다");

    private final HttpStatus status;
    private final String code;
    private final String message;

    ErrorCode(HttpStatus status, String code, String message) {
        this.status = status;
        this.code = code;
        this.message = message;
    }
}
```

각 `ErrorCode`는 다음과 같은 정보를 포함합니다:

1. **HTTP 상태 코드**: 이 오류에 적합한 HTTP 응답 상태 (예: 400, 401, 404)
2. **코드**: 오류를 식별하는 고유한 코드 (예: "E001", "M001")
3. **메시지**: 사용자에게 표시할 기본 오류 메시지

`@Getter` 어노테이션은 Lombok 라이브러리의 일부로, 각 필드에 대한 getter 메소드를 자동으로 생성합니다.

## 4. API 응답 형식 (ApiResponse)

코드에는 직접 나와있지 않지만, 예외 처리기에서 사용되는 `ApiResponse` 클래스가 있습니다. 이 클래스는 클라이언트에게 일관된 형식의 응답을 제공하는 데 사용됩니다. 일반적으로 다음과 같은 구조를 가집니다:

```java
@Getter
@Setter
@Builder
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;
    private LocalDateTime timestamp;

    // 성공 응답 생성 메서드
    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
                .success(true)
                .message("Success")
                .data(data)
                .timestamp(LocalDateTime.now())
                .build();
    }

    // 실패 응답 생성 메서드
    public static <T> ApiResponse<T> error(String message) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(message)
                .data(null)
                .timestamp(LocalDateTime.now())
                .build();
    }
}
```

이 클래스는 다음과 같은 특징을 가집니다:

1. **제네릭**: `<T>` 타입의 데이터를 포함할 수 있습니다.
2. **Builder 패턴**: `@Builder` 어노테이션을 통해 빌더 패턴을 사용할 수 있습니다.
3. **정적 팩토리 메소드**: `success()`와 `error()` 메소드를 통해 응답 객체를 쉽게 생성할 수 있습니다.

예를 들어, 성공 응답은 다음과 같은 JSON 형식으로 변환됩니다:

```json
{
  "success": true,
  "message": "Success",
  "data": { ... },
  "timestamp": "2023-06-02T15:30:45.123"
}
```

오류 응답은 다음과 같습니다:

```json
{
  "success": false,
  "message": "해당 씬을 찾을 수 없습니다",
  "data": null,
  "timestamp": "2023-06-02T15:30:45.123"
}
```

## 5. 글로벌 예외 처리기 (GlobalExceptionHandler)

글로벌 예외 처리기는 Spring Boot 애플리케이션에서 발생하는 모든 예외를 중앙에서 처리하는 컴포넌트입니다:

```java
@Slf4j
@RestControllerAdvice(annotations = {RestController.class}, basePackageClasses = {MessageController.class, SceneController.class, UserController.class})
public class GlobalExceptionHandler {

    // BusinessException 처리
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ApiResponse<Void>> handleBusinessException(BusinessException e) {
        log.error("BusinessException: {}", e.getMessage());
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error(e.getMessage()));
    }

    // ResourceNotFoundException 처리
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleResourceNotFoundException(ResourceNotFoundException e) {
        log.error("ResourceNotFoundException: {}", e.getMessage());
        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(e.getMessage()));
    }

    // UnauthorizedException 처리
    @ExceptionHandler(UnauthorizedException.class)
    public ResponseEntity<ApiResponse<Void>> handleUnauthorizedException(UnauthorizedException e) {
        log.error("UnauthorizedException: {}", e.getMessage());
        return ResponseEntity
                .status(HttpStatus.UNAUTHORIZED)
                .body(ApiResponse.error(e.getMessage()));
    }

    // 기본 예외 처리
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleAllException(Exception e) {
        log.error("Unhandled exception occurred: ", e);
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("서버 오류가 발생했습니다: " + e.getMessage()));
    }
}
```

이 클래스는 여러 중요한 어노테이션과 메서드를 포함하고 있습니다:

### 5.1 @Slf4j

`@Slf4j`는 Lombok 어노테이션으로, 로깅을 위한 `log` 변수를 자동으로 생성합니다. 이를 사용하여 예외 정보를 로그에 기록할 수 있습니다.

### 5.2 @RestControllerAdvice

`@RestControllerAdvice`는 여러 컨트롤러에 적용되는 전역 예외 처리 및 응답 변환을 제공합니다. 여기서는 세 가지 제한 조건을 설정했습니다:

1. `annotations = {RestController.class}`: `@RestController` 어노테이션이 붙은 클래스에만 적용됩니다.
2. `basePackageClasses = {...}`: 지정된 컨트롤러 클래스가 있는 패키지에만 적용됩니다.

이 설정을 통해 예외 처리의 범위를 필요한 부분으로 제한할 수 있습니다.

### 5.3 @ExceptionHandler

`@ExceptionHandler` 어노테이션은 특정 예외 유형을 처리하는 메서드를 지정합니다. 각 메서드는 다음과 같은 역할을 합니다:

1. **handleBusinessException**: 일반적인 비즈니스 예외를 처리하고 400 (Bad Request) 상태를 반환합니다.
2. **handleResourceNotFoundException**: 리소스를 찾을 수 없는 예외를 처리하고 404 (Not Found) 상태를 반환합니다.
3. **handleUnauthorizedException**: 인증 관련 예외를 처리하고 401 (Unauthorized) 상태를 반환합니다.
4. **handleAllException**: 위의 메서드로 처리되지 않은 모든 예외를 처리하고 500 (Internal Server Error) 상태를 반환합니다.

각 메서드는 예외 정보를 로그에 기록하고, 적절한 HTTP 상태 코드와 오류 메시지가 포함된 `ApiResponse` 객체를 반환합니다.

## 6. 실제 활용 예시

이제 이 예외 처리 시스템이 실제로 어떻게 작동하는지 예시를 통해 살펴보겠습니다:

### 6.1 서비스 계층에서 예외 발생

서비스 계층에서 리소스를 찾지 못했을 때 다음과 같이 예외를 발생시킬 수 있습니다:

```java
@Service
public class SceneService {
    
    @Transactional(readOnly = true)
    public SceneResponse getScene(Long sceneId) {
        Scene scene = sceneMapper.findBySceneId(sceneId);
        if (scene == null) {
            throw new ResourceNotFoundException("해당 씬을 찾을 수 없습니다: " + sceneId);
        }
        
        // 씬 정보 반환 로직
        return SceneResponse.builder()
                .sceneId(scene.getSceneId())
                .theme(scene.getTheme())
                .isMessageVisible(scene.isMessageVisible())
                .ownerSocialId(scene.getUser().getSocialId())
                .build();
    }
}
```

여기서 `ResourceNotFoundException`을 던지면, `GlobalExceptionHandler`의 `handleResourceNotFoundException` 메서드가 이 예외를 처리합니다.

### 6.2 인증 관련 예외 처리

인증이 필요한 작업에서는 다음과 같이 `UnauthorizedException`을 발생시킬 수 있습니다:

```java
@Service
public class MessageService {
    
    @Transactional
    public void deleteMessage(String accessToken, MessageDeleteRequest request) {
        // 액세스 토큰을 이용해 Kakao 사용자 정보 조회
        String socialId = kakaoAuthService.getUserInfo(accessToken).getKakao_account().getEmail();
        
        // 씬 조회
        Scene scene = sceneMapper.findBySceneId(sceneId);
        if (scene == null) {
            throw new ResourceNotFoundException("씬을 찾을 수 없습니다: " + sceneId);
        }
        
        // 씬 소유자 검증
        if (!scene.getUser().getSocialId().equals(socialId)) {
            throw new UnauthorizedException("이 씬의 소유자가 아닙니다");
        }
        
        // 메시지 삭제 로직
        messageMapper.deleteMessage(request.getMessageId());
    }
}
```

여기서 `UnauthorizedException`을 던지면, `GlobalExceptionHandler`의 `handleUnauthorizedException` 메서드가 이 예외를 처리합니다.

## 7. 예외 처리 흐름 이해하기

이제 예외가 발생했을 때의 전체 흐름을 이해해 보겠습니다:

1. **예외 발생**: 서비스나 컨트롤러에서 예외가 발생합니다.
2. **예외 전파**: 발생한 예외는 호출 스택을 따라 전파됩니다.
3. **예외 처리**: `GlobalExceptionHandler`가 예외를 가로채고 적절한 `@ExceptionHandler` 메서드를 호출합니다.
4. **로깅**: 예외 정보가 로그에 기록됩니다.
5. **응답 생성**: `ApiResponse` 객체가 생성되고 적절한 HTTP 상태 코드와 함께 반환됩니다.
6. **클라이언트 수신**: 클라이언트는 일관된 형식의 오류 응답을 받습니다.

이 흐름은 다음과 같은 이점을 제공합니다:

- **중앙 집중화된 예외 처리**: 모든 예외 처리 로직이 한 곳에 있어 유지보수가 쉽습니다.
- **일관된 응답 형식**: 클라이언트는 항상 동일한 형식의 응답을 받습니다.
- **적절한 HTTP 상태 코드**: 각 예외 유형에 맞는 HTTP 상태 코드가 반환됩니다.
- **상세한 로깅**: 개발자가 문제를 분석할 수 있도록 충분한 정보가 로그에 기록됩니다.

## 8. 개선 가능한 부분

현재 구현에서 다음과 같은 부분을 개선할 수 있습니다:

### 8.1 ErrorCode와 예외 클래스 연동

각 예외 클래스가 특정 `ErrorCode`를 포함하도록 개선할 수 있습니다:

```java
public class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;
    
    public BusinessException(String message, ErrorCode errorCode) {
        super(message);
        this.errorCode = errorCode;
    }
    
    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
    
    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

### 8.2 ApiResponse에 코드 필드 추가

클라이언트가 오류 코드를 식별할 수 있도록 `ApiResponse`에 코드 필드를 추가할 수 있습니다:

```java
@Getter
@Setter
@Builder
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private String code; // 추가된 필드
    private T data;
    private LocalDateTime timestamp;
    
    // 성공 응답 생성 메서드
    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
                .success(true)
                .message("Success")
                .code("S000") // 성공 코드
                .data(data)
                .timestamp(LocalDateTime.now())
                .build();
    }
    
    // 실패 응답 생성 메서드 (코드와 함께)
    public static <T> ApiResponse<T> error(String message, String code) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(message)
                .code(code)
                .data(null)
                .timestamp(LocalDateTime.now())
                .build();
    }
    
    // ErrorCode를 직접 사용하는 메서드
    public static <T> ApiResponse<T> error(ErrorCode errorCode) {
        return ApiResponse.<T>builder()
                .success(false)
                .message(errorCode.getMessage())
                .code(errorCode.getCode())
                .data(null)
                .timestamp(LocalDateTime.now())
                .build();
    }
}
```

### 8.3 추가 예외 유형 처리

`GlobalExceptionHandler`에 더 많은 예외 유형을 처리하는 메서드를 추가할 수 있습니다:

```java
// 유효성 검증 예외 처리
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ApiResponse<Void>> handleValidationException(MethodArgumentNotValidException e) {
    String errorMessage = e.getBindingResult().getFieldErrors().stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .collect(Collectors.joining(", "));
    
    log.error("Validation exception: {}", errorMessage);
    
    return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(ApiResponse.error(errorMessage, ErrorCode.INVALID_INPUT_VALUE.getCode()));
}

// 지원하지 않는 HTTP 메소드 예외 처리
@ExceptionHandler(HttpRequestMethodNotSupportedException.class)
public ResponseEntity<ApiResponse<Void>> handleMethodNotAllowedException(HttpRequestMethodNotSupportedException e) {
    log.error("Method not allowed: {}", e.getMessage());
    
    return ResponseEntity
            .status(HttpStatus.METHOD_NOT_ALLOWED)
            .body(ApiResponse.error("지원하지 않는 HTTP 메소드입니다: " + e.getMethod(), "E006"));
}
```

## 9. 예외 처리 모범 사례

Spring Boot에서 예외 처리를 위한 몇 가지 모범 사례를 소개합니다:

### 9.1 구체적인 예외 사용

가능한 한 구체적인 예외 클래스를 사용하세요. 이는 예외 처리를 더 정확하게 할 수 있도록 도와줍니다.

```java
// 좋은 예
throw new ResourceNotFoundException("User not found with ID: " + userId);

// 좋지 않은 예
throw new RuntimeException("User not found");
```

### 9.2 예외 메시지에 충분한 정보 포함

예외 메시지에 문제를 진단하는 데 필요한 충분한 정보를 포함하세요.

```java
// 좋은 예
throw new InvalidRequestException("주문 금액은 0보다 커야 합니다. 현재 값: " + amount);

// 좋지 않은 예
throw new InvalidRequestException("잘못된 금액");
```

### 9.3 민감한 정보 노출 방지

예외 메시지에 패스워드나 개인 정보와 같은 민감한 정보를 포함하지 마세요.

```java
// 좋지 않은 예
throw new AuthenticationException("잘못된 패스워드: " + password);

// 좋은 예
throw new AuthenticationException("인증 정보가 잘못되었습니다");
```

### 9.4 적절한 로깅 레벨 사용

예외의 심각도에 따라 적절한 로깅 레벨을 사용하세요.

```java
// 비즈니스 예외 (예상 가능한 예외)
log.warn("주문 처리 중 예외 발생: {}", e.getMessage());

// 심각한 시스템 예외 (예상치 못한 예외)
log.error("시스템 오류 발생", e);
```

### 9.5 트랜잭션 관리 고려

예외 발생 시 트랜잭션 처리 방식을 고려하세요.

```java
@Transactional(rollbackFor = BusinessException.class)
public void processOrder(OrderRequest request) {
    // 주문 처리 로직
}
```

## 10. 결론

Spring Boot의 글로벌 예외 처리 시스템은 웹 애플리케이션에서 발생하는 다양한 예외를 체계적으로 관리하고 클라이언트에게 일관된 응답을 제공하는 강력한 방법입니다.

이 글에서는 다음과 같은 내용을 다루었습니다:

1. 예외 클래스 계층 구조
2. 오류 코드 관리
3. API 응답 형식
4. 글로벌 예외 처리기
5. 실제 활용 예시
6. 예외 처리 흐름
7. 개선 가능한 부분
8. 예외 처리 모범 사례

이러한 접근 방식을 활용하면 더 견고하고 유지보수가 쉬운 애플리케이션을 구축할 수 있습니다.

예외 처리는 단순히 오류를 잡는 것이 아니라, 사용자 경험을 향상시키고 개발자가 문제를 쉽게 진단할 수 있도록 하는 중요한 요소입니다. 잘 설계된 예외 처리 시스템은 애플리케이션의 품질을 크게 향상시킬 수 있습니다.