# model_as_a_service_tutorial
This is the tutorial for made a Machine Learning Model as service for the CPE 312 Subject

# run on your local
**Create virtual environtment.**
```
python3 -m venv .venv
```
**Activate virtual environtment.**
MacOS
```
source venv/bin/activate
```
Window (CMD)
```
.\venv\Scripts\activate.bat
```
Window (PowerShell)
```
.\venv\Scripts\activate.ps1
```
**Install Dependencies**
```
pip install -r requirements.txt
```
**Model Training**
```
python train_model.py
```
**Run for test**
```
flask app.py
```

# Build Containner.
```
docker build -t ds-ml-service .
```

# Run containner.
```
docker run --rm -p 5432:5432  ds-ml-service
```

# NOTE 
- You can use a different port to run the containner according to your port usage.
- If you change the port when run the containner. You need to change in dockerfile too.
- Male sure your **app.py** is in the right format.