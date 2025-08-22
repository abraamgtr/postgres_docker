# Django + PostgreSQL Learning with Docker

A Django web application using PostgreSQL as the database backend, containerized with Docker for easy development and deployment.

## Project Structure

```
postgresql_learn/
├── config/                 # Django project configuration
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py        # Main Django settings
│   ├── urls.py
│   └── wsgi.py
├── docker-compose.yml     # Docker services configuration
├── Dockerfile            # Django app container definition
├── manage.py             # Django management script
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Technologies Used

- **Django 5.2.5** - Python web framework
- **PostgreSQL 17** - Database
- **Docker & Docker Compose** - Containerization
- **psycopg2** - PostgreSQL adapter for Python

## Prerequisites

- Docker and Docker Compose installed on your system
- Basic knowledge of Django and PostgreSQL

## Quick Start

1. **Clone and navigate to the project**:
   ```bash
   cd postgresql_learn
   ```

2. **Start the application**:
   ```bash
   docker-compose up -d
   ```

3. **Apply database migrations**:
   ```bash
   docker-compose exec web python manage.py migrate
   ```

4. **Access the application**:
   - Open your browser and go to `http://localhost:8000`
   - Django development server is now running!

## Docker Services

### Web Service (`web`)
- **Purpose**: Runs the Django application
- **Port**: 8000 (accessible at `http://localhost:8000`)
- **Volume**: Current directory mounted to `/code` for live code reloading
- **Command**: `python manage.py runserver 0.0.0.0:8000`

### Database Service (`db`)
- **Purpose**: PostgreSQL database server
- **Image**: `postgres:17`
- **Database**: `postgres`
- **User**: `postgres`
- **Password**: `postgres`
- **Port**: 5432 (internal to Docker network)

## Common Commands

All Django management commands should be run inside the Docker container:

```bash
# Create database migrations
docker-compose exec web python manage.py makemigrations

# Apply migrations
docker-compose exec web python manage.py migrate

# Create superuser account
docker-compose exec web python manage.py createsuperuser

# Open Django shell
docker-compose exec web python manage.py shell

# Collect static files
docker-compose exec web python manage.py collectstatic

# View logs
docker-compose logs web      # Django logs
docker-compose logs db       # PostgreSQL logs
docker-compose logs -f       # Follow all logs
```

## Database Configuration

The PostgreSQL database is configured in `config/settings.py`:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'postgres',
        'HOST': 'db',  # Docker service name
        'PORT': '5432',
    }
}
```

## Development Workflow

1. **Start containers**: `docker-compose up -d`
2. **Make code changes**: Edit files locally (auto-reloads in container)
3. **Create migrations**: `docker-compose exec web python manage.py makemigrations`
4. **Apply migrations**: `docker-compose exec web python manage.py migrate`
5. **Test changes**: Visit `http://localhost:8000`
6. **Stop containers**: `docker-compose down`

## Troubleshooting

### Connection Errors
If you see `connection to server at "db" failed`:
- Ensure you're running Django commands inside Docker: `docker-compose exec web python manage.py <command>`
- Don't run commands from your local virtual environment when using Docker

### Container Issues
```bash
# Check container status
docker-compose ps

# Restart services
docker-compose restart

# Rebuild containers (if Dockerfile changes)
docker-compose up --build -d

# View detailed logs
docker-compose logs -f web
```

### Database Issues
```bash
# Connect to PostgreSQL directly
docker-compose exec db psql -U postgres -d postgres

# Reset database (WARNING: destroys all data)
docker-compose down -v
docker-compose up -d
docker-compose exec web python manage.py migrate
```

## Learning Goals

This project is designed to help you learn:
- Django web framework fundamentals
- PostgreSQL database operations
- Docker containerization
- Database migrations and schema management
- Django ORM (Object-Relational Mapping)

## Next Steps

1. Create Django apps: `docker-compose exec web python manage.py startapp <app_name>`
2. Define models in your apps
3. Create and apply migrations for your models
4. Build views, templates, and URLs
5. Explore PostgreSQL-specific features

## Resources

- [Django Documentation](https://docs.djangoproject.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [psycopg2 Documentation](https://www.psycopg.org/docs/)
