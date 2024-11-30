관련 Issue: #3 (이슈 번호)

## VSCode Django 자동완성(auto import) 문제 해결

### 방법 1. manage.py 위치와 VSCode _이렇게 해도 자동완성 안됐음_
- Django 프로젝트의 루트 폴더(manage.py가 있는 위치)를 직접 열어야 함
- 상위 폴더나 다른 폴더에서 작업 시 자동완성 작동 안 함
e.g. 잘못된 방법:
ifnpin 폴더를 VSCode로 열기
또는 다른 아무 폴더를 열고 작업

#### 이유
- VSCode는 manage.py 위치를 기준으로 프로젝트 구조 인식
- 다른 폴더에서 열면 상대 경로 문제 발생
- Eclipse와 달리 Django 프로젝트 구조를 수동으로 인식시켜야 함

### 방법 2. settings.json 설정 추가 
[settings.json 여는 방법](https://hackmd.io/@essensee-post/SyuqswX9d)

#### 필요한 설정 코드
```json
{
   "workbench.colorTheme": "Visual Studio Light",
   "python.analysis.extraPaths": [".venv/lib/python3.13/site-packages"],
   "python.autoComplete.extraPaths": [".venv/lib/python3.13/site-packages"],
   "python.analysis.autoImportCompletions": true,
   "python.analysis.indexing": true,
   "python.analysis.packageIndexDepths": [
       {
           "name": "django",
           "depth": 10,
           "includeAllSymbols": true
       },
       {
           "name": "rest_framework",
           "depth": 10,
           "includeAllSymbols": true
       }
   ]
}
```

[설정 코드 참고 링크](https://www.reddit.com/r/django/comments/y6gsic/auto_import_for_vscode/?rdt=38199)

cf) 문제를 해결하려다 Auto Import 확장 프로그램을 설치했는데 해결되지 않았고 settings.json 파일 수정 후 적용되어 자동 완성이 빨라졌다.

## Accountapp 구현

### 주요 구현 포인트
- Django의 기본 User 모델 활용
- UserCreationForm을 통한 회원가입 구현
- CreateView를 상속한 클래스 기반 뷰 사용

### URL 패턴 'accountapp:hello_world' `앱이름:URL이름`
accountapp:hello_world는 /account/hello_world/와 같은 실제 URL로 변환

#### 1. urls.py에서 앱 네임스페이스 설정
```python
# accountapp/urls.py
app_name = "accountapp"  # 네임스페이스 설정

urlpatterns = [
   path('hello_world/', hello_world, name='hello_world'),  # URL 이름 설정
]
```
#### 2. 템플릿에서 사용
```html
<form action="{% url 'accountapp:hello_world' %}" method="post">
```