# CKKS 동형암호 기반 지시함수 연산 최적화

## 연구 소개

- **연구 주제**: 데이터를 복호화하지 않고 특정 값과의 일치 여부를 계산하는 암호화 지시함수(EIF)의 계산 비용 최적화
- **문제**: CKKS에서는 일치 여부를 덧셈·곱셈으로 계산하도록 지시함수를 다항식으로 근사하며, 높은 정확도를 얻는 과정에서 계산 비용과 암호 연산 오차를 함께 고려해야 함
- **접근**: 여러 다항식을 차례로 적용하는 합성 경로를 자동 탐색하고, 각 다항식의 계산 순서와 오차를 함께 분석하는 3개의 프로토콜 제안

  | 프로토콜 | 설명 |
  | --- | --- |
  | **OPD(Optimal Polynomial Decomposition)** | 다항식의 계산비용을 최소화하는 분해식 탐색 프로토콜 |
  | **ERE(Error-aware Range Estimation)** | 암호 연산 오차를 포함한 치역 추정 프로토콜 |
  | **OPS(Optimal Path Search)** | 목표 정밀도를 만족하는 최적 합성 경로 탐색 프로토콜 |

- **핵심 결과**: 기존 연구 [HELUT](https://proceedings.mlr.press/v235/kim24ab.html)의 EIF 계산 방식 대비 암호문 평가시간을 15-bit 정밀도에서 최대 **55.81%**, 30-bit에서 최대 **58.82% 단축**, 곱셈 깊이 최대 **9단계 감소**

### 연구 정보
| 항목 | 내용 |
| --- | --- |
| 논문 | Efficient Indicator Function Evaluation over CKKS via Cost- and Error-Aware Polynomial Composition |
| 저자 | Junhyuk Kim, Dongwoo Kim |
| 제출 | IEEE Access · 2026.10 제출 |
| 핵심 기법 | OPD · 다항식 계산 구조 최적화 / ERE · 오차를 반영한 출력 범위 추정 / OPS · 다항식 합성 경로 탐색 |
| 사용 기술 | Python, C++, Microsoft SEAL, pybind11, Docker |

## 동형암호(Homomorphic Encryption)

- **정의**: 데이터를 복호화하지 않고 암호문 상태에서 산술연산이 가능한 암호 기술
- **활용**: 사용자의 입력을 서버에 공개하지 않으면서 서버의 계산 기능 이용
- **CKKS**: 실수 벡터의 근사 산술 연산을 지원하는 동형암호 방식
  - 실수 연산이 많은 머신러닝 계산 등에 활용 가능

#### 문제점 및 해결 과제

1. **계산 비용**: 평문 연산보다 계산 비용이 높아 이를 최소화할 필요가 있음
2. **오차 누적**: 연산이 많아지면 근사 연산으로 인한 오차가 누적되므로 이를 제어해야 함

![사용자가 입력을 암호화하고 서버가 암호문 연산을 수행한 뒤 사용자가 결과를 복호화하는 흐름](assets/images/he-workflow.svg)

## 암호화 지시함수(EIF; Encrypted Indicator Function)

### HELUT — 암호화된 토큰으로 임베딩 테이블 조회

- **배경**: 언어모델은 입력 문장을 토큰(token)으로 나누고, 각 토큰에 부여된 정수 ID를 실수 벡터인 임베딩으로 변환(embedding vector)
- **일반적인 처리**: 토큰 ID별 벡터가 저장된 조회 테이블(Look-up Table, LUT)에서 해당 행을 선택. 예를 들어 ID가 2이면 `T[2]` 조회
- **목표**: 암호화된 토큰 ID로 암호화된 임베딩 벡터(encrypted embedding vector)연산
- **문제점**: 암호화된 상태의 경우 서버는 토큰 ID를 읽을 수 없어, 암호화된 ID를 일반적인 배열 인덱스로 사용할 수 없음
- **기존 연구**: 토큰 ID를 암호화한 상태에서 지시함수를 근사, 암호화된 one-hot vector 구성 후 table과 추가 연산을 통해 암호화된 임베딩 벡터 추출.

![암호화된 토큰 ID와 선택 벡터로 임베딩 테이블의 해당 행을 선택하는 예시](assets/images/encrypted-embedding.svg)

### 지시함수(Indicator Function)

- 입력이 0이면 1을, 이외에는 0을 반환하는 함수

$$
f(x)=\begin{cases}
1, & x=0 \\
0, & x\ne 0
\end{cases}
\quad x\in \Z_p
$$

- **암호화 지시함수(EIF; Encrypted Indicator Function)**: 위의 일치 여부를 입력을 복호화하지 않고 암호문 상태에서 계산
- **CKKS에서의 구현**: 정확한 0·1 판별 대신 다항식으로 근사해, 일치하는 위치는 1에, 나머지 위치는 0에 가까운 값 생성

![지시함수와 216차 다항식 근사 예시](assets/images/eif-approximation.png)

- **그래프**: 왼쪽은 목표 지시함수, 오른쪽은 216차 다항식으로 근사한 예시

```text
후보 ID와의 차이 [2, 1, 0, −1] → EIF 근사 → 선택 벡터 [≈0, ≈0, ≈1, ≈0]
```

### 목표 정밀도

목표 정밀도가 $b$-bit이면 허용 오차를 $\epsilon=2^{-b}$로 두고, 암호 연산 오차를 포함한 출력이 다음 범위 안에 있는지 확인

| 입력의 종류 | 목표값 | 허용하는 출력 범위 |
| --- | --- | --- |
| $x=0$ | $1$ | $[1-\epsilon,\,1+\epsilon]$ |
| $x\ne0$ | $0$ | $[-\epsilon,\,\epsilon]$ |

근사 다항식이 위 범위를 모두 만족할 경우 목표 정밀도를 만족한다고 정의.

## 전체 구조

![초기 입력 구간에서 후보 확장과 가지치기를 반복하고 정밀도를 만족한 경로를 저장하는 OPS의 BFS 흐름](assets/images/ops-bfs-overview.svg)

- **OPS(Optimal Path Search)**
  - **어떤 다항식을 어떤 순서로 적용할 것인가?** 
  - 합성 후보를 확장하고, 목표 정밀도를 만족하는 경로 중 최적화 기준에 따라 경로를 선택하는 BFS기반 프로토콜
- **OPD(Optimal Polynomial Decomposition)**
  - **각 다항식을 어떤 연산 순서로 계산할 것인가?** 
  - 다항식을 CKKS로 평가할 때의 최소비용을 달성할 수 있는 분해식(연산 순서)을 계산
- **ERE(Error-aware Range Estimation)**
  - **오차를 포함한 결과는 어디에 놓이는가?** 
  - OPD의 계산 순서를 따라갈 때 CKKS 오차를 반영한 출력 범위 제공
- **사전 탐색**: OPD·ERE·OPS를 활용해 실제 CKKS평가를 진행하기 전 주어진 정의역에서 최소비용 및 정밀도를 달성할 수 있는 다항식 합성 경로를 탐색

## 상세 프로토콜

### 1. OPD — 다항식의 연산비용 최소화

#### 목표

- CKKS 연산비용이 최소인 다항식 분해식·연산 순서 탐색

#### 핵심 아이디어

- **재귀 분해**: $f(x)=x^i p(x)+q(x)$ 또는 $f(x)=a x^i p(x)+q(x)$로 분해 후 부분식 탐색. $a$: 최고차항 계수
- **중간값 재사용**: 거듭제곱과 깊이를 캐시에 저장해 부분식 계산에 재사용
- **경로 비교**: 거듭제곱 생성 경로별 중간값·깊이 차이를 후속 계산 비용에 반영

#### 필수 요소

**CKKS 비용모델 — `Depth / CMult / PMult / Add`**

| 우선순위 | 지표 | 의미 |
| --- | --- | --- |
| 1 | **Depth** | 결과까지의 곱셈 깊이 |
| 2 | **CMult** | 암호문 간 곱셈·제곱 횟수 |
| 3 | **PMult** | 비정수 평문 상수 곱셈 횟수 |
| 4 | **Add** | 덧셈 횟수 |

- **사전식 비교**: 앞 지표가 같으면 다음 지표 비교
- **구현**: [재귀 탐색](python/OPD/src/algorithm.py), [거듭제곱·캐시 상태](python/OPD/src/save_class.py), [비용 자료형](python/OPD/src/basic_class.py)

#### 실험 결과

- **비교 대상**: Paterson–Stockmeyer 방식
- **조건**: 2–8차, 계수 유형 0·정수·비정수, 차수 $n$마다 $2\cdot3^n$개 유형

| 차수 | 비용이 개선된 계수 유형 비율 | 개선된 지표 |
| --- | --- | --- |
| 2 | 0% | — |
| 3 | 33.3% | PMult |
| 4 | 0% | — |
| 5 | 57.4% | PMult |
| 6 | **70.4%** | CMult·PMult |
| 7 | 66.7% | CMult·PMult |
| 8 | 52.7% | Depth·PMult |

- **6차**: 전체 유형의 50.0%에서 CMult 1회 감소
- **8차**: 전체 유형의 11.1%에서 깊이 1단계 감소

### 2. ERE — 암호 연산 오차를 포함한 출력 범위 추정

#### 목표

- 입력 구간에서 CKKS 오차를 포함한 다항식 출력 범위 추정

#### 핵심 아이디어

- **FakeCiphertext**: 오차 없는 계산 결과와 전파된 오차 반경 저장
- **오차 추적**: OPD 연산 순서에 따라 덧셈·곱셈·상수 곱셈의 영향 반영
- **범위 전달**: 추정 출력 구간을 다음 합성 단계의 입력으로 사용

#### 필수 요소

**구현 방식 — 구간 분할 계산(Sub-interval Calculation)**

1. 입력 구간 $[a,b]$를 폭 $h$ 이하의 부분 구간 $[a_j,b_j]$로 분할
2. 부분 구간별 계산 결과 $g(x)$와 오차 반경 $r_j$ 추적
3. 곡률 보정 $\kappa_j$로 구간 내부 극값을 반영해 상·하한 계산
4. 부분 구간별 상·하한을 통합해 전체 출력 범위 반환

$$
L_j=\min\{g(a_j),g(b_j)\}-r_j-\kappa_j,\qquad
U_j=\max\{g(a_j),g(b_j)\}+r_j+\kappa_j
$$

$$
R=\left[\min_j L_j,\;\max_j U_j\right]
$$

<!-- <img src="assets/images/ere-interval.png" alt="부분 구간 양 끝 사이의 내부 극값을 곡률 보정으로 반영하는 도식" width="340"> -->

- **분할 폭**: $h$ 감소 → 과대추정 감소·계산량 증가
- **구현**: [FakeCiphertext](cpp/ERE/fakeciphertext.h), [구간·오차 전파](cpp/ERE/fakeciphertext.cpp), [Python 바인딩](cpp/ERE/bindings.cpp)

#### 실험 결과

- **대상**: $p=8$, 30-bit, scale $2^{50}$, 6차 다항식 3개 합성
- **입력 구간**: $[0,7+B_{\mathrm{clean}}]$. $B_{\mathrm{clean}}$: 입력 암호화 오차 경계
- **분할 폭**: $h=2^{-10},\ldots,2^{-14}$
- **관측 조건**: 입력 간격 $2^{-16}$, 독립 암호화 10회

| 비교 대상 | 출력 범위 | 결과 |
| --- | --- | --- |
| **CT** | 실제 CKKS 관측 범위 | 비교 기준 |
| **Baseline** | 평문 범위 + 1회 재스케일링 오차 | CT 상한을 $1.59\times10^{-11}$만큼 놓침 |
| **FCT** | ERE 추정 범위 | 모든 실험 $h$에서 CT 포함 |

<img src="assets/images/ere-bounds.png" alt="분할 폭에 따른 Baseline·실제 CKKS 관측 범위·ERE 추정 범위 비교" width="620">

- **경계 차이 축소**: $h:2^{-10}\to2^{-14}$에서 상한 약 **250배**, 하한 약 **1.53배**

### 3. OPS — 목표 정밀도를 만족하는 다항식 합성 경로 탐색

#### 목표

- 후보 차수·깊이 제한 내에서 목표 정밀도를 만족하는 최적 합성 경로 탐색

#### 핵심 아이디어

- **후보 생성**: Multi-Interval Remez Algorithm으로 차수·형태별 다항식 생성
- **BFS 확장**: 다항식을 한 단계씩 추가해 합성 후보 `Candidate` 확장
- **후보 평가**: OPD 비용·ERE 출력 구간 갱신
- **경로 저장**: 목표 정밀도를 만족한 `Path` 저장, 현재 최적 경로 `BEST` 갱신
- **선택 기준**: `depth` → 최소비용, `time` → 예상 평가시간

#### 가지치기(Pruning)

| 방식 | 비교 대상 | 제거 조건 |
| --- | --- | --- |
| **1) 완성 경로 기준** | `BEST` | `BEST`를 개선할 수 없는 후보·확장 |
| **2) 후보 간 비교** | `Candidate` | 비용·출력 범위에서 다른 후보에 지배되는 경우 |

- **구현**: [경로 탐색](python/OPS/src/search_sep.py), [가지치기](python/OPS/src/prune.py), [Remez 근사](python/common/remez/algorithm.py)

#### 실험 결과

- **조건**: 최대 차수 8, 최대 깊이 25, 30-bit, scale $2^{50}$, 30개 코어
- **Base**: `BEST` 기준 가지치기
- **Prune**: Base + 후보 간 가지치기
- **측정 범위**: 탐색시간. OPD 캐시·실행시간 표 생성시간 제외

| $p$ | Base (초) | Prune (초) | 탐색시간 감소율 |
| --- | ---: | ---: | ---: |
| 4 | 1.25 | 1.51 | −20.80% |
| 8 | 1.57 | 1.55 | 1.27% |
| 16 | 2.92 | 2.89 | 1.03% |
| 32 | 7.24 | 6.40 | 11.60% |
| 64 | 23.84 | 16.99 | 28.73% |
| 128 | 40.47 | 40.55 | −0.20% |
| 256 | 194.76 | 163.95 | 15.82% |
| 512 | 788.52 | 471.44 | 40.21% |
| 1024 | 1,734.93 | 902.71 | **47.97%** |

- **탐색 결과**: 모든 실험 $p$에서 Base·Prune의 합성 경로 일치
- **잔여 후보 수**: $p=1024$, BFS 6단계에서 **399,424 → 138,913개**, **65.22% 감소**

## 구현 흐름

- **전달 정보**: 다항식 계수·계산 순서
- **캐시 활용**: 후보의 계수 유형에 맞는 OPD 계산 구조 복원

```text
Python OPD: 계수 유형별 계산 구조 탐색
    ↓ 계산 구조 캐시 저장 (cache/opd)
Python OPS: 후보 다항식 생성 → 캐시에서 계산 순서 복원
    ↓ pybind11로 호출
C++ ERE: 암호 연산 오차를 포함한 출력 범위 추정
    ↓ Python OPS로 반환
Python OPS: 비용·출력 범위 비교 → 확장·가지치기 → 경로 선택
    ↓ 선택한 합성 다항식의 계수 저장 (cache/ops)
C++ 평가 코드: 계수와 계산 구조를 읽어 실제 SEAL 암호문에 적용
```

| 단계 | 산출물·역할 | 주요 코드 |
| --- | --- | --- |
| OPD 결과 저장 | 0·정수·비정수 계수 유형별 분해 구조와 비용을 JSON 캐시로 저장 | [캐시 생성](test/OPD/save_OPD.py) |
| 후보 평가 | 후보의 수치 계수에 맞춰 캐시의 분해 구조를 복원하고 연산 순서로 변환 | [계산 순서 복원](cpp/ERE/bindings.cpp) |
| Python·C++ 연동 | 복원한 연산 순서를 C++ ERE에 전달하고 출력 구간을 받아 다음 후보 생성에 사용 | [범위 갱신](python/OPS/src/search_sep.py), [바인딩](cpp/ERE/bindings.cpp) |
| 경로 저장 | 선택한 경로의 단계별 다항식 계수를 적용 순서대로 텍스트에 저장 | [OPS 결과 저장](python/OPS/src/search_sep.py) |
| 실제 암호문 검증 | 계수와 계산 구조에서 연산 순서를 복원하고 SEAL 암호문에 차례로 적용한 뒤, 복호화 결과를 ERE 추정 범위와 비교 | [ERE 실험 진입점](test/ERE/src/ere_experiment.cpp), [CKKS 연산 구현](cpp/common/CKKS_params.cpp) |

## CKKS 구현 및 평가

### 최종 EIF 평가 성능

| 최적화 목표 | 조건 | 결과 |
| --- | --- | --- |
| **실행시간 최소화** | 15-bit 정밀도, $p=16$ | 기존 방식 대비 **55.81% 단축** |
| **실행시간 최소화** | 30-bit 정밀도, $p=1024$ | 기존 방식 대비 **58.82% 단축** |
| **곱셈 깊이 최소화** | 30-bit 정밀도, $p=1024$ | **28 → 19단계**, 9단계 감소 |

![15-bit·30-bit 목표 정밀도에서 기존 방식과 제안 방식의 EIF 평가시간 비교](assets/images/eif-runtime.png)

- **비교 대상**: HELUT의 제곱·고정 3차 다항식 합성 방식
- **측정 대상**: 선택한 합성 경로의 실제 CKKS 암호문 평가시간. OPD·ERE·OPS의 사전 탐색시간은 별도로 측정
- **측정 방법**: 각 경로의 깊이에 필요한 암호 파라미터를 적용하고, 10개 코어에서 총 100회 평가한 평균 비교
- **그래프 해석**: 왼쪽은 15-bit, 오른쪽은 30-bit 정밀도. 위쪽은 평가시간, 아래쪽은 기존 방식 대비 단축률
- **점선 구간**: 15-bit의 $p=64$에서 기존 방식은 해당 모듈러스 체인으로 평가되지 않아 추정값으로 표시
- **최적화 기준**: 실행시간을 최소화한 경로와 곱셈 깊이를 최소화한 경로는 구분해 비교

### 출력 범위 검증

- **대상**: 비용 기준 합성 경로, 각 정수 입력 주변의 암호화 오차 구간
- **비교**: ERE 추정 범위와 실제 CKKS 관측 범위

| 목표 정밀도 | 상·하한의 최대 차이 | 검증 결과 |
| --- | --- | --- |
| 15-bit | $2.84\times10^{-5}$ | 모든 관측 범위 포함, 차이 $<2^{-15}$ |
| 30-bit | $8.06\times10^{-10}$ | 모든 관측 범위 포함, 차이 $<2^{-30}$ |

### 실험 환경

- **장비**: Intel Xeon 6426Y, 2.8 GHz(부스트 비활성화), RAM 512 GB
- **암호 라이브러리**: Microsoft SEAL 4.1.2
- **공통 파라미터**: Ring dimension $N=2^{17}$, secret key hamming distance 128, noise standard deviation 3.2
- **정밀도 설정**: 15-bit는 스케일 $2^{35}$, 30-bit는 스케일 $2^{50}$ 사용

## 실행 안내

### Docker 환경 준비

- **호스트 환경**: Docker가 실행되는 Linux/amd64 환경. Linux·macOS·WSL2의 POSIX 셸 사용, Windows Docker Desktop은 Linux 컨테이너 사용
- **필수 확인**: `docker version`으로 Docker 서버 연결 확인. 이미지 생성 중 저장소·의존성 다운로드에 네트워크 필요
- **컨테이너 구성**: Ubuntu 24.04, Python 3.12, C++20, CMake 3.18 이상, pybind11 및 [requirements.txt](requirements.txt)의 패키지

```bash
git clone https://github.com/CPET-jhkim/CKKS-EIF.git
cd CKKS-EIF
docker build --progress=plain -t ckks-eif:local .
docker run --rm -it ckks-eif:local
```

- **실행 위치**: 아래 명령은 컨테이너의 `/app`에서 실행
- **빌드 병렬도**: 기본 2개 컴파일 프로세스. `docker build --build-arg BUILD_JOBS=1 --progress=plain -t ckks-eif:local .`로 변경
- **암호 라이브러리**: [CPET_SEAL_Light](https://github.com/CPET-lab/CPET_SEAL_Light)의 커밋 `a4a428c0d630a31a2e4179fd964019f2e3b3264d` 고정. SEAL 4.1.2 기반이며 Gaussian noise 옵션과 Intel HEXL 비활성화
- **실험 병렬도**: `--workers`로 별도 설정. OpenMP·OpenBLAS·MKL 스레드는 프로세스당 1개로 설정

### 프로토콜별 예제

```bash
# OPD: 1 + 2.5*x + 4*x^3의 계산 구조와 비용 출력
python3 test/OPD/test_OPD.py --coeff '[1, 2.5, 0, 4]'

# ERE: OPD 캐시와 합성 계수 등 실험 입력 확인
bash test/ERE/run_ere_case.sh --check-only

# ERE: 실제 암호 연산과 추정 범위를 비교하는 짧은 실험
bash test/ERE/run_ere_case.sh --quick

# OPS: p=4, 30-bit 정밀도에서 깊이를 기준으로 탐색
python3 test/OPS/test.py --criteria depth --start 2 --end 2 \
  --workers 1 --no-save-result --no-save-log
```

- **OPD 출력**: 다항식 분해 구조와 `Depth|CMult|PMult|Add` 비용
- **ERE 출력**: 실제 CKKS 관측 범위(CT), ERE 추정 범위(FCT), 기준선(Baseline)을 JSON으로 저장
- **OPS 출력**: 선택한 합성 다항식과 비용. 위 예제는 제공된 계수·로그 파일을 덮어쓰지 않도록 저장 비활성화
- **상세 옵션**: [OPD 실행 가이드](test/OPD/readme.md), [ERE 실행 가이드](test/ERE/readme.md), [OPS 실행 가이드](test/OPS/readme.md)

<details>
<summary>코드 및 캐시 구성</summary>

| 경로 | 내용 |
| --- | --- |
| `python/OPD` | 다항식 분해와 계산 비용 탐색 |
| `python/OPS` | 합성 경로 탐색·가지치기·후보 관리 |
| `python/common` | 경로 설정, 실행시간 캐시, Remez 근사 |
| `cpp/ERE` | 오차 전파·출력 범위 추정·Python 바인딩 |
| `cpp/common` | 다항식 자료형과 실제 CKKS 평가 |
| `cache/opd` | 다항식 계산 구조 캐시 |
| `cache/runtime` | 암호 연산 실행시간 측정값 |
| `cache/ops` | 선택한 합성 다항식 계수 |
| `test/OPD`, `test/ERE`, `test/OPS` | 프로토콜별 실험 진입점 |

</details>

## 인용 및 라이선스

- **기존 연구 HELUT**: [Privacy-Preserving Embedding via Look-up Table Evaluation with Fully Homomorphic Encryption](https://proceedings.mlr.press/v235/kim24ab.html) · Kim et al., ICML 2024
- **Remez 구현**: [Lee et al. (EUROCRYPT 2021)](https://doi.org/10.1007/978-3-030-77870-5_22)에 설명된 방법을 참고해 다중 구간 Remez 알고리즘을 독립 구현
- **그림 자료**: 연구 발표자료의 도식·실험 그래프 활용. [그림 출처](assets/README.md)
- **연구 지원**: 과학기술정보통신부·정보통신기획평가원(IITP), Artificial Intelligence Convergence Innovation Human Resources Development, IITP-2025-RS-2023-00254592
- **프로젝트 라이선스**: [MIT License](LICENSE)
- **외부 코드 고지**: 포함된 nlohmann/json 헤더의 저작권·MIT 고지는 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)에 보존. 추가 의존성에는 각 라이선스 적용
- **연락처**: Junhyuk Kim · [jhkim@dgu.ac.kr](mailto:jhkim@dgu.ac.kr)

```bibtex
@misc{kim_ckks_eif,
  author = {Kim, Junhyuk and Kim, Dongwoo},
  title = {Efficient Indicator Function Evaluation over CKKS via Cost- and Error-Aware Polynomial Composition}
}
```

<!-- 출판 정보가 확정되면 연도·학술지·논문 URL·DOI와 인용 정보를 갱신합니다. -->
