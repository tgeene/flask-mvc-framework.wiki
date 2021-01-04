**THIS PAGE IS CURRENTLY OUT OF DATE**

## Initiating

Database Config File: `/application/config/database.py`

Call Library: `from application.libraries.database import db`

## Database Systems

* [MongoDB](https://github.com/tgeene/flask-mvc-framework/wiki/Database-Library-(MongoDB))
* [MySQL](https://github.com/tgeene/flask-mvc-framework/wiki/Database-Library-(MySQL))

## Database Helper

Call Helper: `from application.libraries.database import database_helper`

### Example Usage

	insert = {
		'example_field_1': "test string",
		'example_field_2': 3,
		'example_field_3: False
	}
	insert = database_helper.clean_dict(insert)