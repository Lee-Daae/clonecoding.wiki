관련 Issue: [#7](https://github.com/Lee-Daae/clonecodingg/issues/7)

# 도커 배포

## 정적 콘텐츠 관리
- Django의 정적 콘텐츠를 한 곳에 모으기 위해 사용하는 명령어: `python manage.py collectstatic`
- 이 명령어는 Nginx와 연결해야 하는 새로운 디렉토리 경로를 생성

## 환경 분리
### 개발 환경과 배포 환경 분리
- 개발 환경과 배포 환경을 분리
- 환경 간에 다른 설정만 분리

### 구현:
1. 설정을 위한 새 폴더 생성
2. Python 패키지로 만들기 위해 `__init__.py` 추가
3. 기존 `settings.py`를 `base.py`로 이름 변경
4. 각 환경에 맞는 `deploy.py`와 `local.py` 생성
5. 두 환경의 기본 설정:
```python
import environ, os
from .base import *

env = environ.Env(
    DEBUG=(bool, False)
)

environ.Env.read_env(os.path.join(BASE_DIR, '.env'))

SECRET_KEY = env('SECRET_KEY')
DEBUG = True
ALLOWED_HOSTS = ['*']
```

### 배포 환경 특정 설정
```python
DEBUG = FALSE

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "django",
        "USER": "django",
        "PASSWORD": "password1234",
        "HOST": "mariadb",
        "PORT": "3306",
    }
}
```

## MariaDB 컨테이너 설정
### 볼륨 설정
- 데이터 지속성을 위한 네임드 볼륨 생성
- 참고: [MariaDB 도커 공식 이미지](https://hub.docker.com/_/mariadb)
- 데이터 유지를 위한 중요 경로: `/var/lib/mysql`

### 환경 변수
- MariaDB 공식 환경 변수를 사용하여 구성
- 문서: [MariaDB 서버 도커 환경 변수](https://mariadb.com/kb/en/mariadb-server-docker-official-image-environment-variables/)

## 도커 스택과 스웜
### 컨테이너의 한계
1. 반복적인 설정
   - 이미지가 조금만 변경되어도 설정을 다시 해야 함
   - 스택 파일을 사용하여 컨테이너 동시 배포
   - Docker Compose도 비슷한 기능 제공

2. 컨테이너 복구
   - 컨테이너 종료와 재부팅의 어려움
   - 컨테이너를 서비스로 승격하여 자동 재부팅

### 도커 스웜
- 도커 시스템은 노드(가상 서버)에서 실행됨
- 스웜은 여러 노드를 하나의 서버처럼 보이게 클러스터링

## 참고 링크
- MariaDB 도커 허브: https://hub.docker.com/_/mariadb
- 도커 스웜 문서: https://docs.docker.com/engine/swarm/