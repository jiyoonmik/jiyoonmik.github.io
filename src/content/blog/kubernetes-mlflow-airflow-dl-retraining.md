---
title: "모델 재학습 파이프라인 사례 모아보기"
description: "Airflow, MLflow, Kubernetes로 재학습 파이프라인을 구성한 경험을 짧게 정리하고, 국내외 테크 블로그에 공개된 사례들을 오케스트레이션, 학습 실행, 모델 승격, 서빙 전환 기준으로 비교해본 기록."
pubDate: "2026-11-28"
category: "Tech"
draft: true
---
이번 업무에서 Kubernetes 위에 Airflow와 MLflow를 올려 딥러닝 모델의 재학습부터 배포까지 이어지는 흐름을 구성했다. 많이 알려진 조합이지만, 실제 서비스에서 재학습을 언제 돌리는지, 새 모델을 어떤 기준으로 통과시키는지, 서비스 전환은 어떻게 하는지는 팀마다 다를 수밖에 없다. 그리고 워낙 전통적인(?) 조합이라, 새로운 조합과 업계 트렌드는 어떤지 알아야겠다 싶었다. 

그래서 이번 글에서는 내가 구성한 케이스는 짧게 정리하고, 국내외 테크 블로그와 발표 자료로 공개된 사례들을 모아 비교해봤다. 

## 업무로 작업한 구성 요약

역할은 세 도구에 이렇게 나눴다.

- **Airflow**: 데이터 준비, 학습, 평가, 등록, 배포를 태스크로 나누고 순서와 재시도를 관리
- **Kubernetes**: 학습·평가 태스크를 전용 이미지의 파드로 실행하고, 서빙은 Deployment로 유지
- **MLflow**: 학습 실행마다 파라미터·지표·아티팩트를 남기고, Registry에서 모델 버전을 관리

![Airflow DAG가 데이터 준비부터 배포까지 순서를 관리하고, 각 작업은 Kubernetes 파드에서 실행되며, 학습 결과는 MLflow Tracking에, 통과한 모델은 Registry에 기록되어 서빙 Deployment가 champion alias로 읽어가는 구조](../../assets/retraining-pipeline-roles.svg)

흐름은 데이터 준비, 학습, 평가를 거쳐 기준을 통과한 모델만 등록하고 서빙에 반영하는 순서다. 운영 모델을 가리키는 방법으로는 버전 번호를 고정하는 방식과 Registry의 alias를 쓰는 방식이 있다. MLflow 2.9부터 Staging·Production 같은 Stage가 deprecated 되면서, 지금은 alias와 태그로 워크플로를 구성하도록 안내하고 있다.

이 구성을 기준으로 다른 사례를 볼 때 확인하고 싶은 건 네 가지였다. 학습을 어디서 돌리는지, 새 모델을 자동으로 통과시키는지 아니면 사람이 보는지, 새 모델로 넘어가는 순간을 어떻게 기록해두고 다루는지, 그리고 애초에 무엇으로 순서를 잡는지.


| point           |                                |
| --------------- | ------------------------------ |
| 무엇이 순서를 다루나     | Airflow인지, 다른 오케스트레이터인지. 그 이유는 |
| 학습은 어디서 도는지     | Kubernetes 파드인지, 관리형 학습 서비스인지  |
| 새 모델은 어떻게 통과하는지 | 오프라인 지표, 온라인 비교, 사람 승인 중 무엇인지  |
| 서비스는 어떻게 전환하는지  | 배포와 활성화를 나누는지, 롤백한다면 어떻게 하는지   |


## Airflow에 관리형 학습 서비스를 붙인 사례

### 29CM: MWAA와 SageMaker로 매일 도는 추천 모델

AWS 기술 블로그에 실린 29CM 추천 시스템 사례다. Kubernetes도 MLflow도 쓰지 않고, 관리형 Airflow(MWAA)가 SageMaker의 전처리·학습·튜닝·엔드포인트 작업을 차례로 호출한다. DAG는 매일 새벽 3시(KST)에 돈다. SageMaker Pipelines나 Step Functions도 후보였지만 "레퍼런스가 풍부한 이유로 Airflow를 선호"했다고 한다.

배포 부분이 실용적이었다. 엔드포인트를 매번 새로 만들면 접근 URL이 바뀌어서 서비스에서 쓸 수가 없다. 그래서 첫 실행에서만 `create_endpoint`를 하고, 이후에는 `update_endpoint`로 같은 엔드포인트의 모델만 교체하도록 DAG 안에서 분기했다. 글에 자동 검증 단계는 나오지 않고, A/B 테스트는 따로 진행했다.

### SK브로드밴드: 직접 구축한 Airflow와 사람이 승인하는 레지스트리

AWS 기술 블로그의 SK브로드밴드 사례도 Airflow와 SageMaker 조합이다. 차이는 Airflow를 관리형(MWAA)이 아니라 직접 구축했다는 점이다. 이유로 ML 워크로드에 필요한 Executor를 쓸 수 있다는 점과, "AWS MWAA는 Airflow 버전 업데이트가 제한적인 반면" 직접 구축하면 최신 버전을 빨리 도입할 수 있다는 점을 들었다.

모델 승격은 사람이 맡는다. 사업 유스케이스마다 SageMaker Model Registry에 모델 그룹을 두고, 각 버전을 만든 학습 작업과 연결해둔다. 그리고 새로 학습되었거나 재학습된 패키지는 Processing 전에 담당자의 승인을 거친다. 필요하면 웹 화면에서 사람이 직접 모델을 등록하는 경로도 열어뒀다.

## Airflow 밖에서 구성한 사례

### 티머니: Airflow 없이 SageMaker 안에서 끝낸 월간 재학습

AWS 기술 블로그에 티머니 담당자들과 함께 쓴 「티머니의 MLOps 구현 사례 : Amazon SageMaker를 활용한 배차모델 자동화 및 배포」는 택시 호출 서비스의 배차 모델 이야기다. 온프레미스에서 직접 개발한 XGBoost 모델을 학습·추론 코드 그대로 SageMaker로 옮기고(BYOM), 재학습과 배포를 SageMaker Pipelines로 묶었다. 별도 오케스트레이터 없이 SageMaker Notebook Jobs로 정해진 날짜에 파이프라인을 돌린다. 관리형 서비스를 고른 이유로는 "MLOps 전문 인력이 부족한 상황에서도 큰 장점"이 된다는 점을 들었다.

재학습 주기는 한 달이다. "온다택시의 마이그레이션 된 ML모델은 매월 지속적으로 업데이트가 필요합니다." 수요와 공급 데이터의 분포가 바뀌면 호출 성공률 예측이 크게 흔들리기 때문이다. 파이프라인은 피처 생성, 학습, 평가, Model Registry 등록, 배포 순서로 이어지고, 평가 단계에서는 "기존에 SageMaker Endpoint에 배포된 모델과의 성능 비교"로 기준을 확인한다. 배포 방식은 29CM과 반대다. 같은 엔드포인트의 모델을 바꾸지 않고, "모델이 매월 생성되기 때문에 Endpoint 이름에 날짜 정보를 결합"해 매달 새 엔드포인트를 띄운다. 실시간 배차라 지연 시간 목표는 100ms이고, 이를 넘으면 오토스케일링이 붙는다.

### 카카오페이: Airflow·MLflow 대신 Kubeflow, 그리고 꺼두지 않는 서빙

카카오페이 기술 블로그의 「AI 플랫폼 GPU 도입부터 Kubeflow까지 도입기」는 if(kakao)25 발표를 정리한 글이다. 출발점은 수작업이었다. 데이터 사이언티스트가 학습한 모델을 MLflow 모델 레지스트리에 등록하면, ML 엔지니어가 그걸 확인해 컨테이너 이미지를 직접 빌드하고 GPU 서버에 직접 배포하는 구조였다.

대부분의 서비스가 IDC에 있어서 온프레미스에 플랫폼을 직접 세우기로 했고, 도구를 고르는 단계에서 Airflow와 MLflow 조합도 검토했다. 결론은 Kubeflow였다. "Airflow나 MLflow 같은 솔루션들은 저희가 중요하게 생각했던 확장성과 장기적인 운영 안정성 측면에서 한계가 있었습니다." 시스템 대부분이 이미 Kubernetes 위에 있어서, 운영의 일관성을 생각하면 Kubeflow가 가장 자연스러웠다고 한다.

바뀐 구조에서는 Kubeflow 파이프라인이 학습부터 모델 등록까지를 자동화하고, ML 엔지니어는 등록된 모델을 코드로 배포한다. 서비스 개발자는 Kubeflow를 직접 다루지 않고 사내 웹 콘솔에서 모델을 호출하고 배포한다. 서빙은 KServe와 Knative로 구성했는데, 요청이 없을 때 파드를 0개로 줄이는 기능은 쓰지 않기로 했다. 테스트해보니 "모델의 크기에 따라 이 콜드 스타트 시간이 최대 6분 이상 소요될 수 있음을 확인했"기 때문이다. 그래서 비용을 일부 포기하고 최소 복제본을 1로 유지했다. GPU는 NVIDIA MIG로 쪼개서, 학습용인지 추론용인지, 어떤 모델인지, 모델 크기가 얼마인지에 따라 나눠 준다. 이 플랫폼 위에서 GPT나 Gemma 같은 LLM도 함께 다룬다.

재학습을 언제 돌리는지, 새 모델을 어떤 기준으로 통과시키는지는 글에 나오지 않는다. 대신 "모델을 등록하는 일"과 "등록된 모델을 서비스에 올리는 일" 사이의 수작업을 걷어내는 것이 이 팀에게는 먼저였다는 점이 잘 보인다.

### Uber: 섀도 테스트와 자동 롤백이 기본값인 재학습

Uber 엔지니어링 블로그의 「Raising the Bar on ML Model Deployment Safety」는 사내 ML 플랫폼 Michelangelo에서 새 모델을 안전하게 내보내는 방식을 다룬다. 한 달에 2만 건이 넘는 학습 작업이 돌고, 많은 모델이 매일 또는 매주 재학습되는 환경이다.

단계는 이렇게 이어진다. 학습이 끝날 때마다 데이터 품질 지표, 피처 중요도, 오프라인 성능을 모은 표준 모델 리포트가 나오고, 이를 바탕으로 과거 데이터에 대한 백테스트를 거친다. 그다음 새 모델을 운영 모델 옆에 띄워 같은 실시간 입력을 받게 하고, 사용자 응답에는 영향을 주지 않은 채 출력만 비교하는 섀도 테스트를 한다. 

> "Today, shadow testing is part of over 75% of critical online use cases at Uber … and has become a default safeguard in retraining pipelines."

배포는 일부 트래픽부터 시작한다. 

> "If error rates, latency, or CPU/GPU utilization breach thresholds, auto-rollback reverts to the last known good version." 

위험도가 높은 경우에는 문제가 해결될 때까지 승격 자체를 막는다. 이 장치들을 플랫폼의 기본값으로 넣어둔 덕분에, 예전에는 며칠씩 남아 있던 성능 저하가 이제는 몇 시간 안에 드러난다고 한다. 글은 "Safety only works when it's easy to adopt"라고 정리한다. 검증을 각 팀의 성실함에 맡기지 않고 플랫폼이 기본으로 깔아준다는 뜻이다.

### 컬리: Argo Workflows와 SageMaker, 챔피언과 나란히 띄우는 승급 게이트

컬리 기술 블로그의 「Argo Workflows와 SageMaker로 추천 ML 파이프라인 구축기」는 이번에 찾은 사례 중 검증과 전환을 가장 자세히 다룬 글이었다.

오케스트레이터로 처음에는 Airflow도 검토했다. 그런데 "특정 언어에 묶이지 않고 작업 흐름을 정의할 수 있는 범용성이 더 중요했"고, 마침 전사 표준이 EKS여서 컨테이너 기반의 Argo Workflows를 골랐다. 학습은 하루 몇 시간의 GPU 작업을 위해 노드를 계속 띄워두기 아까워서 SageMaker에 맡겼다. 추론 쪽은 EKS 위에 MLflow, KServe, Karpenter를 조합하는 안으로 PoC까지 했지만 최종적으로는 SageMaker 엔드포인트를 택했다. 실험 기록에는 MLflow를 쓴다.

검증은 두 단계다. 오프라인 품질 지표는 학습 단계에서 MLflow에 기록하고, 기준에 못 미치면 거기서 멈춘다. 배포 단계에서는 새 모델(챌린저)을 현재 운영 모델(챔피언)과 나란히 띄우고, 같은 입력을 양쪽에 보내 성공률, 에러 수, 응답에 담긴 벡터 수, 응답 지연을 비교한다. "승급 게이트는 비교 호출이 한 건이라도 실패하면 후보를 통과시키지 않습니다." 통과하지 못하면 레지스트리 상태가 Rejected로 바뀌고, 파이프라인은 운영 중인 버전을 건드리지 않은 채 정상 종료한다.

전환 방식도 자세히 나와 있다. 이 추천 시스템은 모델, 유저 임베딩, 검색 인덱스가 함께 바뀌어야 해서, 하나씩 갱신하면 서로 다른 버전이 섞이는 구간이 생긴다. 그래서 산출물을 "세대(Generation)"로 묶고, 서비스가 어느 세대를 쓸지 가리키는 활성 키 하나만 바꾸면 전환되게 했다. 새 모델은 트래픽 비중 0으로 먼저 올려두고, 마지막 단계에서 활성 키만 바꾼다. 되돌릴 때는 이전 버전으로 같은 전환을 한 번 더 하면 된다. 글 말미의 "저희가 겪은 문제의 절반은 모델 자체가 아니라 이름과 타입, 상태가 서로 어긋난 데서 나왔습니다"라는 회고도 있다.

## 나란히 놓고 보면


| 사례             | 순서                 | 학습                     | 승격                   | 전환                |
| -------------- | ------------------ | ---------------------- | -------------------- | ----------------- |
| 이번 구성          | Airflow            | Kubernetes 파드          | 평가 기준 통과 후 등록        | Deployment 갱신     |
| 29CM           | MWAA               | SageMaker              | 자동 게이트 없음, A/B는 별도   | 같은 엔드포인트에 모델 교체   |
| SK브로드밴드        | 직접 구축한 Airflow     | SageMaker              | 담당자 승인               | 배치 추론             |
| 티머니            | SageMaker Pipelines | SageMaker              | 운영 중인 모델과 성능 비교      | 날짜를 붙인 새 엔드포인트    |
| 카카오페이          | Kubeflow Pipelines | 온프레미스 Kubernetes (MIG) | 별도 언급 없음             | KServe, 최소 복제본 1  |
| Uber           | 자체 플랫폼             | 자체 플랫폼                 | 모델 리포트, 백테스트, 섀도 테스트 | 일부 트래픽부터, 자동 롤백   |
| 컬리             | Argo Workflows     | SageMaker              | 오프라인 지표 + 챔피언 온라인 비교 | 비중 0 배포 후 활성 키 전환 |


표로 놓고 보면 도구 조합은 제각각이다. 사례 몇 개로 업계 전체를 말하기는 어렵지만, 도구 쪽 변화와 겹쳐 읽으면 몇 가지 흐름은 보인다.

### Airflow는 ML 쪽의 불만을 따라잡는 중

2022년 Lyft는 ML 파이프라인에 Flyte를 쓰는 이유로 Airflow의 약점을 꼽았다. 라이브러리 격리가 어렵고("Airflow lacks proper library isolation"), DAG 버전 관리가 안 돼서 문제가 생겨도 이전 버전으로 돌릴 수 없다는 것이었다. 그런데 2025년 4월 정식 출시된 Airflow 3.0은 DAG 버전 관리를 넣었다. 실행이 시작된 시점의 DAG 버전으로 끝까지 돌고, 그 버전의 코드와 로그가 함께 남는다. Dataset은 Asset으로 이름을 바꾸면서 데이터 갱신을 기준으로 한 스케줄링을 더 전면에 내세웠고, 외부 이벤트로 DAG를 실행하는 기능도 추가됐다. 라이브러리 격리 문제는 이미 KubernetesExecutor나 KubernetesPodOperator로 태스크마다 다른 이미지를 쓰는 방식으로 많이 풀려 있었다.

그렇다고 Airflow로 모이는 흐름이라고 보기는 어렵다. 이번에 찾은 사례 중 Airflow 3 도입을 밝힌 곳은 없었고, 카카오페이는 Kubeflow를, 컬리는 Argo Workflows를, 티머니는 SageMaker Pipelines를 골랐다. 카카오페이와 컬리가 이유로 든 건 기능 비교보다는 "이미 Kubernetes 위에 있는 시스템과의 일관성"이었고, 티머니는 이미 쓰는 관리형 서비스 안에서 끝내는 쪽을 택했다. 반면 Lyft는 최근 글에서도 학습과 배치 예측의 스케줄링을 Airflow DAG에 맡기고 있다. 오케스트레이터는 여전히 팀이 이미 쓰고 있는 것을 따라가고, 도구들은 서로의 약점을 메우며 비슷해지는 쪽에 가까워 보인다.

### Stage에서 alias로, run에서 모델로

모델 레지스트리 쪽 변화는 좀 더 분명하다. MLflow는 2.9부터 Staging, Production 같은 고정 Stage를 deprecated 하고, alias와 태그로 워크플로를 구성하도록 바꿨다. 2025년 6월의 MLflow 3.0에서는 모델이 학습 실행(run)에 딸린 산출물이 아니라 독립된 객체(LoggedModel)가 됐다. `log_model`을 run 없이도 부를 수 있고, 아티팩트도 run 아래가 아니라 모델 ID 아래에 저장된다.

정해진 단계를 차례로 밟는 모델보다, "지금 운영 중인 것", "검증 중인 후보" 같은 이름을 붙이고 옮기는 모델이 표준이 되어가는 셈이다. 컬리가 쓰는 챔피언·챌린저라는 표현도 같은 감각이다. SK브로드밴드처럼 레지스트리의 승인 상태를 사람이 바꾸든, 컬리처럼 게이트가 자동으로 바꾸든, 무엇이 운영 모델인지는 레지스트리의 이름 하나로 정해진다.

### 학습은 맡기고, 서빙은 직접

학습을 어디서 돌릴지는 "Kubernetes냐 관리형이냐"의 문제에서 "워크로드마다 따로 정한다"로 옮겨가는 것 같다. Lyft는 「LyftLearn Evolution」에서 Kubernetes로만 운영하던 ML 플랫폼을 하이브리드로 바꿨다고 밝혔다. 학습과 배치 작업은 SageMaker로 옮기고, 온라인 서빙은 Kubernetes에 남겼다. 직접 운영하던 배치 인프라가 ML 기능 개발에 써야 할 엔지니어 시간을 잡아먹고 있었다는 이유다. 그러면서 "Build versus buy is a pragmatic decision, not an ideology"라고 적었다. 학습과 서빙이 서로 다른 환경에서 돌아도 어긋나지 않도록 "the same Docker image that trained a model would also serve it"이 되게 맞췄다.

컬리도 오케스트레이션은 EKS 위의 Argo에, GPU 학습은 SageMaker에 맡겼으니 같은 방향이다. 티머니는 MLOps 전담 인력이 부족하다는 이유로 처음부터 전부 관리형에 맡겼다. 반대로 카카오페이는 금융 환경과 IDC라는 제약 때문에 학습부터 서빙까지 온프레미스 Kubernetes에 직접 올렸다. 어느 쪽이든 GPU를 얼마나 자주, 얼마나 오래 쓰는지가 판단 기준이 된다. 하루 몇 시간 쓰는 학습 GPU라면 맡기는 편이, 항상 떠 있어야 하는 서빙 GPU라면 직접 쪼개 쓰는 편이 낫다는 판단이 사례마다 반복된다.

### 검증은 통과 여부에서 운영 중 비교로

사례마다 가장 차이가 큰 건 검증이다. 29CM과 SK브로드밴드는 승격 판단이 별도 A/B 테스트나 사람의 승인에 가까웠고, 티머니는 운영 중인 모델과 성능을 비교하지만 오프라인 평가 단계에서 끝난다. Uber와 컬리는 한 단계 더 나아가, 새 모델을 운영 모델 옆에 띄워 같은 입력으로 비교하는 단계를 기본으로 둔다. Uber는 이를 재학습 파이프라인의 기본 안전장치로 두었고, 컬리는 비교 호출이 한 건이라도 실패하면 후보를 떨어뜨린다. 입력 형식이 바뀌거나 서빙 환경에서만 생기는 문제는 오프라인 평가로는 잡히지 않기 때문이다.

전환과 되돌리기도 같은 방향이다. 29CM은 엔드포인트 주소를 고정하고 모델만 바꿨고, 티머니는 반대로 매달 날짜를 붙인 새 엔드포인트를 띄웠고, 컬리는 새 모델을 트래픽 비중 0으로 먼저 올린 뒤 활성 키 하나로 전환했으며, Uber는 일부 트래픽부터 내보내다 지표가 나빠지면 자동으로 되돌린다. "새 모델을 준비하는 일"과 "서비스가 새 모델을 쓰기 시작하는 일"을 나누고, 그 사이에 비교와 되돌리기를 끼워 넣는 구조가 점점 기본값이 되어가고 있다. MLflow alias로 운영 모델을 가리키는 방식도 같은 생각에서 나온 것이다. 다만 컬리처럼 모델 말고도 임베딩이나 인덱스가 같이 바뀌어야 한다면, alias 하나로는 부족하고 산출물 전체를 한 묶음으로 전환하는 장치가 필요하다.

한 가지 더 눈에 띈 건 LLM이다. 카카오페이는 같은 플랫폼에서 LLM을 서빙하고, Uber도 같은 안전장치를 생성형 AI 애플리케이션과 에이전트로 넓히고 있다고 밝혔다. 재학습 파이프라인을 위해 만든 레지스트리, 검증, 점진 배포 구조가 그대로 LLM 운영의 토대로 이어지는 모습이다.

## 정리

같은 "재학습 자동화"라도 사례마다 구성이 꽤 달랐다. Airflow를 직접 구축한 곳, 관리형으로 쓴 곳, Kubeflow나 Argo를 고른 곳, 아예 자체 플랫폼을 가진 곳까지 있었다. 도구 조합보다는 각 팀이 이미 가진 인프라, GPU를 쓰는 패턴, 모델이 바뀌었을 때 영향받는 범위를 어떻게 판단했는지가 선택을 갈랐다.

다만 겹쳐 놓고 보면 공통된 방향은 있었다. 운영 모델은 레지스트리의 이름으로 가리키고, 학습은 워크로드에 따라 맡기거나 직접 돌리고, 새 모델은 운영 모델과 나란히 비교한 뒤 조금씩 내보낸다. 이번 구성도 순서와 실행, 기록을 나눈 틀은 다른 사례들과 크게 다르지 않았다. 사례들과 비교해 더 고민해볼 부분은 검증 단계에 운영 모델과의 온라인 비교를 넣을지, 그리고 전환과 되돌리기를 얼마나 가볍게 만들 수 있는지일 것 같다.

## 참고

- AWS 기술 블로그, [Amazon SageMaker와 Amazon MWAA를 활용한 29CM의 개인화 추천시스템 MLOps 구축여정](https://aws.amazon.com/ko/blogs/tech/29cm-sagemaker-mwaa-recsys-mlops-journey), 2023
- AWS 기술 블로그, [Amazon SageMaker와 Airflow를 이용한 SK브로드밴드의 MLOps 플랫폼 구축 사례](https://aws.amazon.com/ko/blogs/tech/skb-sagemaker-airflow-mlops-platform), 2024
- AWS 기술 블로그, [티머니의 MLOps 구현 사례 : Amazon SageMaker를 활용한 배차모델 자동화 및 배포](https://aws.amazon.com/ko/blogs/tech/tmoney-sagemaker-mlops-case/), 2025
- 카카오페이 기술 블로그, [AI 플랫폼 GPU 도입부터 Kubeflow까지 도입기](https://tech.kakaopay.com/post/ai-platform/), 2025
- Uber, [Raising the Bar on ML Model Deployment Safety](https://www.uber.com/en-US/blog/raising-the-bar-on-ml-model-deployment-safety/), 2025
- Lyft, [LyftLearn Evolution: Rethinking ML Platform Architecture](https://eng.lyft.com/lyftlearn-evolution-rethinking-ml-platform-architecture-547de6c950e1), 2025
- 컬리 기술 블로그, [Argo Workflows와 SageMaker로 추천 ML 파이프라인 구축기](https://helloworld.kurly.com/blog/recommend-ml-pipeline), 2026
- Lyft, [Orchestrating Data Pipelines at Lyft: Comparing Flyte and Airflow](https://flyte.org/blog/orchestrating-data-pipelines-at-lyft-comparing-flyte-and-airflow), 2022
- [Apache Airflow 3 is Generally Available!](https://airflow.apache.org/blog/airflow-three-point-oh-is-here/), 2025
- [Apache Airflow Release Notes](https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html)
- [MLflow 3 Migration Guide](https://mlflow.org/docs/latest/ml/mlflow-3/)
- [MLflow Model Registry Workflows](https://mlflow.org/docs/latest/ml/model-registry/workflow/)