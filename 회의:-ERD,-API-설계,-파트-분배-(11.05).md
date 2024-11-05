## ERD

### 최종 ERD

<img width="747" alt="ERD1" src="https://github.com/user-attachments/assets/ee04e686-19e6-46af-8146-d64b2e313d8d">

실명/익명의 user를 구분하면서도 정규형을 지키기 위해 다함께 많은 고민의 시간을 보냈다.

### 찐 최종 ERD

<img width="755" alt="ERD2" src="https://github.com/user-attachments/assets/61d82604-f1ef-49f9-964e-95bd68a62963">


특정 세션의 답변들을 조회할 때의 최적화를 위해 다음과 같은 수정 작업을 거쳤다:

- 기존: Reply ⟶ Question ⟶ Session (2번의 조인 필요)
- 수정: Reply ⟶ Session (1번의 조인으로 충분)

## API & Web Socket 설계

### API 설계

- 이미지 관련
    - 이미지 생성 (이미지를 어딘가에 올리고, 그 링크를 응답)
- 회원
    - 로그인
    - 로그아웃
    - 회원가입
- 세션
    - 세션 목록
    - 생성
    - 수정
    - 삭제
    - 세션 단일 조회
        - 세션에 대한 데이터와
        - 질문, 답변만
        - 채팅 주세요… (최신 20개 정도)
- 질문
    - 생성
    - 수정
    - 삭제 → 답변이 있는 경우엔 삭제 불가능
    - 좋아요 토글
- 답변
    - 생성
    - 수정
    - 삭제
    - 좋아요 토글
- 채팅
    - 조회 (아카이빙용)

#### 포맷

```json
{
	"type": "success",
	"data": {
		...
	}
}
```

```json
{
	"type": "fail",
	"error": {
		...
	}
}
```

### Web Socket 설계

- 클라이언트가 서버로부터 특정 이벤트를 받는 것.
    - 근데 예외로, 서버가 클라이언트한테 하나 받음 (채팅 생성)
	```json
	    {
	    	"type": "chat" | "question" | "reply",
	    	"event": {
	    		"type": "create" | "update" | "delete",
	    		"data": {
	    			...
	    		}
	    	}
	    }
	```
- 채팅
- 소켓으로, 질문과 답변에 대한 데이터 변경사항은 소켓으로 제공되어야 한다.
- QnA : 질문과 답변

#### 포맷
(추후 개발 과정에서 더 구체화시킬 예정)

- 서버 → 클라이언트용 chat create
    
    ```json
    {
    	"type": "chat",
    	"event": {
    		"type": "create",
    		"data": {
    			"nickname": "",
    			"body": "content"
    		}
    	}
    }
    ```
    
- 클라이언트 → 서버용 chat create
    
    ```json
    {
    	"type": "chat",
    	"event": {
    		"type": "create",
    		"data": {
    			"create_user_token": "token",
    			"body": "content"
    		}
    	}
    }
    ```
    
- 서버 → 클라이언트용 이벤트
    
    ```json
    {
    	"type": "question",
    	"event": {
    		"type": "create",
    		"data": {
    			//다 주기
    			"question_id": 3,
    			"session_id": "550e8400-e29b-41d4-a716-446655440000",
    			"body": "질문합니다.",
    			"closed": false,
    			"pinned": false,
    			"created_at": "2024-11-05T14:30:22.351Z",
    			"question_like": 100,
    		}
    	}
    }
    ```
    
    ```json
    {
    	"type": "question",
    	"event": {
    		"type": "update",
    		"data": {
    			//다 주기
    		}
    	}
    }
    ```
    
    ```json
    {
    	"type": "question",
    	"event": {
    		"type": "delete",
    		"data": {
    			//question_id만
    		}
    	}
    }
    ```
    
    ```json
    {
    	"type": "reply",
    	"event": {
    		"type": "create",
    		"data": {
    			//다 주기
    		}
    	}
    }
    ```
    
    ```json
    {
    	"type": "reply",
    	"event": {
    		"type": "update",
    		"data": {
    			//다 주기
    		}
    	}
    }
    ```
    
    ```json
    {
    	"type": "reply",
    	"event": {
    		"type": "delete",
    		"data": {
    			//reply_id만
    		}
    	}
    }
    ```

## 파트 분배

story 단위로 분배하기 보단, story 내에서 분배하는 방식을 활용하자.