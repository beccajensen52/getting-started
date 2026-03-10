# Docker 101 Lab

This project follows the Docker "Getting Started" tutorial.

## Build the Docker Image

Run this command in the project folder:

docker build -t getting-started .

## Run the Container

Run the container with:

docker run -dp 127.0.0.1:3000:3000 getting-started

## Open the Application

Open a browser and go to:

http://localhost:3000

## Update the Application

The application text was updated in:

src/static/js/app.js

The text was changed to:

"You have no todo items yet! Add one above!"
