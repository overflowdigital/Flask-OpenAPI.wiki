# Configuration (WIP)
Flask-OpenAPI is configured through the use of a dictionary in your Flask application config. The dictionary needs to be called `SWAGGER` in order for Flask-OpenAPI to pick it up.

## `openapi`
The `openapi` key is used to configure the version of OpenAPI that Flask-OpenAPI will operate with. This **cannot** be used in conjunction with the `swagger` configuration key. The `openapi` key will take precedence over the `swagger` key.


## Example
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'openapi': '3.0.1'
}
```

## `swagger`
The `swagger` key, or `swagger_version` is used to configure the version of Swagger that Flask-OpenAPI will operate with to provide backward compatibility with Swagger v2. This **cannot** be used in conjunction with the `openapi` configuration key. The `openapi` key will take precedence over the `swagger` key.

## Example
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'swagger': '2.0.0'
}
```

## `swagger_ui`
The `swagger_ui` key is used to enable or disable the Swagger UI accessible at the `/apidocs/` route.

### Example
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'swagger_ui': True
}
```

## `info`
The `info` key configures various details of your API that will be displayed in the UI.

### Available sub-keys:
| Key            | Type   | Description                                                                                  |
|----------------|--------|----------------------------------------------------------------------------------------------|
| `version`        | String | The version of your API                                                                      |
| `description`    | String | The description of your API                                                                  |
| `title`          | String | The title of your API                                                                        |
| `termsOfService` | String | A URL that points to your applications Terms of Service. Useful if your API docs are public. |

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'info': {
    'version': '1.0.0',
    'title': 'My API',
    'description': 'This is my API',
    'termsOfService': 'https://example.com/terms'
  }
}
```
