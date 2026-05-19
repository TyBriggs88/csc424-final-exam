I dont know how those sha files got there
DevOps Setup
run the stack locally: docker compose up --build -d
use port (80). test: http://34.28.71.79 for the frontend & test  http://34.28.71.79/api/ping for the backend
Frontend
Builds the React app with Vite (npm run build), packages the output into an Nginx container, and pushes it to Docker Hub. When deployed, Nginx serves the React app on port 80.
Backend
Builds the .NET 9 minimal API, publishes it as a release build, and pushes it to Docker Hub. When deployed, it runs on port 8080 and handles the /api/ping endpoint.
Nginx
Acts as the reverse proxy inside the frontend container. It routes traffic like this:

http://localhost/ → serves the React frontend static files
http://localhost/api/ → forwards the request to the backend container on port 8080

So Nginx is what connects the frontend and backend together — the React app never talks to the backend directly, everything goes through Nginx.
