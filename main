from flask import Flask,request
import psycopg2

app = Flask(__name__)

conn = psycopg2.connect(
    host="localhost",
    database="medical_db",
    user="sreeraj",
    password="sreeraj"
)

@app.route('/')
def home():
    return "Flask connected successfully"
    
@app.route('/testdb')
def testdb():

    cur.execute("SELECT current_database();")

    db = cur.fetchone()

    return str(db)
    
    
@app.route("/patients")
def patients():
     cur.execute("SELECT * FROM patients;")
     data = cur.fetchall()
     return str(data)
     
@app.route("/doctorregister",methods=['POST'])
def doctorregister():
     doctor_id=request.form['doctor_id']
     name=request.form['name']
     specialization=request.form['specilization']
     hospital_name=request.form['hospital_name']
     phone=request.form['phone']
     
    cur = conn.cursor()

    cur.execute(
        """
        INSERT INTO doctor
        (doctor_id, name, specialization, hospital_name, phone)
        VALUES (%s, %s, %s, %s, %s)
        """,
        (doctor_id, name, specialization, hospital_name, phone)
    )

    conn.commit()
    cur.close()

    return "Doctor registered successfully"
    
 
    
cur=conn.cursor()

if __name__ == '__main__':
    app.run(debug=True, port=5001)
