# TODO: Add base image (e.g., node:16-alpine)
# TODO: Copy frontend code
# TODO: Install dependencies
# TODO: Run frontend app
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

# Start React dev server on all interfaces
CMD ["npm", "start", "--", "--host", "0.0.0.0"]
