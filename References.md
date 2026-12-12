# 참고문헌과 기술 출처

| 출처 | 실제 활용 범위 |
|---|---|
| Liang Wang 외, *Multilingual E5 Text Embeddings: A Technical Report* (2024) | 다국어 질문·답변 청크의 밀집 검색. [논문](https://arxiv.org/abs/2402.05672) · [사용 모델](https://huggingface.co/intfloat/multilingual-e5-small) |
| Stephen Robertson, Hugo Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond* (2009) | 한국어 어절·문자 조각과 코드·숫자의 희소 검색. [논문](https://doi.org/10.1561/1500000019) |
| Gordon V. Cormack, Charles L. A. Clarke, Stefan Büttcher, *Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods* (2009) | 네 문답 순위의 결합. [논문](https://doi.org/10.1145/1571941.1572114) |
| Akari Asai 외, *Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection* (ICLR 2024) | 조건부 추가 검증의 비교 배경. 프로젝트는 학습된 반성 토큰 대신 명시적인 오류·모호성 조건을 쓴다. [논문](https://arxiv.org/abs/2310.11511) |

구현 확인에는 [ONNX Runtime](https://onnxruntime.ai/docs/), [React Flow](https://reactflow.dev/), [FastAPI](https://fastapi.tiangolo.com/), [SQLite Backup API](https://www.sqlite.org/backup.html), [OpenAI Responses API](https://developers.openai.com/api/reference/resources/responses/methods/create) 문서를 참조할 수 있다. 이 자료들은 외부 기술의 근거이며, LinkToMap의 성능 수치는 본 프로젝트의 공통 평가와 봉인된 실사용 기록에서 산출했다.
