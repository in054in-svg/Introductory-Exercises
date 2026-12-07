from fastapi import FastAPI, HTTPException

from pydantic import BaseModel



app = FastAPI()



students = \[

&#x20;  	{"id": 1, "name": "moshe", "age": 20, "city": "jerusalem"},

&#x20;  	{"id": 2, "name": "ben", "age": 24, "city": "natanya"},

&#x09;{"id": 2, "name": "avi", "age": 35, "city": "netivot"}

]



class StudentIn(BaseModel):

&#x20;   name: str

&#x20;   age: int

&#x20;   city: str





@app.get("/students/{student\_id}")

def get\_student(student\_id):

&#x20;   for student in students:

&#x20;       if student\["id"] == student\_id:

&#x20;           return student

&#x20;   raise HTTPException(status\_code=404, detail="student not found")





@app.get('/students')

def get\_students(city = None):

&#x09;result = \[]

&#x20;   	for student in students:

&#x20;       	if student\["city"] == city:

&#x20;           		result.append(student)

&#x20;  	 return result 





@app.post("/students", status\_code=201)

def create\_student(student: StudentIn):

&#x20;   if student.age < 16:

&#x20;       raise HTTPException(status\_code=400, detail='Age must be over 16')

&#x20;   new\_student = {'id': students\[-1]\['id'] + 1, 'name': student.name,

&#x20;                  "age": student.age, "city": student.city}

&#x20;   students.append(new\_student)

&#x20;   return new\_student





**4.**

1.

422 לא שלחו שדה של הסכמה או שלחו שדה מטיפוס לא מתאים

400 שלחו שדה לא מתאים מבחינת וולידציה שהוסיפו בנפרד



2\.

422

400

422



