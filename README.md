# User Profile Card Generator

A simple web application that generates a user profile card from a name, bio, and image URL. The frontend sends data to a Flask backend, which validates it and returns JSON.

## Tech Stack
- HTML, CSS, JavaScript
- Python, Flask

## Project Structure
```
profile-card/
  app.py
  templates/
    index.html
  README.md
```

## How to Run
1. Install Flask:
   ```
   pip install flask
   ```
2. Run the app:
   ```
   python app.py
   ```
3. Open in browser:
   ```
   http://127.0.0.1:5000
   ```

## API
**POST /profile**

Request:
```json
{
  "name": "Priyanka",
  "bio": "I am learning HTML and Flask",
  "image_url": "https://via.placeholder.com/150"
}
```

Success response:
```json
{
  "name": "Priyanka",
  "bio": "I am learning HTML and Flask",
  "image_url": "https://via.placeholder.com/150"
}
```

Error response:
```json
{
  "error": "Image URL must start with https://"
}
```

## Validation Rules
- Name, bio, and image URL are required
- Bio must be maximum 150 characters
- Image URL must start with `https://`
- User input is shown as text only, HTML tags are not executed

## Screenshots

### Valid Input
![Valid Profile Card](screenshots/valid.png)

### Invalid Input
![Invalid Input Error](screenshots/invalid.png)