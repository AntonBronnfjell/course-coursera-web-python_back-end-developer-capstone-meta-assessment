# Little Lemon Restaurant - Backend Developer Capstone

A comprehensive Django-based restaurant management system developed as part of the Meta Backend Developer Capstone project. This application provides a complete backend solution for managing restaurant operations including menu items, table bookings, and user authentication.

## Description

This project is a full-featured restaurant management system built with Django and Django REST Framework. It demonstrates proficiency in backend development, RESTful API design, database modeling, authentication, and modern Python web development practices. The application serves as the backend for the Little Lemon restaurant, providing APIs for menu management, reservation booking, and user management.

## Features

- **Menu Management**: Full CRUD operations for restaurant menu items
- **Booking System**: Table reservation management with authentication
- **RESTful API**: Well-structured API endpoints for all operations
- **User Authentication**: Token-based authentication using Djoser
- **Admin Interface**: Django admin panel for easy data management
- **Static Content**: Restaurant website with images and styling
- **API Documentation**: Clear endpoint structure for frontend integration

## Technology Stack

- **Framework**: Django 5.0.3
- **API**: Django REST Framework
- **Authentication**: Djoser, Token Authentication
- **Database**: SQLite (development), MySQL-ready
- **Python**: 3.10
- **Package Management**: Pipenv

## Project Structure

```
course-coursera-web-python-back-end-developer-capstone-meta-assessment/
├── littlelemon/          # Main Django project configuration
│   ├── settings.py       # Project settings
│   ├── urls.py          # Root URL configuration
│   └── wsgi.py          # WSGI configuration
├── restaurant/           # Main restaurant application
│   ├── models.py        # Data models (Booking, MenuItem)
│   ├── views.py         # API views and viewsets
│   ├── serializers.py   # DRF serializers
│   ├── urls.py          # App URL patterns
│   ├── admin.py         # Admin interface configuration
│   ├── migrations/      # Database migrations
│   └── static/          # Static files (CSS, images)
├── templates/           # HTML templates
│   └── index.html       # Restaurant homepage
├── tests/               # Test suite
│   ├── test_views.py    # View tests
│   └── test-models.py   # Model tests
├── static/              # Additional static files
│   └── img/grades/      # Capstone grade screenshots
├── manage.py            # Django management script
├── Pipfile              # Pipenv dependencies
└── README.md            # This file
```

## Installation

### Prerequisites

- Python 3.10 or higher
- Pipenv (install with `pip install pipenv`)

### Setup Steps

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd course-coursera-web-python_back-end-developer-capstone-meta-assessment
   ```

2. **Install dependencies using Pipenv**:
   ```bash
   pipenv install
   ```

3. **Activate the virtual environment**:
   ```bash
   pipenv shell
   ```

4. **Apply database migrations**:
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser** (for admin access):
   ```bash
   python manage.py createsuperuser
   ```

6. **Collect static files**:
   ```bash
   python manage.py collectstatic --noinput
   ```

## Database Setup

The project uses SQLite by default for development. The database schema includes:

### Models

- **MenuItem**: Restaurant menu items with dish name, price, and inventory
- **Booking**: Table reservations with customer name, number of guests, and booking date

### Running Migrations

```bash
# Create new migrations (if models change)
python manage.py makemigrations

# Apply migrations
python manage.py migrate
```

## Running the Application

### Development Server

Start the Django development server:

```bash
python manage.py runserver
```

The application will be available at `http://localhost:8000/`

### Accessing the Admin Panel

Navigate to `http://localhost:8000/admin/` and log in with your superuser credentials to manage:
- Menu items
- Bookings
- Users and permissions

## API Endpoints

### Authentication

- `POST /auth/users/` - Register new user
- `POST /auth/token/login/` - Login and get token
- `POST /auth/token/logout/` - Logout
- `POST /api-token-auth` - Obtain auth token

### Menu Items

- `GET /api/menu/items` - List all menu items
- `POST /api/menu/items` - Create new menu item
- `GET /api/menu/items/<id>` - Retrieve specific menu item
- `PUT /api/menu/items/<id>` - Update menu item
- `DELETE /api/menu/items/<id>` - Delete menu item

### Bookings (Authenticated)

- `GET /api/booking/tables/` - List all bookings
- `POST /api/booking/tables/` - Create new booking
- `GET /api/booking/tables/<id>/` - Retrieve specific booking
- `PUT /api/booking/tables/<id>/` - Update booking
- `DELETE /api/booking/tables/<id>/` - Delete booking

**Note**: Booking endpoints require authentication. Include the token in the request header:
```
Authorization: Token <your-auth-token>
```

## Testing

The project includes a comprehensive test suite located in the `tests/` directory.

### Running Tests

```bash
# Run all tests
python manage.py test

# Run specific test file
python manage.py test tests.test_views
python manage.py test tests.test_models

# Run with verbose output
python manage.py test --verbosity=2
```

### Test Coverage

- **Model Tests** (`test-models.py`): Tests for MenuItem and Booking models
- **View Tests** (`test_views.py`): Tests for API endpoints and views

## Static Files

The application includes rich static content:

### Images
- Restaurant interior and food photos
- Logo and branding assets
- Chef and team photos
- Menu item images (Bruschetta, Greek Salad, Grilled Fish, Pasta, Lemon Dessert)

### CSS
- Custom styling in `restaurant/static/restaurant/css/style.css`

### Grade Screenshots
The `static/img/grades/` directory contains screenshots of the capstone module grades:
- Module #1 Grade
- Module #2 Grade
- Module #4 Grade

## Development

### Dependencies

Key packages (defined in `Pipfile`):
- `django` - Web framework
- `djangorestframework` - REST API toolkit
- `djoser` - Authentication endpoints
- `mysqlclient` - MySQL database adapter

### Environment Variables

For production deployment, create a `.env` file with:
```
SECRET_KEY=your-secret-key
DEBUG=False
ALLOWED_HOSTS=your-domain.com
DATABASE_URL=your-database-url
```

## API Usage Examples

### Get Menu Items
```bash
curl http://localhost:8000/api/menu/items
```

### Create Booking (with authentication)
```bash
curl -X POST http://localhost:8000/api/booking/tables/ \
  -H "Authorization: Token your-token-here" \
  -H "Content-Type: application/json" \
  -d '{"name": "John Doe", "no_of_guests": 4, "booking_date": "2024-12-25"}'
```

## License

This project was created as part of the Meta Backend Developer Professional Certificate program on Coursera.

## Author

Developed as a capstone project demonstrating backend development skills including:
- Django framework proficiency
- RESTful API design
- Database modeling and migrations
- Authentication and authorization
- Testing and quality assurance
- Version control with Git

## Acknowledgments

- Meta Back-End Developer Professional Certificate
- Coursera
- Django and Django REST Framework communities

