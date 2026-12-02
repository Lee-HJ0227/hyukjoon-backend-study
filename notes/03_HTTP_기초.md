# HTTP 기초 (요청 · 응답 · 메서드 · 상태 코드)

## 한 줄 정의
- **HTTP**: 프로그램끼리 데이터를 주고받는 약속. 요청 하나에 응답 하나가 짝
- **클라이언트**: 요청을 보내는 쪽 (브라우저, 프론트 화면, curl)
- **서버**: 요청을 받아 처리하고 응답을 돌려주는 쪽 ← 내가 만들 것
- **JSON**: `{"이름": 값}` 모양의 데이터 글자 형식 (Python dict와 비슷)

## 요청과 응답의 구조
| 요청 | 예 |
|---|---|
| 메서드 | `POST` |
| 경로 | `/api/tasks` |
| 헤더 | `Authorization: Bearer <토큰>` |
| 본문 | `{"name": "清掃", "sort_order": 4}` |

| 응답 | 예 |
|---|---|
| 상태 코드 | `201` |
| 헤더 | `Content-Type: application/json` |
| 본문 | `{"task_id": 5, "name": "清掃", "sort_order": 4}` |

응답 모양 (`curl -i`):

    HTTP/1.1 200 OK            ← 상태 줄 (버전 / 코드 / 설명)
    Content-Type: text/plain   ← 헤더 (한 줄에 하나, "이름: 값")
    ...
                               ← 빈 줄 = 헤더와 본문의 경계
    (본문)

## 메서드와 SQL
| 메서드 | 뜻 | SQL |
|---|---|---|
| GET | 읽기 | SELECT |
| POST | 새로 만들기 | INSERT |
| PATCH | 일부 수정 | UPDATE |
| DELETE | 삭제 | DELETE |

## 상태 코드
| 코드 | 뜻 | 이 프로젝트 예 |
|---|---|---|
| 200 | 성공, 본문 있음 | GET /api/tasks, PATCH |
| 201 | 새로 만들었음 | POST /api/tasks |
| 204 | 성공, 본문 없음 | DELETE /api/tasks/{task_id} |
| 400 | 규칙상 안 됨 | register에서 초대 코드가 틀림 (INVALID_CODE) |
| 401 | 로그인 안 됨 / 토큰 문제 | 토큰 없이 요청 |
| 404 | 그 경로(또는 자원)가 없음 | 없는 task_id, 남의 점포 자원 |
| 405 | 경로는 있는데 그 메서드는 안 받음 | `DELETE /api/tasks` (번호 없이) |
| 409 | 이미 있음, 충돌 | 「レジ」 중복 → DB UNIQUE 오류 → TASK_EXISTS |
| 422 | 본문 모양이 틀림 | name 없음, 모르는 필드(store_id 등) |
| 500 | 서버 코드 오류 | 우리 서버에서 나오면 안 됨 |

- 2xx 성공 / 4xx 클라이언트 잘못 / 5xx 서버 잘못

## 이 프로젝트 어디에 쓰이나 (스펙 화면 8085에서 읽은 것)
- `POST /api/tasks`
  - 본문: `name`(필수), `sort_order`(선택, 기본 0)
  - 성공 201 + 만든 업무(task_id, name, sort_order). task_id는 DB가 자동으로 매긴 번호라서 돌려줘야 클라이언트가 안다
  - 실패: 401(토큰 없음), 409(같은 이름), 422(입력 모양 틀림)
- **본문에 store_id가 없다** → 점포는 JWT(토큰)에서 꺼낸다 (공통 규칙). 본문에 store_id를 보내면 422
- `DELETE /api/tasks/{task_id}`
  - `{task_id}` = **경로 매개변수**. 실제 값을 끼워 넣는 자리 → `DELETE /api/tasks/5`
  - 서버가 실행할 SQL: `DELETE FROM tasks WHERE task_id = 5 AND store_id = (토큰의 점포)`
  - 지운 행이 0개면 404, 성공하면 204 (지웠으니 돌려줄 본문이 없음)

## 직접 해 본 것 (curl)
    curl.exe -i http://127.0.0.1:8085/openapi.yaml
    → HTTP/1.1 200 OK, Content-Type: text/plain

- PowerShell에서는 `curl.exe`라고 `.exe`를 붙인다 (`curl`만 쓰면 다른 명령이 실행됨)
- `-i`: 상태 코드와 헤더까지 보여 준다
- `-X 메서드`: 메서드를 바꿔서 보낸다

## 깨 본 결과
| 한 것 | 결과 | 뜻 |
|---|---|---|
| `curl.exe -i http://127.0.0.1:8085/nothing` | `HTTP/1.1 404 Not Found` | 그 경로에 아무것도 없음 |
| `curl.exe -i -X DELETE http://127.0.0.1:8085/openapi.yaml` | `HTTP/1.1 405 Not Allowed` | 경로는 있지만 DELETE는 안 받음 (GET만 받는 경로) |

## 헷갈렸던 것
- `{task_id}`가 무엇을 가리키는지 몰랐다 → 경로 안의 빈칸. 실제 요청에서는 숫자로 바뀐다
- DELETE 성공 코드를 201로 착각 → POST가 201(만들었음), DELETE는 204(본문 없음)
- `text/plain`이 헤더 값인지 몰랐다 → `Content-Type`이 헤더 이름, `text/plain`이 값
- 404와 405의 차이 → 404는 경로가 없음, 405는 경로는 있는데 메서드가 안 됨

## 출처
- HTTP 의미 (메서드 · 상태 코드 표준): https://www.rfc-editor.org/rfc/rfc9110
- 상태 코드 정리 (MDN): https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- curl 옵션: https://curl.se/docs/manpage.html
- OpenAPI 3.1 (스펙 문서 형식): https://spec.openapis.org/oas/v3.1.0