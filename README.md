# EduSynth - Project Scaffold (Frontend + Backend)

## Struktur
- frontend/ - statis HTML/CSS/JS
  - index.html (landing/login/register)
  - dashboard.html (dashboard demo)
  - style.css
  - script.js
- backend/ - Flask + SQLAlchemy API
  - app.py
  - database.py
  - models.py
  - requirements.txt

## Cara jalankan (lokal)
1. Backend:
   ```
   cd backend
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   python app.py
   ```
   Server berjalan di http://localhost:5000

2. Frontend:
   - Buka `frontend/index.html` langsung di browser (untuk fitur fetch di file:// mungkin perlu menyajikan file lewat simple server)
   - Atau jalankan:
     ```
     cd frontend
     python -m http.server 8000
     ```
     dan buka http://localhost:8000/index.html

Catatan:
- Token yang dikembalikan pada /api/login adalah demo-token. Untuk produksi buat JWT.
- File ini adalah scaffold awal sesuai spesifikasi PDF yang diberikan. Jika mau lanjut saya bisa:
  - Tambah autentikasi JWT
  - Buat docker-compose
  - Tambah fitur mentor AI dan integrasi eksternal (OpenAI) sesuai PDF


## Run with Docker (recommended)
Build and run:
```
docker-compose up --build
```
App will be available at http://localhost:5000

## API endpoints
- POST /api/register {name,email,password,major}
- POST /api/login {email,password} -> returns JWT token
- GET /api/courses
- POST /api/mentor {question} (requires Authorization: Bearer <token>)



## Notes
- To enable OpenAI-powered mentor, set OPENAI_API_KEY in your .env. Endpoint: POST /api/mentor_openai
- Profile endpoints: GET/PUT /api/profile (requires Bearer token)
