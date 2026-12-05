# Gateway Service
# 1. Base image: small official Node.js 20 image (Alpine Linux)
FROM node:20-alpine

# 2. Working directory inside the container
WORKDIR /usr/src/app

# 3. Install dependencies first (copied separately so Docker can cache this layer)
COPY package*.json ./
RUN npm install --omit=dev && npm cache clean --force

# 4. Copy the application code
COPY app.js ./

# Run as the non-root "node" user that ships with the image
USER node

# 5. Port the service listens on
EXPOSE 3003

# Docker marks the container healthy when /health answers
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:3003/health || exit 1

# 6. Start the service
CMD ["node", "app.js"]
