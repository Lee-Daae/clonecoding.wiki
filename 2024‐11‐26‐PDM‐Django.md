관련 Issue: #1 (이슈 번호)

# PDM으로 Django 가상환경 설정부터 서버 실행까지 (Mac, VSCode)

## 1. PDM 설치

### PDM 설치 및 오류 해결
- [PDM 공식 설치 가이드](https://pdm-project.org/en/latest/#__tabbed_1_1) 참조
- 설치 중 인증서 오류 발생 시 [certificate verify failed 해결 방법](https://kirinman.tistory.com/138) 참조

### 환경변수 설정
PDM 설치 완료 후:
```bash
# zshrc 파일 생성 및 편집
touch ~/.zshrc
nano ~/.zshrc

# 아래 내용 추가
export PATH="/Users/lee/Library/Python/3.13/bin:$PATH"

# 저장 및 종료
# Ctrl + X
# Y (Yes)
# Enter

# 설정 적용
source ~/.zshrc
```
## 2. Django 프로젝트 설정
- PDM vs pip 차이점

 pip: 글로벌 설치로 즉시 사용 가능
 PDM: 프로젝트별 가상환경 관리를 위해 init 필요

- PDM으로 Django 설치 및 프로젝트 생성
```bash
# 1. PDM 초기화
pdm init
# - Python 인터프리터 선택: 0 입력
# - 프로젝트 이름: django-test
# - Project version: Enter (기본값)
# - Build 질문: n 또는 Enter

# 2. Django 설치
pdm add django

# 3. Django 프로젝트 생성
pdm run django-admin startproject pragmatic
```
## 3. 가상환경 설정
가상환경 확인 및 활성화
```bash
# 가상환경 목록 확인
pdm venv list

# 가상환경 활성화
source .venv/bin/activate
```

## 4. Django 서버 실행
```bash
# pragmatic 폴더로 이동
cd pragmatic

# 마이그레이션
pdm run python manage.py migrate

# 서버 실행
pdm run python manage.py runserver
```
## 주요 파일 구조
```bash
Copyifnpin/
├── .venv/              # 가상환경
├── .pdm-python         # PDM 설정
├── pdm.lock           # 의존성 잠금 파일
├── pyproject.toml     # 프로젝트 설정
└── pragmatic/         # Django 프로젝트
```

## 참고사항
PDM은 자동으로 가상환경을 관리하므로 별도의 venv나 virtualenv가 불필요
