## SQL_SELECT

- 한줄정리: 테이블내 데이터 선택 밑 읽어오기

## 직접 해 본 것
SELECT name FROM employees WHERE has_qualification AND closing_ok;
 name  
-------
 Aさん
 Bさん
 Cさん
 Pさん
(4 rows)

## 깨 본 결과 
covershift=# SELECT name FROM employees WHERE name = Aさん;
ERROR:  column "aさん" does not exist
LINE 1: SELECT name FROM employees WHERE name = Aさん;
                                                ^
HINT:  Perhaps you meant to reference the column "employees.name".
covershift=# SELECT name FROM employees ORDER BY employee_id WHERE is_regular = true; 
ERROR:  syntax error at or near "WHERE"
LINE 1: SELECT name FROM employees ORDER BY employee_id WHERE is_reg...
                                                        ^
