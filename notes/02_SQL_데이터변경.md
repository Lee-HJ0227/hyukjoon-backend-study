# SQL 데이터 변경 (INSERT · UPDATE · DELETE) 과 트랜잭션

## 한 줄 정의
- **INSERT**: 표에 새 행을 추가한다
- **UPDATE**: 이미 있는 행의 값을 바꾼다
- **DELETE**: 행을 지운다
- **트랜잭션**: 여러 SQL을 한 묶음으로 처리하는 단위. 묶음 전체가 반영되거나(COMMIT), 전체가 취소된다(ROLLBACK)

## 모양
    INSERT INTO 표 (열1, 열2) VALUES (값1, 값2);   -- 열 순서와 값 순서가 짝
    UPDATE 표 SET 열 = 새값 WHERE 조건;            -- SET에는 바꿀 열만
    DELETE FROM 표 WHERE 조건;

    BEGIN;      -- 묶음 시작
    ...
    ROLLBACK;   -- 묶음 안의 변경 전부 취소
    COMMIT;     -- 묶음 안의 변경 확정

- 자동 번호 열(`task_id`)은 INSERT에 넣지 않는다. DB가 sequence에서 받아 매긴다
- 글자 값은 작은따옴표, 숫자는 따옴표 없이
- 표 이름 앞의 `public.`은 스키마 이름. 생략하면 public에서 찾는다

## 이 프로젝트 어디에 쓰이나
- 업무 API(가이드 2단계): POST /api/tasks = INSERT, PATCH = UPDATE, DELETE = DELETE
- 행 하나를 고를 때는 기본 키 + 점포 조건: `WHERE task_id = ? AND store_id = ?` → 남의 점포 자원은 404
- register(가이드 1단계): 5가지 처리를 한 트랜잭션으로. 중간에 실패하면 전부 취소
- 코드 파일 위치: (1단계에서 Repository를 만들면 채울 것)

## 직접 해 본 것 (tasks 표)
    BEGIN;
    INSERT INTO tasks (store_id, name, sort_order) VALUES (1, '清掃', 4);   -- INSERT 0 1 (1행 추가)
    UPDATE tasks SET name = '店内清掃' WHERE task_id = 5;                   -- UPDATE 1 (1행 수정)
    DELETE FROM tasks WHERE task_id = 5;                                    -- DELETE 1 (1행 삭제)
    ROLLBACK;                                                               -- 세 개가 한꺼번에 취소 → 원래 3행

## 깨 본 결과
| 한 것 | 메시지 | 원인 |
|---|---|---|
| 점포 1에 'レジ'를 한 번 더 INSERT | `duplicate key value violates unique constraint "tasks_store_id_name_key"` / `DETAIL: Key (store_id, name)=(1, レジ) already exists.` | `UNIQUE (store_id, name)`: 같은 점포 안에서 같은 이름 금지. API에서는 409 TASK_EXISTS로 돌려준다 |
| WHERE 없이 `UPDATE tasks SET name = 'テスト'` | 위와 같은 UNIQUE 오류, `(1, テスト)` | 모든 행을 바꾸려다 이름이 겹쳐서 DB 규칙이 막았다. 규칙이 없는 열(sort_order 등)이면 전부 바뀐다 |
| 트랜잭션 안에서 오류 뒤 SELECT | `current transaction is aborted, commands ignored until end of transaction block` | 오류가 한 번 나면 그 트랜잭션은 고장 상태. ROLLBACK만 받는다 |
| PowerShell에 `\d tasks` | `'\d' 용어가 ... 인식되지 않습니다` | `\` 명령은 psql 안에서만 쓴다 |

## psql 프롬프트
| 프롬프트 | 뜻 |
|---|---|
| `covershift=#` | 평소 |
| `covershift=*#` | 트랜잭션 안 |
| `covershift=!#` | 트랜잭션 안에서 오류 → ROLLBACK만 가능 |
| `covershift-#` | 문장이 안 끝남 (`;` 대기) |

## 헷갈렸던 것
- `sort_order`에 4를 넣었는데 `task_id`는 5가 됐다 → 4는 sort_order였고, task_id는 자동 번호. 첫 INSERT가 4번을 받은 뒤 ROLLBACK됐는데, **sequence는 ROLLBACK돼도 번호를 되돌리지 않는다**(동시 요청에서 번호가 겹치지 않게). 그래서 id에는 빈 번호가 생길 수 있다 → 개수는 항상 COUNT(*)로
- UPDATE의 SET에 `(store_id, name, sort_order) = ...`처럼 열을 나열하려 했다 → 바꿀 열 하나만 `열 = 값`
- `WHERE name`처럼 조건 없이 끝냈다 → 조건은 `열 = 값`까지 써야 한다
- 행을 고를 조건으로 `name = '清掃'`보다 `task_id = 5`가 안전 → 기본 키는 딱 한 행만 가리킨다. 이름은 다른 점포에 같은 게 있을 수 있다
- 오류 메시지는 `DETAIL` 줄에 정확한 원인이 나온다

## 출처
- INSERT: https://www.postgresql.org/docs/16/sql-insert.html
- UPDATE: https://www.postgresql.org/docs/16/sql-update.html
- DELETE: https://www.postgresql.org/docs/16/sql-delete.html
- BEGIN / ROLLBACK: https://www.postgresql.org/docs/16/sql-begin.html , https://www.postgresql.org/docs/16/sql-rollback.html
- sequence가 ROLLBACK되지 않는 것: https://www.postgresql.org/docs/16/functions-sequence.html
- UNIQUE 제약: https://www.postgresql.org/docs/16/ddl-constraints.html