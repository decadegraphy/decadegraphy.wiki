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