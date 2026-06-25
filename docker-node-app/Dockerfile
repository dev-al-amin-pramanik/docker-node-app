# ---- Base image ----
FROM node:18-alpine

# Set working directory inside the container
WORKDIR /usr/src/app

# Copy dependency manifests first (better layer caching)
COPY package*.json ./

# Install only production dependencies
RUN npm install --omit=dev

# Copy the rest of the application source
COPY . .

# App listens on this port
EXPOSE 3000

# Use a non-root user for better security
USER node

# Start the server
CMD ["node", "src/server.js"]
