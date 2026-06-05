# From: C:\Users\hp\Desktop\project
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
py -m venv .venv
.\.venv\Scripts\Activate 
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

# Run the Faculty Mode app
python -m streamlit run streamlit_app\faculty_mode.py