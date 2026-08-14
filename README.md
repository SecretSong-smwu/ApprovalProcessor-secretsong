# ApprovalProcessor-secretsong

SOAR(Security Orchestration, Automation and Response) 워크플로우에서 고위험 이벤트 발생 시 담당자에게 발송된 이메일의 **승인/거부 링크 클릭을 처리**하는 Lambda입니다. API Gateway 뒤에 배치되어 HTTP GET 요청으로 호출되며, Step Functions의 `waitForTaskToken` 패턴으로 일시정지된 실행을 재개시킵니다.

## 동작 방식

1. 담당자가 이메일의 승인(`/approve`) 또는 거부(`/reject`) 링크를 클릭하면 API Gateway를 통해 이 Lambda가 호출됩니다.
2. 쿼리 파라미터로 전달된 Base64 인코딩된 Task Token을 디코딩합니다.
   - Step Functions Task Token은 URL에 그대로 넣으면 깨질 수 있는 특수문자를 포함하므로, 발행 시 Base64로 인코딩해서 전달합니다.
3. 요청 경로가 `/approve`이면 `send_task_success`, `/reject`이면 `send_task_failure`를 호출해 대기 중인 Step Functions 실행을 재개시킵니다.

## 입력 (API Gateway Proxy Event)

```
GET /approve?token=<base64-encoded-task-token>
GET /reject?token=<base64-encoded-task-token>
```

## 출력 예시

```json
{ "statusCode": 200, "body": "승인되었습니다. IP 차단이 진행됩니다." }
```
```json
{ "statusCode": 200, "body": "거부 처리되었습니다." }
```

## 필요 IAM 권한

```json
{
  "Effect": "Allow",
  "Action": ["states:SendTaskSuccess", "states:SendTaskFailure"],
  "Resource": "*"
}
```
> Task Token은 실행마다 동적으로 생성되는 값이라 리소스 레벨로 범위를 제한할 수 없어, AWS 문서에서도 `Resource: "*"`를 권장합니다.

## API Gateway 설정

- REST API, Lambda Proxy integration 필수 (queryStringParameters, path가 event에 그대로 들어와야 함)
- 리소스: `/approve` (GET), `/reject` (GET) → 이 Lambda 연결

## 트러블슈팅 노트

- `AccessDeniedException (states:SendTaskSuccess)`: IAM 정책을 추가해도 즉시 반영되지 않는 **정책 전파 지연**이 원인이었던 사례가 있었음. 몇십 초~1분 후 재시도로 해결.

## 관련 리소스

- 트리거 주체: Step Functions SOAR 워크플로우의 `RequestApproval` state (`sns:publish.waitForTaskToken`)
- 승인 성공 시 다음 단계: [BlockIP-secretsong](../BlockIP-secretsong)

## 기술 스택

Python 3.12 · boto3 · AWS Step Functions · Amazon API Gateway · AWS Lambda
