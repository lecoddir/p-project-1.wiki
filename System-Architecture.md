# 시스템 구조

```mermaid
flowchart LR
  U["브라우저 · React Flow"] -->|HTTPS| N["Nginx"]
  N -->|Unix 소켓| A["FastAPI · 계정과 소유권 검사"]
  A --> B["답변 생성 · SSE"]
  B -->|완성된 문답| G["GASP · 검색과 관계 판단"]
  B --> O["OpenAI Responses API"]
  G --> O
  G --> E["로컬 E5 ONNX"]
  A --> S["SQLite · 첨부 저장소"]
  G --> S
```

1. 브라우저가 질문을 보내면 서버는 인증 세션·대화 소유권·일일 이용량·비용 예약을 확인한다. 답변 스트림이 끝나면 완성된 문답을 저장한다.
2. 관계 작업은 같은 세션의 원문·조건 원장·선행 예측 그래프에서 후보를 만들고 구조화된 의미 판단을 요청한다. 검증된 부모나 보류·오류 상태를 저장한다. 사용자가 확정한 부모는 잠긴다.
3. 화면은 노드와 간선, 검색 결과와 해당 원문을 연결한다. 첨부파일은 문답에 연결해 저장하며 다운로드에도 소유권을 검사한다.
4. NCP 운영 환경에서는 Nginx가 TLS를 종료한다. FastAPI는 제한된 Unix 소켓을 사용하고, Linux 자식 작업은 위임한 cgroup v2에서 종료를 확인한다. SQLite와 업로드는 식별 가능한 별도 볼륨에 둔다.

NCP 한국 VPC의 Ubuntu 24.04에서 비특권 FastAPI 프로세스를 실행한다. 서버는 Intel Xeon Gold 5220 기반 2 vCPU와 메모리 8GB, 기본 SSD 50GB를 사용한다. 별도 데이터 SSD 20GB에 SQLite와 첨부를 보존한다. 고정 E5 ONNX는 CPU에서 실행하고, 답변과 관계 판단은 OpenAI Responses API의 Standard 처리를 사용한다. 공인 IP의 HTTPS와 재시작 후 저장 상태는 합성 계정으로 검증했다.
