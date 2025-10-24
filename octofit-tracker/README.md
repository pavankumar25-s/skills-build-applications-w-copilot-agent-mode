# OctoFit Tracker

## Overview
The OctoFit Tracker is a fitness application designed to help users track their activities, manage their fitness goals, and engage in competitive challenges with friends and teams. The app includes features such as user authentication, activity logging, team management, a competitive leaderboard, and personalized workout suggestions.

## Project Structure
The project is organized into two main directories: `backend` and `frontend`.

### Backend
The backend is built using Django and includes the following components:
- **manage.py**: Command-line utility for administrative tasks.
- **requirements.txt**: Lists the required Python packages for the project.
- **octofit_tracker/**: Contains the main application code, including:
  - **asgi.py**: ASGI configuration for handling asynchronous requests.
  - **settings.py**: Configuration settings for the Django application.
  - **urls.py**: URL routing for the application.
  - **wsgi.py**: WSGI configuration for serving HTTP requests.
  - **apps.py**: Application configuration.
  - **models.py**: Data models for the application.
  - **views.py**: View functions or classes for handling requests.
  - **serializers.py**: Serializers for converting complex data types.
  - **migrations/**: Directory for database migrations.

### Frontend
The frontend is built using JavaScript and includes:
- **package.json**: Configuration file for npm, listing dependencies and scripts.
- **src/**: Contains the source code for the frontend application, including:
  - **index.js**: Entry point for the application.
  - **App.js**: Main application component.

## Setup Instructions

### Backend Setup
1. Create a Python virtual environment:
   ```bash
   python3 -m venv backend/venv
   ```
2. Activate the virtual environment:
   ```bash
   source backend/venv/bin/activate
   ```
3. Install the required packages:
   ```bash
   pip install -r backend/requirements.txt
   ```

### Frontend Setup
1. Navigate to the `frontend` directory.
2. Install the frontend dependencies:
   ```bash
   npm install
   ```

## Usage
To run the backend server, use the following command:
```bash
python backend/manage.py runserver
```

For the frontend, you can start the development server using:
```bash
npm start
```

## Contributing
Contributions are welcome! Please submit a pull request or open an issue for any enhancements or bug fixes.

## License
This project is licensed under the MIT License.