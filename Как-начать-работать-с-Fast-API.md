![alt](https://img.freepik.com/premium-vector/start-work-illustration-flat-line_220346-180.jpg?semt=ais_hybrid)

## Требования

Установленный Python 3.8 или выше

## Установка

    pip install fastapi uvicorn

- fastapi - сам фреймворк
- uvicorn - сервер, который будет запускать наше приложение

## Написание основного файла проекта

    from fastapi import FastAPI
  
    app = FastAPI()
   
    @app.get("/")
    def root():
        return {"message": "Привет, мир!"}

Таким образом выглядит простейшее приложение, где при обращении к адресу "/" мы получим сообщение "Привет, мир!".

## Запуск приложения

    uvicorn main:app --reload

- main:app - файл main.py и переменная app внутри него
- --reload - автоматически перезапускать сервер при изменениях кода

## Проверка работы

При переходе в браузере по адресу 

    http://localhost:8000 

мы увидим сообщение 

{"message":"Привет, мир!"}

Для открытия документации Swagger UI и тестирования запросов достаточно перейти по адресу

    http://localhost:8000/docs

Также можно воспользоваться альтернативной документацией ReDoc:

    http://localhost:8000/redoc