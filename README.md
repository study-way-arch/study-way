# study-way
STUDY WAY Education Center Website

from flask import Flask, render_template

app = Flask(__name__)

# Главная страница STUDY WAY
@app.route("/")
def home():
    return render_template("index.html")


# Страница проверки работы сайта
@app.route("/status")
def status():
    return {
        "website": "STUDY WAY",
        "status": "online",
        "message": "Сайт работает успешно!"
    }


if __name__ == "__main__":
    app.run(
        host="127.0.0.1",
        port=5000,
        debug=True
    )
