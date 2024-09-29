# API Endpoints

 ## Available Endpoints
| Endpoint              | Description                                            |
|-----------------------|--------------------------------------------------------|
| `/api/all`            | Returns all available data types.                     |
| `/api/skills`         | Returns skill-related data.                            |
| `/api/menu`           | Returns navigation menu data.                          |
| `/api/portafolio`     | Returns data about portfolio projects.                 |
| `/api/socialIcons`    | Returns social media icons.                            |
| `/api/tools`          | Returns data about user tools.                         |
| `/api/user`           | Returns user data.                                    |

## Error Handling
If a non-existent data type is requested, the API will return a 404 response:
```json
    {
      "status": 404
    }
```

