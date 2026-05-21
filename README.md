# Sistema de Gestión Académica (SGA)
## Sprint 0 Goal
El equipo tiene el entorno configurado, el repositorio Git Flow activo,
el SRS en borrador (IEEE 830) y el Product Backlog en GitHub Projects.
## Equipo — sga-InkaHubDevelopments
| Rol | Integrante | GitHub |
|---------------|---------------------|------------------|
| Product Owner | oscar | @ZarateGuillenOscar |
| Scrum Master | cristhian | @CristhianVargas04 |
| Backend Dev | manuel | @ManuelCanorioBashualdo |
| Backend Dev | carlos | @carlos-n-a |
| Frontend Dev | eddie | @Moden-Jess |
| QA / DevOps | franklyn | @Frank06-mu |
## Stack Tecnológico
- Python 3.12+ | Django 5.1 | DRF 3.15+
- Bootstrap 5 | SQLite (dev) | PostgreSQL (prod)
## Cómo ejecutar el proyecto localmente
```bash
git clone https://github.com/@CristhianVargas04/sga-InkaHubDevelopments.git
cd sga-InkaHubDevelopments
python -m venv venv
venv\Scripts\activate # Windows
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
Navegar a http://127.0.0.1:8000/