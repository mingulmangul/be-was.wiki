## URI

### URI

- Uniform Resource Identifier
- 하나의 리소스를 식별하는 문자열
- 가장 흔한 URI가 URL

### URL

- Uniform Resource Locator
- 인터넷 상에서 특정 리소스의 위치를 식별하는 문자열
- 웹 주소, 링크 등으로 부르기도 한다.

## HTTP Message Syntax

### Header

- start line
- header fields
- CRLF

**request의 start line(request line)**

- request line
  - http method
  - url
  - http version

**response의 start line(status line)**

- status line
  - http version
  - status code
  - status text (상태 코드에 대한 설명)

### Body

- 바디가 있으면 Content-Length 또는 Transfer-Encoding 헤더 필드로 표시해야 한다.

**`Content-Length`**

- 바디에 대한 예상되는 크기 (1*DIGIT)
- Transfer-Encoding와 동시에 사용 불가능하다.

**request**

- 메세지에 바디가 없거나 메세지 바디를 사용하지 않는 HTTP 메소드인 경우, Content-Length 헤더 필드는 포함하면 안 된다. 

**response**

- 1xx, 204(No Content), 304(Not Modified) 응답에는 바디가 없다. (따라서 Content-Length 보내면 안됨)
- 다른 모든 응답에는 바디가 있지만, 길이는 0일 수 있다.

---
> 참고<br>
[RFC 7230](https://datatracker.ietf.org/doc/html/rfc7230)<br>
[MDN web docs - HTTP](https://developer.mozilla.org/ko/docs/Web/HTTP)

