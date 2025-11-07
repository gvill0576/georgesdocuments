# CODE PLATOON: Progressive Learning Guide
## How Each Week Builds on the Last

**🎯 Your Learning Journey: From Terminal to Cloud Architect**

This guide focuses on understanding the **progression** and **connections** between concepts, not just learning isolated skills.

---

## 📊 THE BIG PICTURE: Bottom-Up Architecture

```
Week 4: Cloud Architecture (VPC, Networking, System Design)
         ↑ builds on
Week 3: Cloud Services & Containers (AWS Services, Docker)
         ↑ builds on  
Week 2: Backend Development (Python, Databases, Web APIs)
         ↑ builds on
Week 1: Operating System Foundation (UNIX, Shell, SSH)
```

**Why This Order?**
- You can't deploy to cloud without understanding servers (Week 1)
- You can't build web apps without knowing programming (Week 2)
- You can't use cloud services without understanding web development (Week 3)
- You can't architect systems without knowing the components (Week 4)

---

## WEEK 1: Foundation Layer - "Learning to Walk"

### Core Theme: "Master the environment where everything runs"

**The Essential Question:** How do you control a computer without a graphical interface?

### What You Must Master:

#### 1. Terminal Confidence (Days 1-2)

**Why it matters:** Everything in DevOps happens in the terminal

**Key Skills:**
- Navigate filesystem blindfolded
- Understand what `ls -la` output means
- Use `sudo` without fear

**Critical Commands:**
```bash
cd /path/to/directory    # Navigate
ls -la                   # List files with permissions
sudo command             # Run as administrator
chmod 600 key.pem        # Set permissions
```

**Builds to:** You'll use these exact commands on EC2 instances (Week 2), inside Docker containers (Week 3), across VPC instances (Week 4)

#### 2. File Permissions (Days 1-2)

**Why it matters:** Security is built on permissions

**The Core Pattern:**
```
-rwxr-xr-x
│││ │││ │││
│││ │││ │││
Owner Group Others
```

**Key Understanding:**
```bash
chmod 600 file  # Only owner can read/write
chmod 755 file  # Owner full control, others can read/execute
chmod 644 file  # Owner read/write, others read-only
```

**Builds to:**
- Week 2: SSH keys need 600, `.env` files need 600
- Week 2: Web servers need 755 for directories, 644 for files
- Week 3: Docker containers run as specific users
- Week 4: Security principles mirror permission concepts

**The Connection Pattern:**
```bash
# Week 1: Learn this
chmod 600 mykey.pem

# Week 2: Use it here
ssh -i mykey.pem ubuntu@ec2-instance.amazonaws.com
# SSH refuses to work if key has wrong permissions!

# Week 3: Docker uses same concept
USER appuser  # Run container as non-root user (security)
```

#### 3. Shell Scripting (Day 3)

**Why it matters:** Automation is the essence of DevOps

**The Core Pattern:**
```bash
#!/bin/bash

# Check if something exists
if [ -f file.txt ]; then
    echo "File exists"
fi

# Loop through items
for item in *.txt; do
    process "$item"
done
```

**Builds to:** You'll use this exact pattern for:
- Week 2: Deployment automation scripts
- Week 2: Database backup scripts  
- Week 3: Docker entrypoint scripts
- Week 4: Multi-server deployment scripts

**Real Example of Progression:**
```bash
# Week 1: Learn if statements
if [ -f config.txt ]; then
    echo "Config found"
fi

# Week 2: Check if service is running
if systemctl is-active --quiet myapp; then
    echo "App is running"
else
    echo "Starting app..."
    sudo systemctl start myapp
fi

# Week 3: Check if Docker container is healthy
if docker ps | grep -q myapp; then
    echo "Container running"
else
    docker run -d myapp
fi
```

#### 4. SSH - Remote Access (Day 4)

**Why it matters:** You never physically touch cloud servers

**The Core Pattern:**
```bash
ssh user@hostname                    # Connect
scp file.txt user@hostname:/path/    # Copy file TO remote
scp user@hostname:/path/file.txt .   # Copy file FROM remote
```

**Builds to:**
- Week 2: Every EC2 interaction uses SSH
- Week 2: Deploy code with `scp`
- Week 3: Manage Docker hosts remotely
- Week 4: Access instances in VPC

**The Evolution:**
```bash
# Week 1: Basic SSH
ssh user@server

# Week 2: Deploy Flask app
ssh -i key.pem ubuntu@ec2-ip
scp app.py ubuntu@ec2-ip:/home/ubuntu/myapp/
ssh ubuntu@ec2-ip "cd myapp && python3 app.py"

# Week 3: Deploy Docker container
ssh docker-host
docker pull myimage
docker run -d -p 80:5000 myimage

# Week 4: Jump through bastion host (VPC security)
ssh bastion-host
ssh private-instance  # Access instance in private subnet
```

### Week 1 Checkpoint Questions:

**Can you:**
- [ ] Explain what `chmod 755 script.sh` does and why you'd use it?
- [ ] Write a shell script that loops through files and processes them?
- [ ] SSH into a server and copy files back and forth?
- [ ] Understand why SSH keys need 600 permissions?

**Critical Test:** Can you navigate a server using only terminal commands?

**If NO → Review Week 1 thoroughly**
**If YES → Ready for Week 2! 🎉**

---

## WEEK 2: Application Layer - "Learning to Build"

### Core Theme: "Create applications that store and serve data"

**The Essential Question:** How do you build applications that are accessible via the web?

### The Progression:
1. **Python (Day 1)** → Language to write applications
2. **PostgreSQL (Day 2)** → Place to store application data  
3. **Flask (Day 3)** → Make applications accessible via web
4. **EC2 (Day 4)** → Make applications accessible to the world

### How Week 1 Connects:

| Week 1 Skill | Week 2 Application |
|--------------|-------------------|
| Terminal navigation | Navigate EC2 filesystem |
| File permissions | Secure `.env` files (600), make scripts executable (755) |
| Shell scripts | Deployment automation |
| SSH | Connect to EC2, transfer files |

#### 1. Python OOP (Day 1)

**Why it matters:** You need a language to write applications

**The Core Pattern:**
```python
class Something:
    def __init__(self, data):
        self.data = data
    
    def do_something(self):
        return self.data.upper()

# Create instance
obj = Something("hello")
result = obj.do_something()  # "HELLO"
```

**Key Understanding:**
- **Class** = Blueprint (cookie cutter)
- **Object** = Instance (actual cookie)
- **`__init__`** = Constructor (runs when object created)
- **`self`** = Reference to current instance

**Builds to:** You'll see this pattern in:
```python
# Week 2: Flask app
app = Flask(__name__)        # Object from Flask class

# Week 2: Database models
class User(db.Model):        # User is a class
    id = db.Column(...)

# Week 3: AWS clients
s3 = boto3.client('s3')      # Object from boto3
```

**The Connection:**
```python
# Week 2: Learn OOP fundamentals
class CSVReader:
    def __init__(self, filename):
        self.filename = filename
    
    def read_data(self):
        with open(self.filename) as f:
            return f.read()

# Week 2: Use it in Flask
from flask import Flask
app = Flask(__name__)  # Same pattern!

# Week 3: Use it with AWS
import boto3
polly = boto3.client('polly')  # Same pattern!
```

#### 2. PostgreSQL Databases (Day 2)

**Why it matters:** Applications need to store data permanently

**The Mental Model:**
```
Database = Excel workbook
Table = Individual spreadsheet  
Row = One record
Column = One field
```

**CRITICAL CONCEPT - Two Environments:**

```bash
# Bash Terminal (Linux commands)
ubuntu@ec2:~$ ls
app.py  requirements.txt  

ubuntu@ec2:~$ psql -U postgres -d mydb
# Now entering PostgreSQL...

# PostgreSQL Terminal (SQL commands)
mydb=# SELECT * FROM users;
 id | name  | email
----+-------+----------------
  1 | Alice | alice@email.com

mydb=# \q  # Exit PostgreSQL

# Back in Bash Terminal
ubuntu@ec2:~$
```

**You CANNOT mix commands:**
```bash
# ❌ WRONG - Linux command in PostgreSQL
mydb=# ls
ERROR: syntax error

# ❌ WRONG - PostgreSQL command in Bash
$ SELECT * FROM users;
bash: SELECT: command not found

# ✅ RIGHT - Use correct commands in each environment
$ psql -d mydb                    # Bash: Enter PostgreSQL
mydb=# SELECT * FROM users;       # PostgreSQL: Query database
mydb=# \q                         # PostgreSQL: Exit
$ ls                              # Bash: List files
```

**The Core SQL Pattern:**
```sql
-- CREATE: Add data
INSERT INTO users (name, email) VALUES ('Alice', 'alice@email.com');

-- READ: Query data
SELECT * FROM users WHERE name = 'Alice';

-- UPDATE: Modify data
UPDATE users SET email = 'new@email.com' WHERE name = 'Alice';

-- DELETE: Remove data
DELETE FROM users WHERE name = 'Alice';
```

**Builds to:**
```python
# Week 2: Connect Python to PostgreSQL
import psycopg
conn = psycopg.connect(host='localhost', database='mydb')

# Week 3: Connect Python to RDS (same code!)
conn = psycopg.connect(host='mydb.rds.amazonaws.com', database='mydb')
# Only the host changed! That's abstraction.
```

**Key Understanding:** Database connection strings are the SAME whether local or cloud:
```python
# Local PostgreSQL
psycopg.connect(host='localhost', ...)

# AWS RDS PostgreSQL  
psycopg.connect(host='xxxxx.rds.amazonaws.com', ...)

# Docker PostgreSQL
psycopg.connect(host='postgres-container', ...)
```

#### 3. Flask Web Framework (Day 3)

**Why it matters:** Make your application accessible via HTTP

**The Core Pattern:**
```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route('/api/resource', methods=['GET'])
def get_resource():
    # 1. Receive HTTP request
    # 2. Query database
    data = fetch_from_database()
    # 3. Return JSON response
    return jsonify(data)

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

**Key Understanding - HTTP Request Flow:**
```
1. Client makes request:     GET http://myapp.com/api/users
2. Flask route handles it:   @app.route('/api/users')
3. Function executes:        def get_users():
4. Query database:               cursor.execute('SELECT * FROM users')
5. Return response:              return jsonify(users)
6. Client receives JSON:     [{id: 1, name: "Alice"}, ...]
```

**REST API Pattern (used everywhere):**
```python
GET    /api/users       # Get all users
GET    /api/users/1     # Get user with ID 1
POST   /api/users       # Create new user
PUT    /api/users/1     # Update user 1
DELETE /api/users/1     # Delete user 1
```

**Builds to:**
- Week 3: Same pattern for AWS Polly integration
- Week 3: React calls these Flask endpoints
- Week 4: Multiple Flask apps = microservices

**The Evolution:**
```python
# Week 2: Basic Flask API
@app.route('/api/users')
def get_users():
    return jsonify([{"name": "Alice"}])

# Week 3: Flask + Database
@app.route('/api/users')
def get_users():
    cursor.execute('SELECT * FROM users')
    users = cursor.fetchall()
    return jsonify(users)

# Week 3: Flask + Database + AWS
@app.route('/api/synthesize', methods=['POST'])
def synthesize():
    text = request.json['text']
    
    # Call AWS Polly
    audio = polly_client.synthesize_speech(Text=text, ...)
    
    # Save to database
    cursor.execute('INSERT INTO generations ...')
    
    return jsonify({'audio_url': url})
```

#### 4. EC2 Deployment (Day 4)

**Why it matters:** Local apps are useless; production apps must be accessible globally

**The Production Stack:**
```
Internet → Nginx (port 80) → Gunicorn (port 5000) → Flask App → PostgreSQL
           Web Server          App Server          Your Code    Database
```

**Why Each Layer:**
- **Nginx:** Fast at serving static files (CSS, images), handles SSL
- **Gunicorn:** Runs multiple Python workers for concurrent requests
- **Flask:** Your application logic
- **PostgreSQL:** Persistent data storage

**The Deployment Process:**
```bash
# 1. SSH to EC2 (Week 1 skill!)
ssh -i key.pem ubuntu@ec2-instance

# 2. Install dependencies (Week 1 package managers!)
sudo apt update
sudo apt install python3-pip nginx postgresql

# 3. Set up application
git clone https://github.com/yourusername/yourapp.git
cd yourapp
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 4. Configure database (Week 2 SQL!)
sudo -u postgres createdb myappdb
psql -U postgres -d myappdb -f schema.sql

# 5. Set permissions (Week 1 permissions!)
chmod 600 .env
chmod 755 myapp/

# 6. Run with Gunicorn
gunicorn --bind 0.0.0.0:5000 app:app

# 7. Configure Nginx as reverse proxy
sudo nano /etc/nginx/sites-available/myapp
sudo systemctl restart nginx
```

**Key Understanding - Why Not Flask's Built-in Server?**
```
Flask built-in:
- Single-threaded (1 request at a time)
- Development only
- Not secure
- No process management

Gunicorn:
- Multi-worker (handles 100+ concurrent requests)
- Production-ready
- Secure
- Process management and monitoring
```

**Builds to:**
- Week 3: Deploy Docker containers to EC2
- Week 4: EC2 instances live in VPC subnets

### Week 2 Checkpoint Questions:

**Can you:**
- [ ] Write a Python class with methods and explain `self`?
- [ ] Create a database, insert data, and query it?
- [ ] Build a Flask REST API with GET/POST/PUT/DELETE endpoints?
- [ ] Deploy a Flask app to EC2 with Gunicorn + Nginx?

**Critical Test:** Trace a complete request flow:
```
User visits http://myapp.com/api/users
→ Nginx receives on port 80
→ Nginx forwards to Gunicorn on port 5000
→ Gunicorn passes to Flask
→ Flask route @app.route('/api/users') executes
→ Python queries PostgreSQL: SELECT * FROM users
→ PostgreSQL returns rows
→ Flask converts to JSON
→ Returns through Gunicorn → Nginx → User's browser
```

**If you can explain this flow, you understand Week 2!**

---

## WEEK 3: Integration Layer - "Learning to Compose"

### Core Theme: "Integrate cloud services and package applications"

**The Essential Question:** How do you build applications that use managed services and run consistently anywhere?

### The Progression:
1. **RDS (Day 1)** → Managed databases
2. **Polly (Day 2)** → AI services via APIs
3. **Full-Stack (Day 3)** → Connect all layers (React + Flask + PostgreSQL)
4. **Docker (Day 4)** → Package everything

### How Week 2 Connects:

| Week 2 Skill | Week 3 Application |
|--------------|-------------------|
| PostgreSQL | RDS is PostgreSQL in AWS |
| Flask APIs | Integrate AWS services |
| Python | Use boto3 (AWS SDK) |
| EC2 deployment | Deploy containers to EC2 |

#### 1. AWS RDS (Day 1)

**Why it matters:** Managing databases is hard (backups, scaling, security, updates)

**The Mental Shift:**
```python
# Week 2: You manage PostgreSQL
# - Install PostgreSQL yourself
# - Configure it yourself
# - Backup yourself
# - Update yourself
# - Scale yourself

conn = psycopg.connect(
    host='localhost',  # Your EC2 instance
    database='mydb'
)

# Week 3: AWS manages PostgreSQL for you
# - AWS installs it
# - AWS configures it
# - AWS backs it up automatically
# - AWS updates it automatically
# - AWS scales it for you

conn = psycopg.connect(
    host='mydb.abc123.rds.amazonaws.com',  # AWS-managed
    database='mydb'
)

# SAME Python code! Only host changes!
```

**What RDS Gives You:**
- ✅ Automatic backups (daily)
- ✅ Automatic updates (security patches)
- ✅ High availability (automatic failover)
- ✅ Easy scaling (resize with one click)
- ✅ Monitoring and metrics
- ✅ You focus on data, not infrastructure

**The Connection to Week 4:**
```
Your Flask app (Week 2) connects to database
   ↓
Week 2: Database on same EC2 instance
Week 3: Database on RDS (separate service)
Week 4: RDS in private subnet of VPC (secure architecture)
```

**Key Understanding:** It's still PostgreSQL! All your Week 2 SQL knowledge applies:
```sql
-- Same SQL works everywhere
SELECT * FROM users;
INSERT INTO users VALUES (...);
UPDATE users SET ...;
DELETE FROM users WHERE ...;
```

#### 2. AWS Polly (Day 2)

**Why it matters:** AI services are powerful but complex to build from scratch

**The Core Pattern for ALL AWS Services:**
```python
import boto3

# 1. Create client (connection to AWS service)
client = boto3.client('service-name')

# 2. Call API method
response = client.method_name(
    Parameter1='value',
    Parameter2='value'
)

# 3. Handle response
data = response['DataKey']
```

**Polly Example:**
```python
import boto3

polly = boto3.client('polly')

response = polly.synthesize_speech(
    Text='Hello, world!',
    OutputFormat='mp3',
    VoiceId='Joanna'
)

audio_stream = response['AudioStream'].read()
```

**This is the SAME pattern for other AWS services:**
```python
# S3 (storage)
s3 = boto3.client('s3')
s3.upload_file('photo.jpg', 'my-bucket', 'photo.jpg')

# Comprehend (sentiment analysis)
comprehend = boto3.client('comprehend')
sentiment = comprehend.detect_sentiment(
    Text='I love this product!',
    LanguageCode='en'
)

# Rekognition (image recognition)
rekognition = boto3.client('rekognition')
labels = rekognition.detect_labels(
    Image={'S3Object': {'Bucket': 'my-bucket', 'Name': 'photo.jpg'}}
)
```

**The Connection to Flask:**
```python
# Week 2: Flask returns data from database
@app.route('/api/users')
def get_users():
    cursor.execute('SELECT * FROM users')
    return jsonify(cursor.fetchall())

# Week 3: Flask calls AWS service and returns result
@app.route('/api/synthesize', methods=['POST'])
def synthesize():
    text = request.json['text']
    
    # Call AWS Polly
    response = polly.synthesize_speech(
        Text=text,
        OutputFormat='mp3',
        VoiceId='Joanna'
    )
    
    audio = response['AudioStream'].read()
    
    # Save to database (Week 2 skill!)
    cursor.execute(
        'INSERT INTO audio_generations (text, audio_data) VALUES (%s, %s)',
        (text, audio)
    )
    
    return jsonify({'message': 'Generated successfully'})
```

#### 3. Full-Stack Integration (Day 3)

**Why it matters:** Real applications have frontend + backend + database

**The Three-Tier Architecture:**
```
┌─────────────┐    ┌─────────────┐    ┌──────────────┐
│   React     │ ←→ │    Flask    │ ←→ │ PostgreSQL   │
│  Frontend   │    │   Backend   │    │   Database   │
│  Port 3000  │    │  Port 5000  │    │   Port 5432  │
└─────────────┘    └─────────────┘    └──────────────┘
User Interface     Business Logic     Data Storage
(Browser)          (Python)           (SQL)
```

**The Complete Data Flow:**

**Step 1 - User Interaction (React):**
```javascript
// User clicks "Generate Voice" button
const handleSubmit = async () => {
    const response = await fetch('http://localhost:5000/api/synthesize', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ text: inputText })
    });
    
    const data = await response.json();
    setAudioUrl(data.audio_url);
};
```

**Step 2 - Backend Processing (Flask):**
```python
@app.route('/api/synthesize', methods=['POST'])
def synthesize():
    # Receive request from React
    text = request.json['text']
    
    # Call AWS Polly (Week 3 skill!)
    response = polly.synthesize_speech(
        Text=text,
        OutputFormat='mp3',
        VoiceId='Joanna'
    )
    audio_data = response['AudioStream'].read()
    
    # Save to file
    filename = f"audio_{uuid.uuid4()}.mp3"
    with open(f"static/audio/{filename}", 'wb') as f:
        f.write(audio_data)
    
    # Save record to database (Week 2 skill!)
    cursor.execute(
        'INSERT INTO generations (text, audio_url, user_id) VALUES (%s, %s, %s)',
        (text, f"/static/audio/{filename}", user_id)
    )
    conn.commit()
    
    # Return response to React
    return jsonify({
        'audio_url': f"/static/audio/{filename}",
        'message': 'Success'
    })
```

**Step 3 - Data Storage (PostgreSQL):**
```sql
-- Table structure
CREATE TABLE generations (
    id SERIAL PRIMARY KEY,
    text TEXT NOT NULL,
    audio_url VARCHAR(255),
    user_id INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- After INSERT
SELECT * FROM generations;
id | text        | audio_url                    | created_at
---+-------------+------------------------------+-----------
 1 | Hello world | /static/audio/abc123.mp3     | 2024-11-06
```

**Key Understanding:** Each layer has ONE job:
- **Frontend (React):** User interaction, display data
- **Backend (Flask):** Business logic, API calls, validation, security
- **Database (PostgreSQL):** Persistent storage

**Never do this:**
```javascript
// ❌ BAD: Frontend calling AWS directly (exposes credentials!)
const polly = new AWS.Polly({
    accessKeyId: 'YOUR_KEY',  // Visible in browser!
    secretAccessKey: 'YOUR_SECRET'  // Visible in browser!
});
```

**Always do this:**
```javascript
// ✅ GOOD: Frontend calls your Flask API
const response = await fetch('http://localhost:5000/api/synthesize', {
    method: 'POST',
    body: JSON.stringify({ text: inputText })
});

// Flask backend securely calls AWS with credentials from .env file
```

#### 4. Docker Containerization (Day 4)

**Why it matters:** "It works on my machine" → Make it work everywhere

**The Problem:**
```
Your Machine:
- Python 3.11 ✅
- PostgreSQL 14 ✅
- Ubuntu 22.04 ✅
- Works perfectly! ✅

Production Server:
- Python 3.8 ❌
- PostgreSQL 12 ❌  
- CentOS 7 ❌
- Everything breaks! ❌
```

**The Solution - Docker:**
```dockerfile
FROM python:3.11          # Exact Python version
RUN apt-get update && apt-get install -y postgresql-client
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . /app
WORKDIR /app
CMD ["python", "app.py"]
```

**The Mental Model:**
```
Dockerfile = Recipe
Docker Image = Frozen meal (packaged app + dependencies)
Docker Container = Microwave + eat (running instance)
```

**Or using OOP analogy:**
```python
# Dockerfile = Class definition
class FlaskApp:
    def __init__(self):
        self.python_version = "3.11"
        self.dependencies = ["flask", "psycopg"]
    
    def run(self):
        # Application code

# Docker Image = Class (template)
# Docker Container = Object (running instance)
container1 = FlaskApp()  # First instance
container2 = FlaskApp()  # Second instance (same code, isolated)
```

**Docker Commands:**
```bash
# Build image from Dockerfile
docker build -t myapp .

# Run container from image
docker run -d -p 5000:5000 myapp

# List running containers
docker ps

# Stop container
docker stop container_id

# Remove container
docker rm container_id
```

**Multi-Container Application (docker-compose):**
```yaml
version: '3'
services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
  
  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      - DB_HOST=database
    depends_on:
      - database
  
  database:
    image: postgres:14
    environment:
      - POSTGRES_PASSWORD=secret
    volumes:
      - db_data:/var/lib/postgresql/data

volumes:
  db_data:
```

**One command to run entire application:**
```bash
docker-compose up -d
```

**The Evolution:**
```bash
# Week 1: Manual setup on each server
ssh server1 && apt install python3 postgresql ...
ssh server2 && apt install python3 postgresql ...
# Hours of work, prone to mistakes

# Week 2: Deploy manually to EC2
ssh ec2-instance
git pull
pip install -r requirements.txt
sudo systemctl restart myapp
# Better, but still manual

# Week 3: Build Docker image once, run everywhere
docker build -t myapp .
docker push myregistry/myapp
# On any server:
docker run myapp
# Identical environment everywhere!
```

### Week 3 Checkpoint Questions:

**Can you:**
- [ ] Explain the difference between local PostgreSQL and RDS?
- [ ] Call an AWS service (Polly, S3, etc.) from Python?
- [ ] Build a three-tier application (React + Flask + Database)?
- [ ] Create a Dockerfile and explain each instruction?
- [ ] Explain why Docker solves the "works on my machine" problem?

**Critical Test:** Explain this application:
```
User types text in React frontend
→ React sends POST to Flask API
→ Flask calls AWS Polly to generate audio
→ Flask saves audio file and database record
→ Flask returns audio URL to React
→ React plays audio for user
```

**If you can explain each step and why it's designed that way, you understand Week 3!**

---

## WEEK 4: Architecture Layer - "Learning to Design"

### Core Theme: "Design secure, scalable, production-ready infrastructure"

**The Essential Question:** How do you design systems that are secure, scalable, and maintainable?

### The Progression:
1. **Networking Fundamentals (Day 1)** → How computers communicate
2. **VPC Components (Day 2)** → Secure network design in AWS
3. **System Architecture** → Design complete systems

### How Everything Connects:

| Previous Weeks | Week 4 Application |
|----------------|-------------------|
| EC2 (Week 2) | EC2 lives in VPC subnets |
| RDS (Week 3) | RDS lives in private subnets (security) |
| Security (Week 1) | Security groups = cloud firewalls |
| Full-stack (Week 3) | Design multi-tier architecture |

#### 1. Networking Fundamentals (Day 1)

**Why it matters:** Cloud is just computers connected over networks

**Core Concepts:**

**IP Address = Computer's address**
```
Your laptop: 192.168.1.100 (private)
EC2 instance: 18.234.45.67 (public)
RDS database: 10.0.2.50 (private)
```

**Subnet = Group of IP addresses**
```
Public subnet: 10.0.1.0/24
- Contains: 10.0.1.1 through 10.0.1.254 (254 addresses)
- For: Web servers, load balancers (internet-facing)

Private subnet: 10.0.2.0/24
- Contains: 10.0.2.1 through 10.0.2.254
- For: Databases, internal services (no internet access)
```

**The Connection to Previous Weeks:**
```bash
# Week 1: You did this
ssh user@18.234.45.67

# Week 4: You understand this is:
# - Public IP address (internet-accessible)
# - EC2 instance in public subnet
# - Internet Gateway allows connection
# - Security Group allows port 22 (SSH)
# - Route table directs traffic
```

#### 2. VPC Components (Day 2)

**Why it matters:** Production applications need secure, isolated networks

**The Complete Picture:**

```
┌─────────────────── VPC (10.0.0.0/16) ───────────────────┐
│                                                          │
│  Internet Gateway ← Connection to Internet              │
│         ↓                                                │
│  ┌─── Public Subnet (10.0.1.0/24) ────┐                │
│  │                                      │                │
│  │  EC2 Instance (Flask App)           │                │
│  │  - Public IP: 18.234.45.67          │                │
│  │  - Private IP: 10.0.1.10            │                │
│  │                                      │                │
│  │  Security Group:                    │                │
│  │  - Allow 80 (HTTP) from anywhere    │                │
│  │  - Allow 443 (HTTPS) from anywhere  │                │
│  │  - Allow 22 (SSH) from your IP      │                │
│  └──────────────────────────────────────┘                │
│         │                                                │
│         │ Can connect on port 5432                      │
│         ↓                                                │
│  ┌─── Private Subnet (10.0.2.0/24) ───┐                │
│  │                                      │                │
│  │  RDS Instance (PostgreSQL)          │                │
│  │  - No public IP                     │                │
│  │  - Private IP: 10.0.2.20            │                │
│  │                                      │                │
│  │  Security Group:                    │                │
│  │  - Allow 5432 from public subnet    │                │
│  │  - Deny everything else             │                │
│  └──────────────────────────────────────┘                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

**Why This Design:**

**Public Subnet (10.0.1.0/24):**
- Has route to Internet Gateway
- EC2 gets public IP
- Users can access your application
- SSH access for deployment

**Private Subnet (10.0.2.0/24):**
- NO route to Internet Gateway
- RDS has no public IP
- Only accessible from within VPC
- Database never exposed to internet (security!)

**Security Layers:**

```
Layer 1: VPC
- Isolated network
- Your own IP space
- Like having your own data center

Layer 2: Subnets
- Divide VPC into segments
- Public vs private separation

Layer 3: Route Tables
- Control where traffic goes
- Public subnet → Internet Gateway
- Private subnet → NAT Gateway (for updates only)

Layer 4: Network ACLs
- Subnet-level firewall
- Stateless (checks both inbound and outbound)
- Usually left at default (allow all)

Layer 5: Security Groups
- Instance-level firewall
- Stateful (if you allow request in, response is automatically allowed out)
- This is where you configure access rules
```

**Security Group Rules:**

**EC2 Security Group:**
```
Inbound Rules:
- Port 80 (HTTP) from 0.0.0.0/0 (anyone)
- Port 443 (HTTPS) from 0.0.0.0/0 (anyone)
- Port 22 (SSH) from YOUR_IP_ONLY

Outbound Rules:
- All traffic allowed (needed to call AWS APIs, download updates)
```

**RDS Security Group:**
```
Inbound Rules:
- Port 5432 from EC2-Security-Group (not an IP, reference to EC2's security group!)

Outbound Rules:
- None needed (database doesn't initiate connections)
```

**The Request Flow:**
```
1. User (Internet)
   ↓
2. Internet Gateway (entry to VPC)
   ↓
3. Public Subnet
   ↓
4. Security Group (check: port 80 allowed?)
   ↓
5. EC2 Instance (Flask app)
   ↓
6. Security Group (check: EC2 can connect to RDS on 5432?)
   ↓
7. Private Subnet
   ↓
8. RDS Instance (PostgreSQL)
   ↓
9. Response flows back (automatically allowed by stateful security groups)
```

#### 3. System Architecture Design

**Why it matters:** Before building, you must design

**The C4 Model - Four Levels:**

**Level 1 - Context (Who uses it?):**
```
User → Your Application → External Systems
```

**Level 2 - Containers (What technologies?):**
```
User → React Frontend → Flask Backend → PostgreSQL Database
                          ↓
                      AWS Services (Polly, S3)
```

**Level 3 - Components (What modules?):**
```
Flask Backend:
- routes.py (API endpoints)
- models.py (database models)
- aws_service.py (AWS integration)
- auth.py (authentication)
```

**Level 4 - Code (How does it work?):**
```python
# Actual code implementation
class AudioGenerator:
    def __init__(self, polly_client, db_connection):
        self.polly = polly_client
        self.db = db_connection
    
    def generate_audio(self, text):
        # Implementation
```

**Production Architecture Design:**

```
┌──────────────── AWS Cloud ────────────────┐
│                                            │
│  ┌─────── VPC ─────────┐                 │
│  │                      │                 │
│  │  Public Subnet       │                 │
│  │  ┌──────────────┐   │                 │
│  │  │  ALB         │   │ ← Load Balancer│
│  │  │  (Distributes) │   │                 │
│  │  └──────────────┘   │                 │
│  │         │            │                 │
│  │    ┌────┴────┐      │                 │
│  │    │         │       │                 │
│  │  ┌──▼─┐   ┌──▼─┐   │                 │
│  │  │EC2 │   │EC2 │   │ ← Auto Scaling │
│  │  │(1) │   │(2) │   │    Multiple     │
│  │  └────┘   └────┘   │    Instances    │
│  │                      │                 │
│  │  Private Subnet      │                 │
│  │  ┌──────────────┐   │                 │
│  │  │   RDS        │   │ ← Database     │
│  │  │  (Primary)   │   │    Multi-AZ    │
│  │  └──────────────┘   │    (Failover)  │
│  │         │            │                 │
│  │  ┌──────▼──────┐   │                 │
│  │  │   RDS        │   │                 │
│  │  │  (Standby)   │   │                 │
│  │  └──────────────┘   │                 │
│  └─────────────────────┘                 │
│                                            │
│  ┌─────────────────────┐                 │
│  │   S3 Bucket         │ ← File Storage │
│  │   (Audio Files)     │                 │
│  └─────────────────────┘                 │
│                                            │
│  ┌─────────────────────┐                 │
│  │  CloudWatch         │ ← Monitoring   │
│  │  (Logs, Metrics)    │                 │
│  └─────────────────────┘                 │
│                                            │
└────────────────────────────────────────────┘
```

**Design Principles:**

**1. High Availability:**
- Multiple EC2 instances (if one fails, others continue)
- RDS Multi-AZ (automatic failover)
- Load balancer distributes traffic

**2. Security:**
- Database in private subnet (no internet access)
- Security groups enforce least privilege
- Secrets in AWS Secrets Manager (not .env files)

**3. Scalability:**
- Auto Scaling adds/removes EC2 instances based on load
- RDS can scale vertically (bigger instance) or horizontally (read replicas)

**4. Cost Optimization:**
- Use appropriate instance types
- Stop unused resources
- Use Reserved Instances for predictable workloads

### Week 4 Checkpoint Questions:

**Can you:**
- [ ] Explain what a VPC is and why you need it?
- [ ] Design a public/private subnet architecture?
- [ ] Understand how security groups work?
- [ ] Trace traffic flow from user to database?
- [ ] Design a complete production architecture?

**Critical Test - Design Challenge:**

**Scenario:** Deploy your Voice Generator app (React + Flask + PostgreSQL + Polly) to production

**Your design must include:**
1. Where does each component go (which subnet)?
2. What security groups do you need?
3. How does traffic flow?
4. What happens if EC2 instance fails?
5. Is database accessible from internet? (should be NO!)

**Answer:**
```
1. Architecture:
   - React: S3 + CloudFront (static hosting)
   - Flask: EC2 in public subnet (needs internet access)
   - PostgreSQL: RDS in private subnet (security)

2. Security Groups:
   - EC2: Allow 80/443 from anywhere, 22 from your IP
   - RDS: Allow 5432 from EC2 security group only

3. Traffic Flow:
   User → CloudFront → S3 (React)
   React → API call → EC2 (Flask) → RDS (PostgreSQL)
   Flask → AWS Polly API

4. High Availability:
   - Use Auto Scaling with min 2 EC2 instances
   - Application Load Balancer distributes traffic
   - If one EC2 fails, ALB routes to healthy instance

5. Database Security:
   - RDS in private subnet = NO public IP
   - Only accessible from within VPC
   - Cannot be reached from internet
   - Must go through EC2 instance as proxy
```

---

## THE COMPLETE LEARNING JOURNEY - Summary

### What You've Learned:

**Week 1 - Foundation:**
- Terminal mastery
- Linux system administration
- Automation with shell scripts
- Remote server access

**Week 2 - Application:**
- Programming with Python
- Database design and SQL
- Web APIs with Flask
- Cloud deployment

**Week 3 - Integration:**
- Managed cloud services
- AI API integration
- Full-stack development
- Containerization

**Week 4 - Architecture:**
- Network design
- Security at scale
- System architecture
- Production best practices

### How Skills Compound:

```
Week 1: chmod 600 key.pem
Week 2: Use that key to SSH to EC2
Week 3: Deploy Docker container to that EC2
Week 4: Put that EC2 in a secure VPC architecture

Week 1: Write deployment script
Week 2: Script deploys Flask app
Week 3: Script builds Docker image
Week 4: Script deploys to multiple instances via Load Balancer

Week 2: Flask connects to PostgreSQL
Week 3: PostgreSQL becomes RDS
Week 4: RDS in private subnet with security groups

Everything builds on everything else!
```

---

## FINAL CHECKLIST: Are You Ready?

**Can you build this from scratch?**

A production-ready voice generation application:
- [  ] React frontend (UI)
- [  ] Flask API (business logic)
- [  ] PostgreSQL database (RDS)
- [  ] AWS Polly integration
- [  ] Dockerized (containers)
- [  ] Deployed in VPC (secure network)
- [  ] Load balanced (high availability)
- [  ] Monitored (CloudWatch)
- [  ] Automated deployment (scripts)

**Can you explain:**
- [  ] How a request flows through your system?
- [  ] Why each architectural decision was made?
- [  ] What happens when components fail?
- [  ] How to scale the application?
- [  ] How security is enforced at each layer?

**If YES to all - You've mastered the curriculum! 🎉**

**If NO to any - That's your focus area.**

---

## STUDY STRATEGY

**Learning Mode:**
1. Start with Week 1, master before moving on
2. Do NOT skip fundamentals
3. Build small projects at each stage
4. Explain concepts out loud

**Review Mode:**
1. Test yourself with the checkpoint questions
2. Can you explain how weeks connect?
3. Build a complete project using all weeks
4. Teach someone else (ultimate test)

**Interview Prep:**
1. Design systems on whiteboard
2. Explain the "why" not just the "how"
3. Discuss trade-offs between approaches
4. Show production-ready thinking

---

## THE ULTIMATE TRUTH

**You're not learning isolated skills.**
**You're learning how to architect systems.**

That's the difference between:
- Junior Developer vs Senior Engineer
- Coding vs Engineering
- Making it work vs Making it right

**Your journey:**
```
Week 1: Can you use a terminal? → Learning to walk
Week 2: Can you build an app? → Learning to run
Week 3: Can you integrate services? → Learning to dance
Week 4: Can you design systems? → Learning to choreograph
```

**The skills compound. The weeks connect. The foundation matters.**

You're ready. Follow the progression. Build the connections. Master each checkpoint.

🚀 **Now go architect something amazing!**


## Day 3: Shell Scripting - Automation & Control Flow

### Why Shell Scripting?

**Shell scripts** automate repetitive tasks, making you 10x more productive as a DevOps engineer.

**Real-World Uses:**
- **Deployment scripts**: Deploy code to 100 servers with one command
- **Backup automation**: Back up databases every night automatically
- **Monitoring**: Check if services are running, restart if down
- **Log analysis**: Parse log files, extract errors, send alerts
- **System setup**: Configure new servers identically

**Analogy:** Shell scripting is like recording a macro in Excel - you perform actions once, then replay them automatically.

---

### 1. Conditional Statements (if-then-else)

**Concept:** Make decisions in your scripts based on conditions.

**Basic Structure:**
```bash
if [ condition ]; then
    # commands if true
elif [ another_condition ]; then
    # commands if this is true
else
    # commands if all false
fi
```

**CRITICAL SYNTAX RULES:**
- Spaces around brackets: `[ condition ]` NOT `[condition]`
- Semicolon before `then`: `]; then` OR put `then` on next line
- Always end with `fi` (if backwards)
- Use `elif` not `else if`

### Test Conditions

**String Comparisons:**
```bash
[ "$var" = "value" ]      # Equal (single =)
[ "$var" != "value" ]     # Not equal
[ -z "$var" ]             # String is empty
[ -n "$var" ]             # String is NOT empty

# Example
if [ "$USER" = "root" ]; then
    echo "You are root!"
fi
```

**Numeric Comparisons:**
```bash
[ $num -eq 10 ]           # Equal
[ $num -ne 10 ]           # Not equal
[ $num -gt 10 ]           # Greater than
[ $num -ge 10 ]           # Greater or equal
[ $num -lt 10 ]           # Less than
[ $num -le 10 ]           # Less or equal

# Example
if [ $age -ge 18 ]; then
    echo "Adult"
else
    echo "Minor"
fi
```

**File Tests:**
```bash
[ -e file ]               # File exists
[ -f file ]               # Is a regular file (not directory)
[ -d directory ]          # Is a directory
[ -r file ]               # File is readable
[ -w file ]               # File is writable
[ -x file ]               # File is executable
[ -s file ]               # File exists and is not empty

# Example
if [ -f "config.txt" ]; then
    echo "Config file found"
else
    echo "Config file missing!"
    exit 1
fi
```

**Logical Operators:**
```bash
# AND
if [ condition1 ] && [ condition2 ]; then
    echo "Both true"
fi

# OR
if [ condition1 ] || [ condition2 ]; then
    echo "At least one true"
fi

# NOT
if [ ! -f file ]; then
    echo "File does not exist"
fi

# Modern syntax (preferred)
if [[ $age -gt 18 && $status = "active" ]]; then
    echo "Valid user"
fi
```

**Real-World Example - Service Health Check:**
```bash
#!/bin/bash

SERVICE="nginx"

# Check if service is running
if systemctl is-active --quiet $SERVICE; then
    echo "✅ $SERVICE is running"
else
    echo "❌ $SERVICE is down! Attempting restart..."
    
    sudo systemctl start $SERVICE
    
    # Wait a moment
    sleep 2
    
    # Check again
    if systemctl is-active --quiet $SERVICE; then
        echo "✅ $SERVICE restarted successfully"
    else
        echo "❌ Failed to restart $SERVICE"
        echo "Sending alert email..."
        echo "$SERVICE failed to restart" | mail -s "Alert" admin@example.com
        exit 1
    fi
fi
```

### 2. Case Statements - Multiple Conditions

**Use When:** Checking one variable against many specific values (like a menu).

**Structure:**
```bash
case $variable in
    pattern1)
        commands
        ;;
    pattern2)
        commands
        ;;
    *)
        # default case
        ;;
esac
```

**Example - Interactive Menu:**
```bash
#!/bin/bash

echo "=== Server Management Menu ==="
echo "1. Start service"
echo "2. Stop service"
echo "3. Restart service"
echo "4. Check status"
echo "5. Exit"
echo "=============================="

read -p "Enter choice [1-5]: " choice

case $choice in
    1)
        echo "Starting service..."
        sudo systemctl start myapp
        ;;
    2)
        echo "Stopping service..."
        sudo systemctl stop myapp
        ;;
    3)
        echo "Restarting service..."
        sudo systemctl restart myapp
        ;;
    4)
        echo "Checking status..."
        systemctl status myapp
        ;;
    5)
        echo "Exiting..."
        exit 0
        ;;
    *)
        echo "❌ Invalid option: $choice"
        exit 1
        ;;
esac
```

**Pattern Matching in Case:**
```bash
#!/bin/bash

filename="$1"

case $filename in
    *.txt)
        echo "Text file"
        ;;
    *.jpg|*.png|*.gif)
        echo "Image file"
        ;;
    *.sh)
        echo "Shell script"
        ;;
    *)
        echo "Unknown file type"
        ;;
esac
```

### 3. For Loops - Iterate Over Items

**Concept:** Repeat commands for each item in a list.

**Basic Syntax:**
```bash
for item in list1 list2 list3; do
    commands using $item
done
```

**Example - Process Multiple Servers:**
```bash
#!/bin/bash

servers="web-01 web-02 web-03 db-01"

for server in $servers; do
    echo "Connecting to $server..."
    ssh $server "uptime"
    echo "---"
done
```

**Iterate Over Files:**
```bash
#!/bin/bash

# Process all .log files
for logfile in /var/log/*.log; do
    echo "Processing: $logfile"
    
    # Count errors
    error_count=$(grep -c "ERROR" "$logfile")
    echo "  Errors found: $error_count"
    
    # Compress if large
    size=$(stat -f%z "$logfile" 2>/dev/null || stat -c%s "$logfile")
    if [ $size -gt 10000000 ]; then  # 10MB
        echo "  Compressing large file..."
        gzip "$logfile"
    fi
done
```

**Numeric Ranges:**
```bash
# Method 1: Brace expansion
for i in {1..10}; do
    echo "Number: $i"
done

# Method 2: C-style
for ((i=1; i<=10; i++)); do
    echo "Count: $i"
done

# Method 3: seq command
for i in $(seq 1 10); do
    echo "Value: $i"
done
```

**Real-World Example - Backup Multiple Databases:**
```bash
#!/bin/bash

BACKUP_DIR="/backups/mysql"
DATE=$(date +%Y%m%d-%H%M%S)

databases="users orders products analytics"

echo "Starting database backups..."

for db in $databases; do
    echo "Backing up database: $db"
    
    mysqldump -u backup_user -p"$DB_PASSWORD" $db > "$BACKUP_DIR/${db}-${DATE}.sql"
    
    if [ $? -eq 0 ]; then
        echo "  ✅ $db backed up successfully"
        
        # Compress backup
        gzip "$BACKUP_DIR/${db}-${DATE}.sql"
        echo "  ✅ Compressed"
    else
        echo "  ❌ Failed to backup $db"
    fi
done

echo "Backup process complete"
```

### 4. While Loops - Loop While Condition is True

**Concept:** Keep repeating as long as condition remains true.

**Syntax:**
```bash
while [ condition ]; do
    commands
done
```

**Example - Wait for Service:**
```bash
#!/bin/bash

SERVICE="postgresql"

echo "Waiting for $SERVICE to start..."

while ! systemctl is-active --quiet $SERVICE; do
    echo "  Still waiting..."
    sleep 2
done

echo "✅ $SERVICE is running!"
```

**Reading Files Line by Line:**
```bash
#!/bin/bash

# Process each line in a file
while IFS= read -r line; do
    echo "Processing: $line"
    # Do something with $line
done < input.txt
```

**Real-World Example - Monitor Disk Usage:**
```bash
#!/bin/bash

THRESHOLD=80

while true; do
    # Get disk usage percentage
    usage=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')
    
    echo "[$(date +%H:%M:%S)] Disk usage: ${usage}%"
    
    if [ $usage -gt $THRESHOLD ]; then
        echo "⚠️  WARNING: Disk usage above ${THRESHOLD}%!"
        
        # Send alert (example)
        echo "Disk usage critical: ${usage}%" | mail -s "Disk Alert" admin@example.com
    fi
    
    # Check every 5 minutes
    sleep 300
done
```

**Interactive Loop - User Input:**
```bash
#!/bin/bash

while true; do
    read -p "Enter command (start/stop/status/quit): " cmd
    
    case $cmd in
        start)
            sudo systemctl start myapp
            ;;
        stop)
            sudo systemctl stop myapp
            ;;
        status)
            systemctl status myapp
            ;;
        quit|exit)
            echo "Goodbye!"
            break
            ;;
        *)
            echo "Unknown command: $cmd"
            ;;
    esac
done
```

### 5. Until Loops - Loop Until Condition Becomes True

**Concept:** Opposite of while - loops until condition is TRUE (while loops until FALSE).

**Syntax:**
```bash
until [ condition ]; do
    commands
done
```

**Use Case:** Waiting for something to happen.

**Example - Wait for Website:**
```bash
#!/bin/bash

URL="http://example.com"
MAX_ATTEMPTS=30
attempts=0

echo "Waiting for $URL to respond..."

until curl -s -o /dev/null -w "%{http_code}" "$URL" | grep -q "200"; do
    attempts=$((attempts + 1))
    
    if [ $attempts -gt $MAX_ATTEMPTS ]; then
        echo "❌ Timeout: Site not responding after $MAX_ATTEMPTS attempts"
        exit 1
    fi
    
    echo "  Attempt $attempts: Not ready yet..."
    sleep 5
done

echo "✅ Site is up!"
```

**When to use while vs until:**
- **while**: "Keep doing this WHILE condition is true"
- **until**: "Keep doing this UNTIL condition becomes true"

```bash
# While example - process while items remain
while [ $(ls *.txt 2>/dev/null | wc -l) -gt 0 ]; do
    # Process files
done

# Until example - wait until ready
until [ -f "ready.flag" ]; do
    echo "Waiting for ready signal..."
    sleep 1
done
```

### 6. Loop Control - break and continue

**break** - Exit the loop immediately:
```bash
#!/bin/bash

# Search for a file
for dir in /home /var /opt /usr; do
    if [ -f "$dir/config.txt" ]; then
        echo "Found config in $dir"
        break  # Stop searching
    fi
done
```

**continue** - Skip rest of current iteration:
```bash
#!/bin/bash

# Process only .txt files, skip others
for file in *; do
    # Skip directories
    if [ -d "$file" ]; then
        continue
    fi
    
    # Skip non-.txt files
    if [[ ! "$file" == *.txt ]]; then
        continue
    fi
    
    # Process .txt file
    echo "Processing: $file"
    wc -l "$file"
done
```

### 7. Nested Loops - Loops Within Loops

**Example - Check Multiple Services on Multiple Servers:**
```bash
#!/bin/bash

servers="web-01 web-02 db-01"
services="nginx mysql redis"

echo "Service Status Report"
echo "====================="

for server in $servers; do
    echo ""
    echo "Server: $server"
    echo "-------------------"
    
    for service in $services; do
        # Check if service is running
        if ssh "$server" "systemctl is-active --quiet $service"; then
            echo "  ✅ $service: Running"
        else
            echo "  ❌ $service: Stopped"
        fi
    done
done
```

**Multiplication Table:**
```bash
#!/bin/bash

echo "Multiplication Table (1-10)"
echo "==========================="

for i in {1..10}; do
    for j in {1..10}; do
        product=$((i * j))
        printf "%4d" $product
    done
    echo  # New line after each row
done
```

### Real-World Complete Example - Backup Script

```bash
#!/bin/bash
# automated-backup.sh - Comprehensive backup script

set -e  # Exit on any error

# Configuration
BACKUP_DIR="/backups"
SOURCE_DIRS="/var/www /etc /home"
DAYS_TO_KEEP=7
DATE=$(date +%Y%m%d-%H%M%S)
LOG_FILE="/var/log/backup.log"

# Function to log messages
log_message() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

# Function to send alert
send_alert() {
    echo "$1" | mail -s "Backup Alert" admin@example.com
}

# Start backup
log_message "Starting backup process..."

# Create backup directory if doesn't exist
mkdir -p "$BACKUP_DIR"

# Backup each source directory
for source in $SOURCE_DIRS; do
    if [ ! -d "$source" ]; then
        log_message "⚠️  Source directory not found: $source"
        continue
    fi
    
    dir_name=$(basename "$source")
    backup_file="$BACKUP_DIR/${dir_name}-${DATE}.tar.gz"
    
    log_message "Backing up $source..."
    
    # Create backup
    if tar -czf "$backup_file" "$source" 2>/dev/null; then
        size=$(du -h "$backup_file" | cut -f1)
        log_message "✅ Backup created: $backup_file ($size)"
    else
        log_message "❌ Failed to backup $source"
        send_alert "Backup failed for $source"
        continue
    fi
    
    # Verify backup
    if tar -tzf "$backup_file" >/dev/null 2>&1; then
        log_message "✅ Backup verified"
    else
        log_message "❌ Backup verification failed!"
        send_alert "Backup verification failed for $source"
    fi
done

# Clean up old backups
log_message "Cleaning up old backups..."
deleted_count=0

for old_backup in "$BACKUP_DIR"/*.tar.gz; do
    # Check if file is older than DAYS_TO_KEEP
    if [ $(find "$old_backup" -mtime +$DAYS_TO_KEEP 2>/dev/null | wc -l) -gt 0 ]; then
        log_message "Deleting old backup: $(basename $old_backup)"
        rm "$old_backup"
        deleted_count=$((deleted_count + 1))
    fi
done

log_message "Deleted $deleted_count old backups"

# Summary
log_message "Backup process completed"
log_message "Total backups in directory: $(ls -1 $BACKUP_DIR/*.tar.gz 2>/dev/null | wc -l)"

# Check disk space
disk_usage=$(df -h "$BACKUP_DIR" | tail -1 | awk '{print $5}' | sed 's/%//')
log_message "Backup directory disk usage: ${disk_usage}%"

if [ $disk_usage -gt 80 ]; then
    log_message "⚠️  WARNING: Backup directory disk usage high!"
    send_alert "Backup directory disk usage is ${disk_usage}%"
fi
```

### Check Your Understanding

**Question 1:** What's the difference between `[ ]` and `[[ ]]` for conditions?

<details>
<summary>Answer</summary>

**`[ ]` (test command)**:
- POSIX standard, works in all shells
- More strict, requires careful quoting
- Uses `-a` for AND, `-o` for OR
- Basic pattern matching

**`[[ ]]` (bash keyword)**:
- Bash-specific enhancement
- More forgiving with quoting
- Uses `&&` for AND, `||` for OR
- Advanced pattern matching with `==` and `=~`
- Prevents word splitting

**Examples:**
```bash
# [ ] requires quotes for variables
if [ "$var" = "value" ]; then

# [[ ]] doesn't require quotes (safer)
if [[ $var = "value" ]]; then

# [[ ]] supports pattern matching
if [[ $filename == *.txt ]]; then

# [[ ]] supports regex
if [[ $email =~ ^[a-z]+@[a-z]+\.[a-z]+$ ]]; then

# [[ ]] allows && and ||
if [[ $age -gt 18 && $status = "active" ]]; then
```

**Recommendation:** Use `[[ ]]` in bash scripts for better functionality and fewer errors.
</details>

**Question 2:** Write a script that processes all `.jpg` files in a directory, resizes them, and skips files that are already small enough.

<details>
<summary>Answer</summary>

```bash
#!/bin/bash
# resize-images.sh

TARGET_WIDTH=800
PROCESSED=0
SKIPPED=0

echo "Resizing images to ${TARGET_WIDTH}px width..."

for image in *.jpg; do
    # Skip if no .jpg files exist
    [ -f "$image" ] || continue
    
    # Get current width
    width=$(identify -format "%w" "$image")
    
    # Skip if already small enough
    if [ $width -le $TARGET_WIDTH ]; then
        echo "⏭️  Skipping $image (already ${width}px)"
        SKIPPED=$((SKIPPED + 1))
        continue
    fi
    
    echo "📐 Resizing $image (${width}px → ${TARGET_WIDTH}px)"
    
    # Create backup
    cp "$image" "${image}.backup"
    
    # Resize image
    if convert "$image" -resize ${TARGET_WIDTH}x "$image"; then
        echo "  ✅ Resized successfully"
        PROCESSED=$((PROCESSED + 1))
        
        # Remove backup
        rm "${image}.backup"
    else
        echo "  ❌ Resize failed, restoring backup"
        mv "${image}.backup" "$image"
    fi
done

echo ""
echo "Summary:"
echo "  Processed: $PROCESSED"
echo "  Skipped: $SKIPPED"
```
</details>

**Question 3:** Create a deployment script that:
1. Pulls latest code from git
2. Installs dependencies if requirements.txt changed
3. Runs database migrations
4. Restarts the application
5. Verifies the application is running
6. Rolls back if verification fails

<details>
<summary>Answer</summary>

```bash
#!/bin/bash
# deploy.sh - Smart deployment with rollback

set -e  # Exit on error

APP_NAME="myapp"
APP_DIR="/var/www/myapp"
BACKUP_DIR="/tmp/myapp-backup"

log() {
    echo "[$(date '+%H:%M:%S')] $1"
}

# Create backup
log "Creating backup..."
rm -rf "$BACKUP_DIR"
cp -r "$APP_DIR" "$BACKUP_DIR"

# Store current git commit
cd "$APP_DIR"
OLD_COMMIT=$(git rev-parse HEAD)

# Pull latest code
log "Pulling latest code..."
if ! git pull origin main; then
    log "❌ Git pull failed!"
    exit 1
fi

NEW_COMMIT=$(git rev-parse HEAD)

if [ "$OLD_COMMIT" = "$NEW_COMMIT" ]; then
    log "ℹ️  No new commits, skipping deployment"
    exit 0
fi

# Check if requirements changed
if git diff --name-only $OLD_COMMIT $NEW_COMMIT | grep -q "requirements.txt"; then
    log "Requirements changed, updating dependencies..."
    source venv/bin/activate
    pip install -r requirements.txt
fi

# Run database migrations
log "Running database migrations..."
if ! python manage.py migrate; then
    log "❌ Migration failed!"
    log "Rolling back..."
    rm -rf "$APP_DIR"
    mv "$BACKUP_DIR" "$APP_DIR"
    exit 1
fi

# Restart application
log "Restarting application..."
sudo systemctl restart $APP_NAME

# Wait for application to start
log "Waiting for application to start..."
sleep 5

# Verify application
log "Verifying application..."
response=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:5000/health || echo "000")

if [ "$response" = "200" ]; then
    log "✅ Deployment successful!"
    log "Old commit: $OLD_COMMIT"
    log "New commit: $NEW_COMMIT"
    rm -rf "$BACKUP_DIR"
    exit 0
else
    log "❌ Application health check failed (HTTP $response)"
    log "Rolling back..."
    
    # Restore backup
    rm -rf "$APP_DIR"
    mv "$BACKUP_DIR" "$APP_DIR"
    
    # Restart with old code
    sudo systemctl restart $APP_NAME
    
    log "❌ Deployment failed, rolled back to $OLD_COMMIT"
    exit 1
fi
```
</details>

---

## Day 4: SSH & Remote Server Access

### Understanding SSH

**SSH** = **S**ecure **SH**ell = Encrypted remote access to computers

**Why SSH Matters:**
- All cloud servers (AWS EC2, DigitalOcean, etc.) use SSH
- Deploy code to production servers
- Manage databases remotely
- Access containers and virtual machines
- Secure file transfers
- Tunnel traffic securely

**The Problem SSH Solves:**
Before SSH, people used **Telnet** which sent everything (including passwords!) as plain text over the network. Anyone listening could steal credentials. SSH encrypts everything.

### How SSH Works (Simplified)

```
Your Computer                    Remote Server
     │                                │
     │  1. "I want to connect"        │
     │─────────────────────────────>  │
     │                                │
     │  2. "Here's my public key"     │
     │  <────────────────────────────│
     │                                │
     │  3. Encrypted with public key  │
     │─────────────────────────────>  │
     │                                │
     │  4. Verify identity             │
     │  <────────────────────────────│
     │                                │
     │  5. Encrypted session           │
     │  <═══════════════════════════> │
```

### Authentication Methods

**1. Password Authentication (Simple but less secure)**

```bash
ssh username@hostname
# Prompts: username@hostname's password:
```

**Problems:**
- Vulnerable to brute force attacks
- Password can be guessed or intercepted
- Need to remember passwords for many servers
- Can't automate (scripts need passwords)

**2. Key-Based Authentication (Recommended)**

Uses **asymmetric cryptography**:
- **Private key**: Kept secret on your computer (like your house key)
- **Public key**: Placed on remote servers (like installing a lock)

**Analogy:** Your private key is the only key that can open locks (public keys) you've installed on servers.

### Setting Up SSH Keys

**Step 1: Generate Key Pair**

```bash
# Generate RSA key (most compatible)
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Modern alternative - ED25519 (shorter, more secure)
ssh-keygen -t ed25519 -C "your_email@example.com"
```

**Interactive prompts:**
```
Enter file in which to save the key (/home/user/.ssh/id_rsa): [Enter]
Enter passphrase (empty for no passphrase): [Enter or type passphrase]
Enter same passphrase again: [Enter or type passphrase]
```

**What just happened:**
- Created `~/.ssh/id_rsa` (private key - NEVER SHARE!)
- Created `~/.ssh/id_rsa.pub` (public key - safe to share)

**Step 2: Copy Public Key to Server**

```bash
# Easy way (if password auth still enabled)
ssh-copy-id username@remote_host

# Manual way
cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

# Or copy-paste
cat ~/.ssh/id_rsa.pub
# Copy the output, then on remote server:
echo "ssh-rsa AAAAB3... your_email@example.com" >> ~/.ssh/authorized_keys
```

**Step 3: Set Correct Permissions**

```bash
# On your local machine
chmod 700 ~/.ssh                      # Directory
chmod 600 ~/.ssh/id_rsa              # Private key
chmod 644 ~/.ssh/id_rsa.pub          # Public key
chmod 644 ~/.ssh/known_hosts         # Known hosts

# On remote server
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**Why permissions matter:** SSH refuses to use keys with wrong permissions for security.

**Step 4: Test Connection**

```bash
ssh username@remote_host
# Should connect without password!
```

### SSH Command Basics

**Basic Connection:**
```bash
ssh username@hostname                           # Standard connection
ssh username@192.168.1.100                     # IP address
ssh -i /path/to/key.pem ubuntu@ec2.amazonaws.com  # Specify key file
ssh -p 2222 user@host                          # Custom port
```

**Common Options:**
```bash
-i keyfile          # Specify identity file (private key)
-p port             # Specify port (default 22)
-v                  # Verbose (debugging)
-vvv                # Very verbose (more debugging)
-L port:host:port   # Local port forwarding
-R port:host:port   # Remote port forwarding
-N                  # Don't execute remote command (forwarding only)
-f                  # Background mode
```

**Execute Remote Commands:**
```bash
# Single command
ssh user@host "ls -la /var/www"

# Multiple commands
ssh user@host "cd /var/www && git pull && sudo systemctl restart nginx"

# Run local script on remote machine
ssh user@host 'bash -s' < local_script.sh

# Get output
ssh user@host "cat /var/log/syslog" | grep "error"
```

### SCP - Secure Copy

**Copy files between local and remote machines securely.**

**Syntax:**
```bash
scp source destination
```

**Copy TO remote:**
```bash
# Single file
scp file.txt user@host:/remote/path/

# Multiple files
scp file1.txt file2.txt user@host:/remote/path/

# Directory (recursive)
scp -r folder/ user@host:/remote/path/

# With specific key
scp -i key.pem file.txt user@host:/remote/path/
```

**Copy FROM remote:**
```bash
# Single file
scp user@host:/remote/file.txt /local/path/

# Directory
scp -r user@host:/remote/folder/ /local/path/

# Multiple files with wildcards
scp user@host:"/var/log/*.log" /local/logs/
```

**Common Options:**
```bash
-r              # Recursive (for directories)
-P port         # Port (CAPITAL P for scp, lowercase for ssh)
-i keyfile      # Identity file
-C              # Compress during transfer
-v              # Verbose
-p              # Preserve timestamps and permissions
-q              # Quiet (no progress)
```

**Real-World Examples:**
```bash
# Deploy code to server
scp -r dist/ user@server:/var/www/myapp/

# Backup database from server
scp user@server:/backups/db.sql ~/backups/

# Copy config file to multiple servers
for server in web-01 web-02 web-03; do
    scp nginx.conf user@$server:/etc/nginx/
done
```

### SSH Config File - Simplify Connections

**Problem:** Typing long SSH commands is tedious:
```bash
ssh -i ~/.ssh/aws-prod.pem -p 2222 ubuntu@ec2-123-456-789.compute.amazonaws.com
```

**Solution:** Create `~/.ssh/config`:

```bash
# Create or edit config file
nano ~/.ssh/config
```

**Example Configuration:**
```
# Production AWS Server
Host aws-prod
    HostName ec2-123-456-789.compute.amazonaws.com
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/aws-prod.pem
    ServerAliveInterval 60

# Development Server
Host dev
    HostName dev.example.com
    User developer
    IdentityFile ~/.ssh/dev_key
    ForwardAgent yes

# Database Server
Host db
    HostName 10.0.1.50
    User admin
    IdentityFile ~/.ssh/db_key
    LocalForward 5432 localhost:5432

# Wildcard for all company servers
Host *.company.com
    User myusername
    IdentityFile ~/.ssh/company_key
    StrictHostKeyChecking no
```

**Now connect easily:**
```bash
ssh aws-prod           # Instead of long command
scp file.txt dev:~/    # Copy to dev server
ssh db                 # Connect to database
```

**Common Config Options:**

| Option | Purpose | Example |
|--------|---------|---------|
| Host | Alias for connection | `Host myserver` |
| HostName | Actual hostname/IP | `HostName 192.168.1.100` |
| User | Username | `User ubuntu` |
| Port | SSH port | `Port 2222` |
| IdentityFile | Private key path | `IdentityFile ~/.ssh/key.pem` |
| ForwardAgent | Allow key forwarding | `ForwardAgent yes` |
| LocalForward | Port forwarding | `LocalForward 8080 localhost:80` |
| ServerAliveInterval | Keep connection alive | `ServerAliveInterval 60` |
| StrictHostKeyChecking | Host key checking | `StrictHostKeyChecking no` |

### SSH Agent - Manage Keys

**Problem:** If your private key has a passphrase, you must enter it every time.

**Solution:** SSH agent stores unlocked keys in memory.

**Start Agent:**
```bash
# Start SSH agent
eval $(ssh-agent)

# Add your key
ssh-add ~/.ssh/id_rsa

# Add key with specific lifetime (4 hours)
ssh-add -t 14400 ~/.ssh/id_rsa

# List loaded keys
ssh-add -l

# Remove all keys
ssh-add -D
```

**Now connect without entering passphrase each time!**

### SSH Agent Forwarding

**Scenario:** You SSH to Server A, then need to SSH from Server A to Server B.

**Problem:** Your private key is on your laptop, not Server A.

**Solution:** Agent forwarding lets Server A use your laptop's keys.

**Enable Forwarding:**
```bash
# One-time
ssh -A user@server-a

# In ~/.ssh/config
Host server-a
    ForwardAgent yes
```

**Now from Server A:**
```bash
# Your keys work!
ssh user@server-b
git clone git@github.com:user/repo.git
```

**Security Warning:** Only use agent forwarding on trusted servers!

### Port Forwarding (SSH Tunnels)

**Local Port Forwarding** - Access remote service on localhost:

```bash
# Access remote database on localhost:5432
ssh -L 5432:localhost:5432 user@db-server

# Now connect to localhost:5432, traffic goes through SSH tunnel
psql -h localhost -U dbuser mydatabase
```

**Use Cases:**
- Access remote databases
- Access admin panels not exposed to internet
- Securely access internal services

**Remote Port Forwarding** - Expose local service to remote server:

```bash
# Make your local app:3000 accessible on remote server:8080
ssh -R 8080:localhost:3000 user@remote-server
```

**Use Cases:**
- Demo local development to client
- Bypass corporate firewall
- Temporary remote access

### Security Best Practices

**1. Disable Password Authentication**

On server, edit `/etc/ssh/sshd_config`:
```
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
```

Restart SSH:
```bash
sudo systemctl restart sshd
```

**2. Change Default Port**

In `/etc/ssh/sshd_config`:
```
Port 2222  # Instead of 22
```

**3. Use Fail2Ban**

Automatically ban IPs with failed login attempts:
```bash
sudo apt install fail2ban
```

**4. Key Management**

```bash
# Generate separate keys for different purposes
ssh-keygen -t ed25519 -f ~/.ssh/aws_prod -C "aws-production"
ssh-keygen -t ed25519 -f ~/.ssh/github -C "github.com"
ssh-keygen -t ed25519 -f ~/.ssh/personal -C "personal-servers"

# Use specific key
ssh -i ~/.ssh/aws_prod user@aws-server
```

**5. Audit Access**

```bash
# Check who's logged in
who

# Recent logins
last

# SSH authentication logs
sudo tail -f /var/log/auth.log

# Failed login attempts
sudo grep "Failed password" /var/log/auth.log
```

### Troubleshooting SSH

**Problem: Permission denied (publickey)**

```bash
# Check key permissions
ls -la ~/.ssh/
chmod 600 ~/.ssh/id_rsa
chmod 700 ~/.ssh

# Verify key is being offered
ssh -v user@host

# Check if public key is on server
ssh user@host "cat ~/.ssh/authorized_keys"
```

**Problem: Connection timeout**

```bash
# Check if SSH service running
sudo systemctl status sshd

# Check firewall
sudo ufw status
sudo ufw allow 22

# Check if port is listening
sudo netstat -tulpn | grep :22

# Try with verbose
ssh -vvv user@host
```

**Problem: Host key verification failed**

```bash
# Remove old host key
ssh-keygen -R hostname

# Or edit known_hosts
nano ~/.ssh/known_hosts
# Remove the line for that host
```

### Real-World SSH Workflows

**Daily Development:**
```bash
# Morning routine script
#!/bin/bash

# Connect to dev server
ssh dev

# Update code
cd /var/www/myapp
git pull

# Restart services
sudo systemctl restart myapp

# Check logs
tail -f /var/log/myapp/error.log
```

**Deployment:**
```bash
#!/bin/bash
# deploy.sh

# Copy files
scp -r dist/ prod:/var/www/myapp/

# Run deployment commands
ssh prod << 'EOF'
cd /var/www/myapp
sudo systemctl restart myapp
sudo systemctl restart nginx
EOF

# Verify
curl -I https://myapp.com
```

**Database Backup:**
```bash
#!/bin/bash
# backup-db.sh

DATE=$(date +%Y%m%d)

# Dump remote database, compress, save locally
ssh db-server "pg_dump mydb | gzip" > "backup-${DATE}.sql.gz"

echo "Backup saved: backup-${DATE}.sql.gz"
```

### Check Your Understanding

**Question 1:** Why is key-based authentication more secure than passwords?

<details>
<summary>Answer</summary>

**Key-Based Authentication is More Secure Because:**

1. **Impossible to Brute Force**
   - 4096-bit RSA key has 2^4096 possible combinations
   - Would take billions of years to crack
   - Passwords typically have ~60-80 bits of entropy

2. **Never Transmitted**
   - Private key stays on your computer
   - Only cryptographic proof is sent
   - Passwords are sent over network (encrypted, but still transmitted)

3. **Unique Per System**
   - Different public keys on different servers
   - Compromising one doesn't affect others
   - Same password often reused across systems

4. **Can Add Passphrase**
   - Private key can be encrypted with passphrase
   - Two-factor: something you have (key) + something you know (passphrase)

5. **Automation Friendly**
   - Scripts can use keys without storing passwords
   - CI/CD pipelines use keys safely
   - Passwords in scripts are security risk

**Example Attack Scenario:**
```
Password Auth:
Attacker tries 1000 passwords/second = can crack weak password in hours/days

Key Auth:
Attacker tries 1000 keys/second = would take longer than age of universe
```
</details>

**Question 2:** You have 3 servers (web-01, web-02, web-03) that need the same SSH key. Walk through the complete setup process.

<details>
<summary>Answer</summary>

**Complete SSH Key Setup for Multiple Servers:**

**Step 1: Generate Key on Your Computer**
```bash
# Generate key pair
ssh-keygen -t ed25519 -f ~/.ssh/web_servers -C "web-servers-key"

# Created:
# ~/.ssh/web_servers (private)
# ~/.ssh/web_servers.pub (public)

# Set correct permissions
chmod 600 ~/.ssh/web_servers
chmod 644 ~/.ssh/web_servers.pub
```

**Step 2: Copy Public Key to All Servers**
```bash
# Method 1: ssh-copy-id (if password auth still enabled)
ssh-copy-id -i ~/.ssh/web_servers.pub admin@web-01
ssh-copy-id -i ~/.ssh/web_servers.pub admin@web-02
ssh-copy-id -i ~/.ssh/web_servers.pub admin@web-03

# Method 2: Manual (more common in production)
for server in web-01 web-02 web-03; do
    echo "Setting up $server..."
    ssh admin@$server "mkdir -p ~/.ssh && chmod 700 ~/.ssh"
    scp ~/.ssh/web_servers.pub admin@$server:~/.ssh/
    ssh admin@$server "cat ~/.ssh/web_servers.pub >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
done
```

**Step 3: Create SSH Config**
```bash
# Edit ~/.ssh/config
nano ~/.ssh/config
```

Add:
```
Host web-*
    User admin
    IdentityFile ~/.ssh/web_servers
    StrictHostKeyChecking no
    ServerAliveInterval 60

Host web-01
    HostName 10.0.1.11

Host web-02
    HostName 10.0.1.12

Host web-03
    HostName 10.0.1.13
```

**Step 4: Test Connections**
```bash
# Test each server
for server in web-01 web-02 web-03; do
    echo "Testing $server..."
    ssh $server "hostname && uptime"
done
```

**Step 5: (Optional) Disable Password Auth**
```bash
# On each server
for server in web-01 web-02 web-03; do
    ssh $server "sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config"
    ssh $server "sudo systemctl restart sshd"
done
```

**Now You Can:**
```bash
ssh web-01              # Simple connection
scp app.zip web-02:~/   # Easy file transfer
ssh web-03 "sudo systemctl restart nginx"  # Remote commands

# Run command on all servers
for server in web-01 web-02 web-03; do
    ssh $server "docker ps"
done
```
</details>

**Question 3:** Create a script that:
1. Tests SSH connection to a server
2. If successful, deploys code
3. If unsuccessful, tries 3 times with delays
4. Sends email alert if all attempts fail

<details>
<summary>Answer</summary>

```bash
#!/bin/bash
# deploy-with-retry.sh

SERVER="prod@app-server"
MAX_ATTEMPTS=3
RETRY_DELAY=10
ADMIN_EMAIL="admin@example.com"

# Function to test SSH connection
test_connection() {
    if ssh -o ConnectTimeout=5 -o BatchMode=yes "$SERVER" "echo 'Connected'" >/dev/null 2>&1; then
        return 0  # Success
    else
        return 1  # Failure
    fi
}

# Function to deploy
deploy() {
    echo "Deploying code to $SERVER..."
    
    # Copy files
    if ! scp -r dist/ "$SERVER:/var/www/myapp/"; then
        return 1
    fi
    
    # Restart service
    if ! ssh "$SERVER" "sudo systemctl restart myapp"; then
        return 1
    fi
    
    # Verify
    sleep 3
    if ! ssh "$SERVER" "systemctl is-active --quiet myapp"; then
        return 1
    fi
    
    return 0
}

# Main deployment logic with retry
attempt=1

while [ $attempt -le $MAX_ATTEMPTS ]; do
    echo "Attempt $attempt of $MAX_ATTEMPTS: Testing connection..."
    
    if test_connection; then
        echo "✅ Connection successful"
        
        if deploy; then
            echo "✅ Deployment successful!"
            exit 0
        else
            echo "❌ Deployment failed"
            exit 1
        fi
    else
        echo "❌ Connection failed"
        
        if [ $attempt -lt $MAX_ATTEMPTS ]; then
            echo "Retrying in $RETRY_DELAY seconds..."
            sleep $RETRY_DELAY
        fi
    fi
    
    attempt=$((attempt + 1))
done

# All attempts failed
echo "❌ All $MAX_ATTEMPTS connection attempts failed!"

# Send email alert
echo "Deployment failed: Unable to connect to $SERVER after $MAX_ATTEMPTS attempts" |     mail -s "🚨 Deployment Failed" "$ADMIN_EMAIL"

exit 1
```

**Enhanced Version with Logging:**
```bash
#!/bin/bash
# deploy-with-retry-enhanced.sh

SERVER="prod@app-server"
MAX_ATTEMPTS=3
RETRY_DELAY=10
ADMIN_EMAIL="admin@example.com"
LOG_FILE="/var/log/deploy.log"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

test_connection() {
    log "Testing SSH connection to $SERVER..."
    
    if timeout 10 ssh -o ConnectTimeout=5 -o BatchMode=yes "$SERVER" "echo 'Connected'" >/dev/null 2>&1; then
        log "✅ SSH connection successful"
        return 0
    else
        log "❌ SSH connection failed"
        
        # Diagnose issue
        if ! ping -c 1 "${SERVER##*@}" >/dev/null 2>&1; then
            log "  Server is not reachable (ping failed)"
        elif ! nc -zv "${SERVER##*@}" 22 2>&1 | grep -q "succeeded"; then
            log "  Port 22 is not open"
        else
            log "  SSH service may be down or keys invalid"
        fi
        
        return 1
    fi
}

deploy() {
    log "Starting deployment..."
    
    # Create backup
    log "Creating backup on server..."
    if ! ssh "$SERVER" "tar -czf /tmp/backup-$(date +%Y%m%d-%H%M%S).tar.gz /var/www/myapp"; then
        log "⚠️  Backup creation failed (continuing anyway)"
    fi
    
    # Copy files
    log "Copying files..."
    if ! scp -r dist/ "$SERVER:/var/www/myapp/"; then
        log "❌ File copy failed"
        return 1
    fi
    log "✅ Files copied"
    
    # Run database migrations
    log "Running migrations..."
    if ! ssh "$SERVER" "cd /var/www/myapp && python manage.py migrate"; then
        log "❌ Migrations failed"
        return 1
    fi
    log "✅ Migrations complete"
    
    # Restart service
    log "Restarting application..."
    if ! ssh "$SERVER" "sudo systemctl restart myapp"; then
        log "❌ Service restart failed"
        return 1
    fi
    log "✅ Service restarted"
    
    # Verify service is running
    sleep 5
    if ! ssh "$SERVER" "systemctl is-active --quiet myapp"; then
        log "❌ Service is not running after restart"
        return 1
    fi
    log "✅ Service is running"
    
    # Health check
    log "Performing health check..."
    response=$(ssh "$SERVER" "curl -s -o /dev/null -w '%{http_code}' http://localhost:5000/health")
    
    if [ "$response" = "200" ]; then
        log "✅ Health check passed (HTTP $response)"
        return 0
    else
        log "❌ Health check failed (HTTP $response)"
        return 1
    fi
}

# Main execution
log "======================================="
log "Starting deployment process"
log "======================================="

attempt=1

while [ $attempt -le $MAX_ATTEMPTS ]; do
    log "Deployment attempt $attempt of $MAX_ATTEMPTS"
    
    if test_connection; then
        if deploy; then
            log "======================================="
            log "✅ Deployment completed successfully!"
            log "======================================="
            
            # Send success notification
            echo "Deployment to $SERVER completed successfully at $(date)" |                 mail -s "✅ Deployment Successful" "$ADMIN_EMAIL"
            
            exit 0
        else
            log "Deployment failed but connection was successful"
            log "Manual intervention may be required"
            
            echo "Deployment failed on $SERVER. Check logs at $LOG_FILE" |                 mail -s "❌ Deployment Failed" "$ADMIN_EMAIL"
            
            exit 1
        fi
    else
        log "Connection attempt $attempt failed"
        
        if [ $attempt -lt $MAX_ATTEMPTS ]; then
            log "Waiting $RETRY_DELAY seconds before retry..."
            sleep $RETRY_DELAY
        fi
    fi
    
    attempt=$((attempt + 1))
done

# All attempts exhausted
log "======================================="
log "❌ All $MAX_ATTEMPTS attempts failed"
log "======================================="

# Detailed failure email
{
    echo "Deployment to $SERVER failed after $MAX_ATTEMPTS attempts"
    echo ""
    echo "Server: $SERVER"
    echo "Time: $(date)"
    echo "User: $(whoami)"
    echo ""
    echo "Last 20 log lines:"
    tail -20 "$LOG_FILE"
} | mail -s "🚨 Critical: Deployment Failed After All Retries" "$ADMIN_EMAIL"

exit 1
```

**Usage:**
```bash
# Make executable
chmod +x deploy-with-retry-enhanced.sh

# Run deployment
./deploy-with-retry-enhanced.sh

# Check logs
tail -f /var/log/deploy.log
```
</details>

---

*This completes Week 1. The guide continues with Week 2: Python, Databases & Web Development...*

# WEEK 2: Python, Databases & Web Development {#week-2}

## Overview: Building Full-Stack Applications

Week 2 focuses on **backend development** - the server-side code that processes data, talks to databases, and serves web pages. You'll learn:
- Python programming fundamentals
- Database design and SQL
- Building REST APIs with Flask
- Deploying applications to AWS

**The Stack You're Building:**
```
Frontend (Browser) → Flask API (Python) → PostgreSQL (Database)
```

---

## Day 1: Python Fundamentals - OOP, Files & Data Processing

### Object-Oriented Programming (OOP)

**Core Concept:** OOP organizes code into reusable "objects" that combine data and behaviors.

**Key Terms:**
- **Class**: Blueprint/template (like a cookie cutter)
- **Object**: Instance created from class (like a cookie)
- **Attributes**: Data stored in object (variables)
- **Methods**: Functions that belong to a class
- **`__init__`**: Constructor method (runs when object created)
- **`self`**: Reference to the current object

**Analogy:** 
- **Class** = Car blueprint
- **Object** = Actual car built from blueprint
- **Attributes** = Color, model, year
- **Methods** = drive(), brake(), honk()

### Basic Class Structure

```python
class ClassName:
    """Docstring describing the class"""
    
    def __init__(self, parameter1, parameter2):
        """Constructor - initializes new object"""
        self.attribute1 = parameter1
        self.attribute2 = parameter2
    
    def method_name(self):
        """Instance method"""
        return f"Accessing {self.attribute1}"
```

**Example - Car Class:**

```python
class Car:
    """Represents a car with make, model, and mileage"""
    
    def __init__(self, make, model, year):
        self.make = make
        self.model = model
        self.year = year
        self.mileage = 0
    
    def drive(self, miles):
        """Add miles to the car's mileage"""
        self.mileage += miles
        return f"Drove {miles} miles. Total: {self.mileage}"
    
    def description(self):
        """Return formatted description"""
        return f"{self.year} {self.make} {self.model}"

# Create objects (instances)
car1 = Car("Toyota", "Camry", 2020)
car2 = Car("Honda", "Civic", 2021)

# Use methods
print(car1.description())      # "2020 Toyota Camry"
print(car1.drive(100))         # "Drove 100 miles. Total: 100"
print(car1.mileage)            # 100

# car1 and car2 are separate objects
print(car2.mileage)            # 0 (not affected by car1)
```

### Understanding `self`

**What is `self`?**
- Reference to the current instance
- Python passes it automatically
- Must be first parameter of instance methods
- Used to access attributes and methods within the class

```python
class Person:
    def __init__(self, name):
        self.name = name  # Store name in THIS object
    
    def greet(self):
        # Access THIS object's name
        return f"Hello, I'm {self.name}"

person1 = Person("Alice")
person2 = Person("Bob")

# When you call person1.greet():
# Python automatically passes person1 as self
print(person1.greet())  # "Hello, I'm Alice"
print(person2.greet())  # "Hello, I'm Bob"
```

### Real-World Example - CSV Reader Class

```python
import csv

class CSVReader:
    """Reads and processes CSV files"""
    
    def __init__(self, filename):
        self.filename = filename
        self.data = []
        self.headers = []
    
    def load(self):
        """Load CSV file into memory"""
        with open(self.filename, 'r') as file:
            reader = csv.DictReader(file)
            self.headers = reader.fieldnames
            self.data = list(reader)
        
        print(f"Loaded {len(self.data)} rows from {self.filename}")
        return self
    
    def filter_by(self, column, value):
        """Filter rows where column equals value"""
        self.data = [row for row in self.data if row.get(column) == value]
        print(f"Filtered to {len(self.data)} rows")
        return self
    
    def get_column(self, column_name):
        """Extract single column as list"""
        return [row[column_name] for row in self.data]
    
    def save(self, output_filename):
        """Save current data to new CSV"""
        if not self.data:
            print("No data to save")
            return
        
        with open(output_filename, 'w', newline='') as file:
            writer = csv.DictWriter(file, fieldnames=self.headers)
            writer.writeheader()
            writer.writerows(self.data)
        
        print(f"Saved {len(self.data)} rows to {output_filename}")

# Usage - Method chaining
reader = CSVReader('employees.csv')
reader.load().filter_by('department', 'Engineering').save('engineers.csv')

# Or step by step
reader = CSVReader('sales.csv')
reader.load()
reader.filter_by('region', 'West')
names = reader.get_column('name')
print(names)
```

### File Operations

**File Modes:**
```python
'r'   # Read only (default) - file must exist
'w'   # Write only - creates new file or OVERWRITES existing
'a'   # Append - creates new file or adds to end of existing
'r+'  # Read and write
'x'   # Create only - fails if file exists
'b'   # Binary mode (add to others: 'rb', 'wb')
```

**The `with` Statement (ALWAYS USE THIS):**

```python
# ✅ GOOD - File closes automatically
with open('file.txt', 'r') as file:
    content = file.read()
# File automatically closed here

# ❌ BAD - Must remember to close
file = open('file.txt', 'r')
content = file.read()
file.close()  # Might forget this!
```

**Reading Files:**

```python
# Read entire file as string
with open('data.txt', 'r') as file:
    content = file.read()
    print(content)

# Read line by line (memory efficient for large files)
with open('data.txt', 'r') as file:
    for line in file:
        print(line.strip())  # strip() removes \n

# Read all lines into list
with open('data.txt', 'r') as file:
    lines = file.readlines()  # ['line1\n', 'line2\n', ...]

# Read first N lines
with open('data.txt', 'r') as file:
    first_line = file.readline()
    second_line = file.readline()
```

**Writing Files:**

```python
# Write (OVERWRITES file if exists!)
with open('output.txt', 'w') as file:
    file.write("Hello World\n")
    file.write("Second line\n")

# Append (adds to end)
with open('log.txt', 'a') as file:
    from datetime import datetime
    file.write(f"{datetime.now()}: Event occurred\n")

# Write multiple lines
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]
with open('output.txt', 'w') as file:
    file.writelines(lines)
```

### CSV Operations

**Why CSV?**
- Universal format for tabular data
- Excel, Google Sheets, databases can all read/write CSV
- Human-readable plain text
- No proprietary format lock-in

**Reading CSV - DictReader (Recommended):**

```python
import csv

with open('employees.csv', 'r') as file:
    reader = csv.DictReader(file)
    
    for row in reader:
        # row is a dictionary
        print(f"{row['name']} works in {row['department']}")
```

**Why DictReader over reader?**
- Access columns by name: `row['email']` vs `row[2]`
- More readable code
- Less error-prone if columns reordered
- Self-documenting

**Writing CSV - DictWriter (Recommended):**

```python
import csv

data = [
    {'name': 'Alice', 'age': 30, 'city': 'NYC'},
    {'name': 'Bob', 'age': 25, 'city': 'LA'}
]

with open('output.csv', 'w', newline='') as file:
    fieldnames = ['name', 'age', 'city']
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    
    writer.writeheader()      # Write column names
    writer.writerows(data)    # Write all rows
```

**IMPORTANT:** Always use `newline=''` on Windows to prevent blank lines between rows.

**Complete CSV Processing Example:**

```python
import csv
from datetime import datetime

class SalesReport:
    """Process sales data and generate reports"""
    
    def __init__(self, input_file):
        self.input_file = input_file
        self.sales = []
    
    def load_data(self):
        """Load sales data from CSV"""
        with open(self.input_file, 'r') as file:
            reader = csv.DictReader(file)
            self.sales = list(reader)
            # Convert numeric fields
            for sale in self.sales:
                sale['amount'] = float(sale['amount'])
                sale['quantity'] = int(sale['quantity'])
        
        print(f"Loaded {len(self.sales)} sales records")
    
    def total_revenue(self):
        """Calculate total revenue"""
        return sum(sale['amount'] for sale in self.sales)
    
    def sales_by_product(self):
        """Group sales by product"""
        products = {}
        for sale in self.sales:
            product = sale['product']
            if product not in products:
                products[product] = []
            products[product].append(sale)
        return products
    
    def export_summary(self, output_file):
        """Export summary report"""
        products = self.sales_by_product()
        
        summary = []
        for product, sales in products.items():
            total = sum(s['amount'] for s in sales)
            qty = sum(s['quantity'] for s in sales)
            summary.append({
                'product': product,
                'total_sales': total,
                'units_sold': qty,
                'avg_price': total / qty if qty > 0 else 0
            })
        
        # Sort by total sales descending
        summary.sort(key=lambda x: x['total_sales'], reverse=True)
        
        with open(output_file, 'w', newline='') as file:
            writer = csv.DictWriter(file, fieldnames=summary[0].keys())
            writer.writeheader()
            writer.writerows(summary)
        
        print(f"Summary saved to {output_file}")

# Usage
report = SalesReport('sales.csv')
report.load_data()
print(f"Total Revenue: ${report.total_revenue():,.2f}")
report.export_summary('sales_summary.csv')
```

### JSON Operations

**JSON** = **J**ava**S**cript **O**bject **N**otation

**Why JSON?**
- APIs use JSON for data exchange
- Config files (package.json, settings.json)
- NoSQL databases store JSON
- Web applications communicate via JSON
- Human-readable AND machine-parseable

**JSON Syntax Rules:**
- Must use **double quotes** for strings
- No trailing commas
- Keys must be strings
- Values: string, number, boolean, array, object, null

**Python ↔ JSON Type Mapping:**

| Python | JSON |
|--------|------|
| dict | object |
| list | array |
| tuple | array |
| str | string |
| int, float | number |
| True | true |
| False | false |
| None | null |

**Reading JSON:**

```python
import json

# From file
with open('data.json', 'r') as file:
    data = json.load(file)  # Returns dict or list

# From string
json_string = '{"name": "Alice", "age": 30}'
data = json.loads(json_string)  # 's' = string

print(data['name'])  # Alice
```

**Writing JSON:**

```python
import json

data = {
    "name": "Alice",
    "age": 30,
    "skills": ["Python", "SQL", "AWS"],
    "active": True
}

# To file (pretty-printed)
with open('output.json', 'w') as file:
    json.dump(data, file, indent=4)

# To string
json_string = json.dumps(data, indent=2)
```

**JSON Formatting Options:**

```python
import json

data = {"name": "Alice", "age": 30}

# Compact (one line)
json.dumps(data)
# '{"name": "Alice", "age": 30}'

# Pretty-printed
json.dumps(data, indent=4)
# {
#     "name": "Alice",
#     "age": 30
# }

# Sorted keys
json.dumps(data, sort_keys=True)

# Ensure ASCII (escape unicode)
json.dumps(data, ensure_ascii=True)
```

### JSON to CSV Conversion

**Simple Case - Flat Structure:**

```python
import json
import csv

# Read JSON
with open('users.json', 'r') as file:
    users = json.load(file)

# users = [
#     {"name": "Alice", "email": "alice@ex.com", "age": 30},
#     {"name": "Bob", "email": "bob@ex.com", "age": 25}
# ]

# Write CSV
with open('users.csv', 'w', newline='') as file:
    if users:
        fieldnames = users[0].keys()
        writer = csv.DictWriter(file, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(users)
```

**Complex Case - Nested JSON:**

```python
import json
import csv

# Read nested JSON
with open('api_response.json', 'r') as file:
    data = json.load(file)

# data = {
#     "users": [
#         {
#             "name": "Alice",
#             "contact": {"email": "alice@ex.com", "phone": "555-1234"},
#             "skills": ["Python", "SQL"]
#         }
#     ]
# }

# Flatten structure
flattened = []
for user in data['users']:
    flat = {
        'name': user['name'],
        'email': user['contact']['email'],
        'phone': user['contact']['phone'],
        'skills': ', '.join(user['skills'])  # Array to string
    }
    flattened.append(flat)

# Write to CSV
with open('users.csv', 'w', newline='') as file:
    writer = csv.DictWriter(file, fieldnames=flattened[0].keys())
    writer.writeheader()
    writer.writerows(flattened)
```

**ETL Pipeline Example:**

```python
import json
import csv
import requests
from datetime import datetime

class APItoCSVPipeline:
    """Extract data from API, transform, load to CSV"""
    
    def __init__(self, api_url):
        self.api_url = api_url
        self.data = []
    
    def extract(self):
        """Fetch data from API"""
        print(f"Fetching data from {self.api_url}...")
        response = requests.get(self.api_url)
        response.raise_for_status()
        self.data = response.json()
        print(f"✅ Extracted {len(self.data)} records")
    
    def transform(self):
        """Clean and transform data"""
        print("Transforming data...")
        transformed = []
        
        for record in self.data:
            # Handle missing values
            clean = {
                'id': record.get('id', 'N/A'),
                'name': record.get('name', 'Unknown').strip(),
                'email': record.get('email', '').lower(),
                'created_date': self._parse_date(record.get('created_at')),
                'status': record.get('active', False)
            }
            transformed.append(clean)
        
        self.data = transformed
        print(f"✅ Transformed {len(self.data)} records")
    
    def _parse_date(self, date_string):
        """Parse ISO date string"""
        if not date_string:
            return datetime.now().strftime('%Y-%m-%d')
        try:
            return datetime.fromisoformat(date_string).strftime('%Y-%m-%d')
        except:
            return datetime.now().strftime('%Y-%m-%d')
    
    def load(self, output_file):
        """Save to CSV"""
        print(f"Loading data to {output_file}...")
        
        if not self.data:
            print("No data to load")
            return
        
        with open(output_file, 'w', newline='') as file:
            writer = csv.DictWriter(file, fieldnames=self.data[0].keys())
            writer.writeheader()
            writer.writerows(self.data)
        
        print(f"✅ Loaded {len(self.data)} records to {output_file}")
    
    def run(self, output_file):
        """Run complete ETL pipeline"""
        try:
            self.extract()
            self.transform()
            self.load(output_file)
            print("✅ Pipeline completed successfully!")
        except Exception as e:
            print(f"❌ Pipeline failed: {e}")

# Usage
pipeline = APItoCSVPipeline('https://api.example.com/users')
pipeline.run('users_export.csv')
```

### Check Your Understanding

**Question 1:** Explain the difference between `json.load()` and `json.loads()`.

<details>
<summary>Answer</summary>

**`json.load()` (no 's'):**
- Reads JSON from a **file object**
- Parameter: file handle
```python
with open('data.json') as f:
    data = json.load(f)  # f is file object
```

**`json.loads()` (with 's' for "string"):**
- Parses JSON from a **string**
- Parameter: string
```python
json_str = '{"name": "Alice"}'
data = json.loads(json_str)  # json_str is string
```

**Same pattern for writing:**
- `json.dump(data, file)` - Write to file
- `json.dumps(data)` - Convert to string

**Mnemonic:** The 's' means "string"
</details>

**Question 2:** Create a class that reads a CSV file, filters rows, and exports statistics.

<details>
<summary>Answer</summary>

```python
import csv
from collections import defaultdict

class DataAnalyzer:
    """Analyze CSV data and generate statistics"""
    
    def __init__(self, filename):
        self.filename = filename
        self.data = []
        self.stats = {}
    
    def load(self):
        """Load CSV file"""
        with open(self.filename, 'r') as file:
            reader = csv.DictReader(file)
            self.data = list(reader)
        
        print(f"Loaded {len(self.data)} rows")
        return self
    
    def filter(self, column, condition):
        """Filter rows based on condition function"""
        self.data = [row for row in self.data if condition(row[column])]
        print(f"Filtered to {len(self.data)} rows")
        return self
    
    def calculate_stats(self, numeric_column):
        """Calculate statistics for numeric column"""
        values = [float(row[numeric_column]) for row in self.data]
        
        self.stats = {
            'count': len(values),
            'sum': sum(values),
            'mean': sum(values) / len(values),
            'min': min(values),
            'max': max(values)
        }
        
        return self
    
    def group_by_stats(self, group_column, numeric_column):
        """Calculate stats grouped by column"""
        groups = defaultdict(list)
        
        for row in self.data:
            groups[row[group_column]].append(float(row[numeric_column]))
        
        group_stats = {}
        for group, values in groups.items():
            group_stats[group] = {
                'count': len(values),
                'total': sum(values),
                'average': sum(values) / len(values)
            }
        
        self.stats = group_stats
        return self
    
    def print_stats(self):
        """Print statistics"""
        print("\nStatistics:")
        print("-" * 40)
        for key, value in self.stats.items():
            print(f"{key}: {value}")
    
    def export_summary(self, output_file):
        """Export summary to CSV"""
        with open(output_file, 'w', newline='') as file:
            if isinstance(self.stats, dict) and isinstance(list(self.stats.values())[0], dict):
                # Grouped stats
                rows = []
                for group, stats in self.stats.items():
                    row = {'group': group}
                    row.update(stats)
                    rows.append(row)
                
                writer = csv.DictWriter(file, fieldnames=rows[0].keys())
                writer.writeheader()
                writer.writerows(rows)
            else:
                # Simple stats
                writer = csv.DictWriter(file, fieldnames=['metric', 'value'])
                writer.writeheader()
                for key, value in self.stats.items():
                    writer.writerow({'metric': key, 'value': value})
        
        print(f"Summary exported to {output_file}")

# Usage
analyzer = DataAnalyzer('sales.csv')

# Simple filter and stats
analyzer.load() \
    .filter('region', lambda x: x == 'West') \
    .calculate_stats('revenue') \
    .print_stats() \
    .export_summary('west_summary.csv')

# Group by analysis
analyzer2 = DataAnalyzer('sales.csv')
analyzer2.load() \
    .group_by_stats('product', 'revenue') \
    .print_stats() \
    .export_summary('product_revenue.csv')
```
</details>

---

*The guide continues with PostgreSQL Databases, Flask Web Development, and AWS deployment...*

Due to the extensive nature of the remaining content (covering PostgreSQL, Flask, AWS services, Docker, VPC, networking, and architecture), this represents approximately 40% of the complete study guide. Would you like me to continue with specific sections, or would you prefer I create separate focused documents for each week?