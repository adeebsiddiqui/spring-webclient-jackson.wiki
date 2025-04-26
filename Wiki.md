## Full example of a WebClient usage in Http call

```java
return webClient.get()

                .uri(MY_URI, pathVariable)

                .retrieve()

                .onStatus(

                        HttpStatusCode::is5xxServerError,

                        clientResponse -> clientResponse.bodyToMono(String.class)

                                .defaultIfEmpty(clientResponse.statusCode().toString())

                                .flatMap(errorBody -> Mono.error(new ServiceUnavailableException("Error doing thing: " + errorBody)))

                )

                .bodyToMono(MyResponse.class)

                .retryWhen(Retry

                        .backoff(RETRY_MAX_ATTEMPT, RETRY_DURATION)

                        .filter(throwable -> throwable instanceof ServiceUnavailableException)

                        .onRetryExhaustedThrow((backoff, signal) -> signal.failure())

                )

                .block();
```