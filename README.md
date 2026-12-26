# Carte
A portfolio building web application.

## Run the backend
From the project's root folder:

1. Create a virtual enviroment: `python -m venv venv`
2. Activate it: `source venv/bin/activate`
3. Install the packages: `pip install -r backend/requirements.txt`
4. Start the server: `fastapi dev app/main.py`

Check it works: open `http://localhost:8000/api/health`. You should see `{status: ok}`

