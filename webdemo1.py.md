# Python / Flask
https://www.digitalocean.com/community/tutorials/how-to-make-a-web-application-using-flask-in-python-3
https://flask.palletsprojects.com/en/3.0.x/quickstart/#
https://flask.palletsprojects.com/en/3.0.x/installation/

```
$ mkdir myproject
$ cd myproject
$ python3 -m venv .venv

$ . .venv/bin/activate
$ source .venv/bin/activate

pip install Flask
```

```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"

```