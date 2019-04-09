Database Config File: `/application/config/database.py`

Example Database Config:

    db_config = {
        'driver': 'mongodb',
        'host': '127.0.0.1',
        'port': '27017',
        'database': 'flask-mvc-framework',
        'authorize': False,
        'username': '',
        'password': ''
    }

Initiate DB: `from application.libraries.database import db`