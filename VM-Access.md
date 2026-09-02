# VM Access

## Overview

This page documents how to access the TGMS development and testing environment, including Virtual Machines, containerised services, and database access procedures.

## Prerequisites

- SSH client installed on your local machine
- Access credentials provided by the project lead
- VPN connection (if accessing remote VMs)
- Docker and Docker Compose installed (for local containerised development)

## Local Development Environment

The TGMS project uses Docker Compose to run the backend services locally. This is the primary development environment for most developers.

### Starting the Local Environment

```bash
cd backend
docker-compose up -d
```

This command starts the PostgreSQL database service in the background.

### Stopping the Local Environment

```bash
cd backend
docker-compose down
```

### Verifying Services are Running

```bash
docker-compose ps
```

Expected output:
```
NAME      IMAGE           STATUS         PORTS
postgres  postgres:17     Up 2 minutes   0.0.0.0:5432->5432/tcp
```

## Database Access

### PostgreSQL Connection Details (Local)

| Parameter | Value |
|-----------|-------|
| Host | `localhost` |
| Port | `5432` |
| Database | `testdb` |
| Username | `test` |
| Password | `test` |

### Connecting via psql (Command Line)

```bash
psql -h localhost -U test -d testdb
```

When prompted, enter password: `test`

### Connecting via Database Client (DBeaver, pgAdmin, etc.)

1. Create a new PostgreSQL connection
2. Set the following parameters:
   - Server Host: `localhost`
   - Port: `5432`
   - Database: `testdb`
   - Username: `test`
   - Password: `test`
3. Test the connection
4. Click "Save" to persist the connection

### Creating a Database Tunnel

If you need to access the database through a secure tunnel:

```bash
# Via SSH port forwarding (if using remote VM)
ssh -L 5432:localhost:5432 user@remote-host

# Then connect locally to localhost:5432
psql -h localhost -U test -d testdb
```

## Backend Service Access

### Running the Spring Boot Backend

```bash
cd backend

# With dev profile
SPRING_PROFILES_ACTIVE=dev \
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/testdb \
SPRING_DATASOURCE_USERNAME=test \
SPRING_DATASOURCE_PASSWORD=test \
mvn spring-boot:run
```

### Verifying Backend is Running

The backend runs on port `9071` by default. Check if it's responding:

```bash
curl -i http://localhost:9071/actuator/health
```

Expected response:
```
HTTP/1.1 200 OK
{
  "status": "UP"
}
```

### Environment Variables for Backend

| Variable | Default | Purpose |
|----------|---------|---------|
| `SERVER_PORT` | `9071` | Backend service port |
| `SPRING_PROFILES_ACTIVE` | `dev` | Active Spring profile |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/testdb` | Database connection string |
| `SPRING_DATASOURCE_USERNAME` | `test` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | `test` | Database password |

## Frontend Service Access

### Running the React Frontend

```bash
cd frontend

# Install dependencies (first time only)
npm install

# Start dev server
npm run dev
```

The frontend runs on `http://localhost:8080` and includes Hot Module Replacement (HMR) for live reloading during development.

## Common Ports and Services

| Service | Port | URL | Purpose |
|---------|------|-----|---------|
| Frontend (Vite) | `8080` | `http://localhost:8080` | React development server |
| Backend (Spring Boot) | `9071` | `http://localhost:9071` | Java backend API |
| Database (PostgreSQL) | `5432` | `localhost:5432` | TGMS data store |
| API Health Check | `9071` | `http://localhost:9071/actuator/health` | Backend health status |

## Troubleshooting

### Database Connection Refused

**Problem:** `psql: error: FATAL: connect failed`

**Solutions:**
1. Verify Docker Compose is running: `docker-compose ps`
2. Check port mapping: `docker-compose logs postgres`
3. Restart the database service:
   ```bash
   docker-compose down
   docker-compose up -d
   ```
4. Verify credentials are correct

### Backend Fails to Start

**Problem:** `java.sql.SQLException: Cannot get a connection`

**Solutions:**
1. Ensure PostgreSQL is running: `docker-compose ps`
2. Verify environment variables are set correctly
3. Check that port `5432` is not in use by another process: `lsof -i :5432`
4. Review backend logs: `tail -f backend/logs/*.log`

### Port Already in Use

**Problem:** `Error: Port 5432/8080/9071 is already in use`

**Solutions:**
1. Identify the process using the port: `lsof -i :PORT_NUMBER`
2. Kill the process: `kill -9 PID` (replace PID with the actual process ID)
3. Alternatively, change the port in `docker-compose.yml` or environment variables

### Frontend HMR Not Working

**Problem:** Changes are not reflected in the browser

**Solutions:**
1. Verify the frontend dev server is running: `npm run dev`
2. Check browser console for errors (F12)
3. Clear browser cache (Ctrl+Shift+Delete or Cmd+Shift+Delete)
4. Restart the dev server: `npm run dev`

## SSH Access to Remote VMs

For accessing remote development or testing VMs:

```bash
# Connect to a remote VM
ssh -i /path/to/private/key user@vm-hostname

# With verbose output for debugging
ssh -v -i /path/to/private/key user@vm-hostname

# Establish port forwarding for database tunnel
ssh -i /path/to/private/key -L 5432:localhost:5432 user@vm-hostname
```

**Note:** SSH key permissions should be `600`:
```bash
chmod 600 /path/to/private/key
```

## Security Considerations

- **Never commit credentials** to version control. Use environment variables exclusively.
- **Use SSH keys** instead of password authentication for production access.
- **Rotate credentials** regularly, especially for shared test databases.
- **Limit database access** to necessary IP addresses via firewall rules.
- **Monitor database activity** for suspicious connections.
- **Disable Swagger UI** in production (`springdoc.swagger-ui.enabled: false`).

## Docker Commands Reference

| Command | Purpose |
|---------|---------|
| `docker-compose up -d` | Start all services in background |
| `docker-compose down` | Stop and remove all services |
| `docker-compose ps` | List running services |
| `docker-compose logs -f postgres` | Follow PostgreSQL logs |
| `docker-compose exec postgres psql -U test -d testdb` | Execute psql inside container |
| `docker-compose restart postgres` | Restart a specific service |

## References

- Spring Boot Configuration: [backend/pom.xml](../../../backend/pom.xml)
- Docker Compose Setup: [backend/docker-compose.yml](../../../backend/docker-compose.yml)
- Frontend Configuration: [frontend/vite.config.ts](../../../frontend/vite.config.ts)
- MPA Backend Instructions: [.github/instructions/mpa-backend-spring-boot.instructions.md](../../../.github/instructions/mpa-backend-spring-boot.instructions.md)
