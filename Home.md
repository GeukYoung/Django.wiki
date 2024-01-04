# VScode 가상환경 설정

powershell 환경변수 추가

![image](https://github.com/GeukYoung/Django/assets/113483400/48e68b47-1ef8-4951-b984-279a5477a0bc)
![image](https://github.com/GeukYoung/Django/assets/113483400/adad4cb2-4916-4b31-b7df-2a4fb292a682)

가상환경생성

`C:\파일경로> python -m venv 폴더이름`

Python:인터프리터 선택 -> 가상 python

powershell에서 (가상환경이름) 출력 확인

장고 shell 실행 (디버그환경)

`python manage.py shell`

# Django 프로젝트 만들기

1. 프로젝트 생성

`django-admin startproject config .`

2. Django 실행

`python manage.py makemigrations`

`python manage.py migrate`

`python manage.py runserver`

### 오류 발생시(DLL load failed)
https://dduniverse.tistory.com/entry/ImportError-DLL-load-failed-while-importing-sqlite3-%EC%A7%80%EC%A0%95%EB%90%9C-%EB%AA%A8%EB%93%88%EC%9D%84-%EC%B0%BE%EC%9D%84-%EC%88%98-%EC%97%86%EC%8A%B5%EB%8B%88%EB%8B%A4

# 앱 생성하기

1. 앱 생성

`django-admin startapp 앱이름`

2. config/settings.py의 INSTALLED_APPS에서 해당 앱 등록

`INSTALLED_APPS = [
    'common.apps.CommonConfig',
    "pybo.apps.PyboConfig", ...`

2. config/urls.py에 주소 맵핑

`urlpatterns = [
    path("admin/", admin.site.urls),
    path('pybo/', include('pybo.urls')),
    path('common/', include('common.urls')),
]`

3. 새로 생성한 앱 폴더내 urls.py 생성

`app_name = 'common' urlpatterns = []`

3. sql viewer
https://sqlitebrowser.org/dl/

# Service

Gunicorn 명령어 (가상환경진입 후)

`(mysite) ubuntu@jumpto:~/projects/mysite$ gunicorn --bind 0:8000 config.wsgi:application`

`(mysite) ubuntu@jumpto:~/projects/mysite$ gunicorn --bind unix:/tmp/gunicorn.sock config.wsgi:application`

Nginx 재시작(service파일 변경 후, mysite는 설정한 파일명)

`sudo systemctl stop mysite.service`

`sudo systemctl restart mysite.service`

`sudo systemctl status mysite.service`

Nginx 재시작(service파일 변경 전)

`sudo systemctl restart nginx.service`

`sudo systemctl status nginx.service`
