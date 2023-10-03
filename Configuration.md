# Configuration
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

## `uiversion`
The `uiversion` key configures the version of Swagger UI Flask-OpenAPI will render when visiting the `/apidocs/`.
The available values are `2` for v2, `3` for v3, `4` for v4, and `5` for v5. By default, or if an invalid value is set, the `uiversion` will be set to 3.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'uiversion': 5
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

## `specs_route`
The `specs_route` key will configure the route that the Swagger UI will be served on. By default it is `/apidocs/`.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'specs_route': '/notapidocs/'
}
```

## `url_prefix`
The `url_prefix` key will configure the prefix of the Blueprint that serves the Swagger UI. By default this will be null. This will affect the URL you use to access the Swagger UI.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'url_prefix': '/myurlprefix/'
}
```

## `subdomain`
The `subdomain` key will configure the subdomain of the Blueprint that serves the Swagger UI. By default this will be null. This will affect the URL you use to access the Swagger UI.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'subdomain': 'mysubdomain'
}
```

## `basePath`
The `basePath` key will configure the base path of your API.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'basePath': '/api/v1'
} 
```

## `optional_fields`
The `optional_fields` key will configure fields in your OpenAPI specification files that are considered optional for Flask-OpenAPI to validate with.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'optional_fields': [
    'components', 
    'tags', 
    'paths'
  ]  
}
```

## `doc_dir`
The `doc_dir` key will configure where Flask-OpenAPI stores the compiled OpenAPI specification file.

### Example:
```python
from flask import current_app

current_app.config['SWAGGER'] = {
  'doc_dir': '/path/to/my/spec.yml'
}
```
