# Use an official Node.js image as the base image.
# Using an "alpine" version results in a smaller image size.
FROM node:22-alpine

# Set the working directory inside the container.
WORKDIR /app

# Copy package.json and package-lock.json to the working directory.
# This allows npm install to run efficiently due to Docker's layer caching.
COPY package*.json ./

# Install application dependencies.
RUN npm install

# Copy the rest of the application code to the container.
COPY . .

# Expose the port your Express app listens on.
# Change 3000 if your app uses a different port (e.g., 5000).
EXPOSE 7777

# Define the command to start the application when the container runs.
CMD ["npm", "run", "start"]
