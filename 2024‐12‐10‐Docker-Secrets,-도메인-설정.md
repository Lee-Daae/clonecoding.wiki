# Docker Secrets, 도메인 설정 

## Docker Secrets
컨테이너 실행 시 필요한 서비스에만 제한적으로 시크릿을 제공

## 시크릿 설정 방법
Portainer에서 다음 시크릿들을 생성
- `MYSQL_PASSWORD`: MariaDB 사용자 비밀번호
- `MYSQL_ROOT_PASSWORD`: MariaDB root 계정 비밀번호
- `DJANGO_SECRET_KEY`: Django 애플리케이션의 보안 키

## Docker Compose 설정

```yaml
version: "3.7"

services:
  nginx:
    image: nginx:1.19.5
    networks:
      - network
    volumes:
      - /home/django_course/nginx.conf:/etc/nginx/nginx.conf
      - static-volume:/data/static
      - media-volume:/data/media
    ports:
      - 80:80

  django_container_gunicorn:
    image: django_test_image:5
    networks:
      - network
    volumes:
      - static-volume:/home/경로/staticfiles
      - media-volume:/home/경로/media
    secrets:
      - MYSQL_PASSWORD
      - DJANGO_SECRET_KEY

  mariadb:
    image: mariadb:10.5
    networks:
      - network
    volumes:
      - maria-database:/var/lib/mysql
    secrets:
      - MYSQL_PASSWORD
      - MYSQL_ROOT_PASSWORD
    environment:
      MYSQL_DATABASE: django
      MYSQL_USER: django
      MYSQL_PASSWORD_FILE: /run/secrets/MYSQL_PASSWORD
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/MYSQL_ROOT_PASSWORD

networks:
  network:

volumes:
  static-volume:
  media-volume:
  maria-database:

secrets:
  DJANGO_SECRET_KEY:
    external: true
  MYSQL_PASSWORD:
    external: true
  MYSQL_ROOT_PASSWORD:
    external: true
```

## Django 설정 (deploy.py)

```python
from .base import *

def read_secret(secret_name):
    file = open('/run/secrets/' + secret_name)
    secret = file.read()
    secret = secret.rstrip().lstrip()
    file.close()
    return secret

SECRET_KEY = read_secret('DJANGO_SECRET_KEY')
DEBUG = False
ALLOWED_HOSTS = ['*']

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": "django",
        "USER": "django",
        "PASSWORD": read_secret('MYSQL_PASSWORD'),
        "HOST": "mariadb",
        "PORT": "3306",
    }
}
```

## 도메인 설정 및 HTTPS

### 1. 도메인 구매 및 기본 설정
1. 가비아에서 원하는 도메인을 구매
2. 가비아 로그인 후 구매한 도메인의 관리 페이지로 이동
3. DNS 정보 수정을 위해 '도메인 관리' 메뉴를 선택

### 2. AWS Route 53 설정
1. AWS Console에서 Route 53 서비스로 이동
2. '호스팅 영역 생성'을 클릭
3. 도메인 이름과 설명을 입력하고 생성
4. 생성된 호스팅 영역에서 NS(네임서버) 레코드 정보를 확인
   - ns-1253.awsdns-28.org
   - ns-895.awsdns-47.net
   - ns-1650.awsdns-14.co.uk
   - ns-57.awsdns-07.com

### 3. 가비아 네임서버 설정
1. 가비아의 도메인 관리에서 '네임서버 설정' 메뉴로 이동
2. AWS Route 53에서 제공받은 4개의 네임서버 주소를 입력
3. 적용 버튼을 클릭하여 설정을 저장

### 4. Route 53 레코드 설정
1. Route 53 호스팅 영역에서 '레코드 생성'을 클릭
2. 서브도메인이 필요한 경우 레코드 이름에 입력
3. 값에 연결할 서버의 IP 주소를 입력

### 5. HTTPS 설정
1. AWS Certificate Manager(ACM)에서 SSL 인증서를 발급
2. Application Load Balancer 생성
   - 리스너 구성: HTTP(80), HTTPS(443)
   - 보안 그룹 설정: 80, 443 포트 인바운드 허용
   - 대상 그룹 설정: EC2 인스턴스 또는 IP 주소 등록

## 기타
- 모든 시크릿 값은 직접 소스 코드에 포함하지 않고 Docker Secrets를 통해 관리
- 배포 환경에서는 DEBUG = False로 설정
- 시크릿 파일 경로가 올바른지 확인
