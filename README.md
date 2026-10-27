# Iris 분류 모델의 MLOps 파이프라인

Iris 데이터의 로딩·학습·실험 기록·모델 관리를 컨테이너와 Kubeflow 파이프라인으로 연결하는 프로젝트다. 작은 분류 문제를 사용해 모델 개발 단계뿐 아니라 실행 환경과 산출물 전달 과정을 실습한다.

## 구성과 흐름

`Iris CSV → 데이터 로딩 컴포넌트 → 분류 모델 학습 → MLflow 기록 → 모델 등록·다운로드`

데이터 버전 관리용 lakeFS 연동 코드와 MLflow 모델 등록·다운로드 컴포넌트도 포함한다. 학습 스크립트는 Logistic Regression을 사용하고 정확도·정밀도·재현율·F1 및 혼동행렬을 기록한다.

## 주요 파일

| 경로 | 역할 |
|---|---|
| `01-data-loading/load_data.py` | Iris CSV를 읽어 다음 단계로 전달 |
| `02-model-training/train.py` | 전처리·분류 학습 및 MLflow 기록 |
| `iris-demo-data-pipeline.py` | 데이터 파이프라인 정의·컴파일·업로드 |
| `iris-demo-train-pipeline.py` | 학습 파이프라인 정의·컴파일·업로드 |
| `00-kubeflow-function/` | lakeFS·MLflow 연동 컴포넌트 |
| `utils.py` | Kubeflow 접근 및 볼륨·설정 연결 |
| `iris-pipeline.yaml`, `package/` | 파이프라인 정의·패키지 |
| 각 컴포넌트의 Dockerfile | 실행 이미지 구성 |

## 데이터

`01-data-loading/iris.csv`와 `02-model-training/iris.csv`가 포함되어 있다. 학습 코드가 기대하는 열은 `Id`, 꽃의 측정 특성, `Species`이며 `Id`를 제외하고 품종을 분류한다.

## 실행 준비

전체 파이프라인은 Kubernetes·Kubeflow Pipelines, 접근 가능한 컨테이너 레지스트리, 공유 볼륨, MLflow 및 사용하는 경우 lakeFS가 필요하다. 저장소에 들어 있는 서버 주소·계정·네임스페이스·이미지·NFS 설정은 실행할 환경에 맞춰 바꾼다.

루트 `requirements.txt`만으로 Kubeflow 코드를 모두 실행할 수 있는 것은 아니다. `dsl.ContainerOp` 등을 사용하는 기존 KFP SDK 계열과 Kubernetes Python 클라이언트의 호환성을 확인해 추가 설치한다. 학습 코드의 scikit-learn 인자와 MLflow API도 환경 버전에 맞춰 확인한다.

## 일부 기능을 로컬에서 확인하기

저장소 루트의 활성화된 가상환경에서 데이터 로딩 컴포넌트를 확인할 수 있다.

```bash
python -m pip install -r 01-data-loading/requirements.txt
python 01-data-loading/load_data.py --data_path 01-data-loading --output_path local_output
```

`local_output/iris.csv`가 생성되는지 확인한다. 학습 컴포넌트는 `/mnt/outputs`에 MLflow run ID를 기록하는 컨테이너 경로를 사용하므로 로컬 실행 시에도 이 출력 경로와 MLflow 설정이 필요하다.

## Kubeflow 실행

환경별 연결 설정과 컴포넌트 이미지를 준비한 뒤 실행한다.

```bash
python iris-demo-data-pipeline.py
python iris-demo-train-pipeline.py
```

두 스크립트는 컴파일뿐 아니라 설정한 Kubeflow 서버에 업로드를 시도한다. 컴파일 결과 경로인 `00-DEMO-iris/package/`도 실행 전에 확인한다. 업로드된 파이프라인을 Kubeflow 화면에서 실행하고 MLflow의 파라미터·메트릭·모델 산출물을 확인한다.

저장소는 파이프라인 코드와 데이터 예제를 제공하며, 외부 서버와 저장소까지 자동 구축하는 독립 실행 프로그램은 아니다.

---

[GitHub 저장소](https://github.com/pranpreten/ml-demo-iris-pipeline) · [문서 작성 기준 코드](https://github.com/pranpreten/ml-demo-iris-pipeline/tree/50b32b7b34efd7396a65a41f977dec1ce1560d96)
