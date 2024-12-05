# Django 프로젝트 설정 및 Docker 배포 가이드

## 목차
1. [홈 페이지 설정](#홈-페이지-설정)
2. [Material Icons 추가](#material-icons-추가)
3. [환경 변수 설정](#환경-변수-설정)
4. [Docker와 Nginx 연결](#docker와-nginx-연결)
5. [정적 파일 처리](#정적-파일-처리)
6. [Docker Volume](#docker-volume)
7. [Subscription 기능 구현](#subscription-기능-구현)
8. [Gunicorn 설정](#gunicorn-설정)

## 홈 페이지 설정
홈 페이지를 ArticleListView로 설정:
```python
path('', ArticleListView.as_view(), name='home'),
```
## Material Icons 추가
Google Material Icons를 사용하여 아이콘 추가:
htmlCopy<a class="material-icons" href="{% url 'accountapp:update' pk=user.pk %}">
    settings
</a>
<a class="material-icons" href="{% url 'accountapp:delete' pk=user.pk %}">
    cancel
</a>

[Google Material Icons](https://material.io/resources/icons/?style=baseline)
[Google Material Icons Github](https://github.com/google/material-design-icons)

##환경 변수 설정

django-environ 설치:
Copypdm add django-environ

settings.py에 추가:
pythonCopyimport environ
import os

env = environ.Env(
    DEBUG=(bool, False)
)

BASE_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
environ.Env.read_env(os.path.join(BASE_DIR, '.env'))

SECRET_KEY = env('SECRET_KEY')

.env 파일 생성 및 SECRET_KEY 설정:
CopySECRET_KEY=your_secret_key_here


##Docker와 Nginx 연결

Docker 네트워크 내에서 컨테이너 이름이 도메인 역할
Nginx에서 Django 컨테이너로 요청 전달 방법: Docker 네트워크 사용

Gunicorn Nginx 기본 설정:
nginxCopyserver {
    listen 80;
    server_name example.org;
    access_log  /var/log/nginx/example.log;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
##정적 파일 처리

Django 컨테이너의 static content 수집:
Copypython manage.py collectstatic

수집된 static content를 Nginx 컨테이너와 연결

##Docker Volume

Bind Volume: 호스트 서버와 Django 컨테이너 간 파일 동기화
Named Volume: Docker 내부에 볼륨 생성 후 컨테이너에 연결 (미디어와 정적 파일용)

##Subscription 기능 구현
pythonCopy@method_decorator(login_required, 'get')
class SubscriptionListView(ListView):
    model = Article
    context_object_name = 'article_list'
    template_name = 'subscribeapp/list.html'
    paginate_by = 5

    def get_queryset(self):
        projects = Subscription.objects.filter(user=self.request.user).values_list("project")
        article_list = Article.objects.filter(project__in=projects)
        return article_list
##Gunicorn 설정
Dockerfile에 Gunicorn 설치 및 실행 명령 추가:
dockerfileCopyFROM python:3.13.0
WORKDIR /home/
RUN git clone https://github.com/Lee-Daae/clonecoding.git
WORKDIR /home/clonecoding/
...