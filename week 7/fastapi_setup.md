**1.**



mkdir hello-api

cd hello-api

python -m venv .venv

.venv\\Scripts\\Activate

pip install fastapi\[standard]

pip install uvicorn





**2.**



from fastapi import FastAPI

app = FastAPI()

@app.get('/')

def hello():

&#x20;   return {"message": "Hello from my first server!"}



uvicorn main:app --reload

http://127.0.0.1:8000/docs





**3.**



ב

ד

ה

ג

א



**5.**



יש  שם אפשרות לשלוח בקשות לשרת

גולשים לכתובת השרת עם

/docs 



