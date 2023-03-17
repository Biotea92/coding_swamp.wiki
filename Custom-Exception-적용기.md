## ✅ Custom Exception
클라이언트에게 입력값이나 에러에 대해서 혼란을 주지않고 메시지를 Response하기 위해 Custom Exception을 만들게 되었다.  
<br>
가장 먼저 RuntimeException을 상속하는 클래스를 생성해준다.
```java
public abstract class CodingSwampException extends RuntimeException{

    public final Map<String, String> validation = new HashMap<>();

    public CodingSwampException(String message) {
        super(message);
    }

    public CodingSwampException(String message, Throwable cause) {
        super(message, cause);
    }

    public abstract int getStatusCode();

    public void addValidation(String fieldName, String message) {
        validation.put(fieldName, message);
    }
}
```
에러 메시지와 에러코드, validation에 에러 field를 추가해서 클라이언트에게 내려주기로 했다. 

<br>

Exception은 세세하게 나누지 않고 400, 401, 403, 404, 409에 대해서만 추가해주기로 하였다.
대표적으로 401에러는 커스텀 Exception을 상속해서 만들어주었다. 

```java
public class UnauthorizedException extends CodingSwampException {

    private static final String MESSAGE = "인증되지 않은 사용자입니다.";

    public UnauthorizedException() {
        super(MESSAGE);
    }

    public UnauthorizedException(String fieldName, String message) {
        super(MESSAGE);
        addValidation(fieldName, message);
    }

    @Override
    public int getStatusCode() {
        return 401;
    }
}

```

## ✅ AdviceController
이제 만약 에러를 터트린다면 클라이언트에게 에러 메시지를 Response하는 컨트롤러를 만들어주었다. 

```java
@Slf4j
@RestControllerAdvice
public class CommonControllerAdvice {

    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler({
            BindException.class,
            MethodArgumentNotValidException.class
    })
    public ErrorResponse invalidRequestHandler(BindException e) {
        ErrorResponse errorResponse = ErrorResponse.builder()
                .code("400")
                .message("잘못된 요청입니다.")
                .build();

        for (FieldError fieldError : e.getFieldErrors()) {
            errorResponse.addValidation(fieldError.getField(), fieldError.getDefaultMessage());
        }

        log.info("BindException", e);

        return errorResponse;
    }

    @ExceptionHandler(CodingSwampException.class)
    public ResponseEntity<ErrorResponse> codingSwampException(CodingSwampException e) {
        int statusCode = e.getStatusCode();

        ErrorResponse body = ErrorResponse.builder()
                .code(String.valueOf(statusCode))
                .message(e.getMessage())
                .validation(e.getValidation())
                .build();

        log.info("CodingSwampException", e);

        return ResponseEntity
                .status(statusCode)
                .body(body);
    }

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<ErrorResponse> handleInternalServerError(RuntimeException e) {

        ErrorResponse body = ErrorResponse.builder()
                .code("500")
                .message(e.getMessage())
                .build();

        log.info("RuntimeException ", e);

        return ResponseEntity
                .status(INTERNAL_SERVER_ERROR)
                .body(body);
    }
}

```
Custom Exception에 대해서 예외가 발생하면 모두 이 컨트롤러에서 처리될 것이다.  
또한 validation에서 에러가 발생하는 경우에도 처리 될 수 있도록 했고,  
하지만 처리해주지않은 Runtime Exception이 발생하면 500에러코드와 함께 메시지를 출력 해줄 수 있도록 처리했다.
