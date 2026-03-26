# 프로젝트명: SNOW(Smart Note Organizer for Web)
* 프로젝트 목표: AI 모델에게 ppt, pdf 등의 형식의 강의자료를 업로드 및 학습시켜 사용자가 공부하고자 하는 과목의 시험 문제를 생성하도록 한다.

# 활용할 AI 모델 알아보기
# 임베딩 모델(Embedding Model)
* 임베딩 모델: 이미지나 텍스트 등 복잡한 데이터를 컴퓨터가 이해할 수 있는 고차원 숫자 나열인 벡터로 변환하는 AI 모델
## 모델명: `qwen3-embedding:0.6b`
* 텍스트 의미를 벡터로 변환하는 역할을 수행 가능한 임베딩 모델
> 예시
```
"스택은 LIFO 구조"
→ [0.12, -0.44, ..., 0.91]
```
# 임베딩 모델의 데이터 변환과 저장 과정
## 전체적인 흐름
```
강의 자료 입력 → 텍스트 추출 → 텍스트 전처리 (문장 분리) → 임베딩 생성 → 벡터 저장 → 유사도 계산 → 기능 활용 (문제 생성 / 요약 / 검색)
```
## 1. 강의 자료 텍스트 추출
* 임베딩 모델은 텍스트만 처리 가능하므로 강의 자료에서 별도로 텍스트를 변환해야함.

### PDF 텍스트 추출
* Python 라이브러리를 이용해 처리 가능. 라이브러리는 PyPDF2나 pdfplumber 활용 가능

```
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = ""
    for page in pdf.pages:
        text += page.extract_text()
```

### PPT 텍스트 추출
* 마찬가지로 Python 라이브러리를 이용해 처리 가능. python-pptx 라이브러리 활용 가능

```
from pptx import Presentation

def extract_text_from_ppt(file_path):
    prs = Presentation(file_path)
    text = ""

    for slide in prs.slides:
        for shape in slide.shapes:
            if hasattr(shape, "text"):
                text += shape.text + "\n"

    return text

text = extract_text_from_ppt("lecture.pptx")
print(text)
```

## 2. 텍스트 전처리
* 추출된 텍스트를 그대로 쓰지 않고 문장 단위로 분리하고, 불필요한 공백을 제거한다.

> Python 코드
```
import re

def split_sentences(text):
    sentences = re.split(r'[.!?]\s+', text)
    return [s.strip() for s in sentences if len(s) > 10]

sentences = split_sentences(text)
```

```
"강의 자료를 업로드한다 텍스트를 추출한다"
```
이런 텍스트를
```
"강의 자료를 업로드한다"
"텍스트를 추출한다"
```
이런 식으로 바꾸어준다.

## 3. 임베딩 생성
* 이 단계에서 `qwen3-embedding:0.6b` 모델을 사용한다.
* 문장을 벡터로 변환한다. 

> Python 코드
```
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("Qwen/Qwen3-Embedding-0.6B")

embeddings = model.encode(sentences)
```

과정
```
문장 → 모델 입력 → [0.21, -0.33, ..., 0.68] 같은 벡터 숫자로 변환
```

## 4. 벡터 저장












# 생성 모델
* 생성 모델: 학습한 데이터의 패턴과 확률 분포를 학습하여 기존 데이터와 유사한 새로운 콘텐츠(이미지, 텍스트, 오디오 등)를 생성하는 AI 모델
## 모델명: `qwen3:4b-q4_K_M`
* 텍스트를 이해하고 생성까지 가능한 경량 대형 언어 모델
* 질문 답변, 요약, 문제 생성 등의 역할 수행 가능



















