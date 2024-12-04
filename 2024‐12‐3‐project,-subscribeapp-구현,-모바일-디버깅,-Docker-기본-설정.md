관련 Issue: #5 (이슈 번호)

# project, subscribeapp 구현, 모바일 디버깅, Docker 기본 설정

## 목차
- [ListView와 Pagination](#listview와-pagination)
- [Docker 기본 설정](#docker-기본 설정)
- [모바일 디버깅](#모바일-디버깅)

## ListView와 Pagination

### ListView 구현
```python
class ArticleListView(ListView):
    model = Article
    context_object_name = 'article_list'
    template_name = 'articleapp/list.html'
    paginate_by = 25
```

### 템플릿 구현 방식
```html
<!-- 기본 방식 -->
<div class="container">
    {% for article in article_list %}
    <a href="{% url 'articleapp:detail' pk=article.pk %}">
        <div>
            <img src="{{ article.image.url }}" alt="">
        </div>
    </a>
</div>

<!-- snippets 사용 방식 -->
<div class="container">
    {% for article in article_list %}
    <a href="{% url 'articleapp:detail' pk=article.pk %}">
        {% include 'snippets.card.html' with article=article %}
    </a>
</div>
```

### Pagination 구현
```html
<div style="text-align: center; margin:1rem 0;">
    {% if page_obj.has_previous %}
    <a href="{% url 'articleapp:list' %}?page={{ page_obj.previous_page_number }}"
      class="btn btn-secondary rounded-pill">
        {{ page_obj.previous_page_number }}
    </a>
    {% endif %}
    
    <a href="{% url 'articleapp:list' %}?page={{ page_obj.number }}"
      class="btn btn-secondary rounded-pill active">
        {{ page_obj.number }}
    </a>
    
    {% if page_obj.has_next %}
    <a href="{% url 'articleapp:list' %}?page={{ page_obj.next_page_number }}"
      class="btn btn-secondary rounded-pill">
        {{ page_obj.next_page_number }}
    </a>
    {% endif %}
</div>
```

## Docker 기본 설정

### Dockerfile 작성
```dockerfile
FROM python:3.13.0
WORKDIR /home/
RUN git clone https://github.com/Lee-Daae/clonecoding.git
WORKDIR /home/pragmatic/
RUN pdm import requirements.txt 
RUN pdm add gunicorn
RUN python manage.py migrate
EXPOSE 8000
CMD ["gunicorn", "pragmatic.wsgi", "--bind", "0.0.0.0:8000"]
...
```

### Docker 필수 명령어
- 컨테이너 확인: `docker container ls`
- Portainer 설치:
```bash
docker volume create portainer_data
docker run -d -p 9000:9000 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```

### 의존성 관리
requirements.txt 생성:
```bash
pdm export -o requirements.txt --without-hashes
```

## 모바일 디버깅

### 서버 설정
1. 서버 실행:
```bash
python manage.py runserver 0.0.0.0:8000
```

2. settings.py 설정:
```python
ALLOWED_HOSTS = ['*']
```

3. 모바일 뷰포트 설정:
```html
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
```

4. IP 확인 후 모바일에서 접속:
```
http://컴퓨터IP:8000
```