
# Dockerfile for Node.js Application

## 1. Project Structure

node-app/
	├── src/
	├── package.json
	├── package-lock.json
	└── Dockerfile

## 2. Dockerfile

```dockerFile

# downloads base image from dockerHub which will have installattion of node & NPM installation
FROM node:22-alpine

# Set working directory
WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application source code
COPY . .

# Expose application port
EXPOSE 3000

# Start application
CMD ["npm", "start"]
```
