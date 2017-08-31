关于项目开发环境的描述。

完整的开发环境包括：

1. NodeJS环境
2. Python环境

在64bit的 Ubuntu 16.04.3 / macOS 10.12.6 / Windows 7 下测试通过。生产环境是 Ubuntu 16.04.3 64bit。

# Nodejs环境

开发环境使用Nodejs6，推荐Nodejs v6.11.2。

<pre>
$ npm install
$ npm run watch
</pre>

# Python环境

开发环境使用Python3，推荐Python3.5.2。

<pre>
$ pip install -r requirements/local.txt
$ python3 manage.py runserver

Django version 1.10.7, using settings 'config.settings.local'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
</pre>

在执行`npm run watch`前访问Django开发服务器的页面会提示 `Error reading webpack-stats.json`

## Database

默认开发环境数据库是sqlite，[名称decadegraphy.db](https://github.com/decadegraphy/decadegraphy/blob/master/config/settings/base.py#L120)。生产环境使用mysql数据库，安装官方源的[mariadb-server](https://github.com/decadegraphy/ansible/blob/master/roles/mysql/tasks/main.yaml#L3)。

使用Django [Migrations](https://docs.djangoproject.com/en/1.10/topics/migrations/)操作数据库。

<pre>
$ python3 manage.py makemigrations
$ python3 manage.py migrate
</pre>

如果要使用[Django admin site](https://docs.djangoproject.com/en/1.10/ref/contrib/admin/)，需要创建superuser：

<pre>
$ python3 manage.py createsuperuser
</pre>

## django-allauth

访问`/admin/`，登录Django admin site，选择`Social Account -> Social applications -> Add social application`，输入Client id/Secret key，添加Social application：

![django-allauth](http://res.cloudinary.com/dgcdn/image/upload/c_scale,w_680/documents/sc-django-admin-site-django-allauth.png)

引导用户访问`/accounts/{PROVIDER}/login/?process=login`进行OAuth授权。