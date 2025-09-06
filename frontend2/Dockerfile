# Use Node.js LTS
FROM node:18

# Create app directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy all source files
COPY . .

# Expose port your app listens on
EXPOSE 3000

# Start the app
CMD ["npm", "start"]
