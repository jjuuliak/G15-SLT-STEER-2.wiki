# Requirements

This project runs on Docker so you will want to first make sure you have Docker installed and working on your system.

# Environment config

Before first run, your will need to set a few values in `.env` file. An example file called `.env.example` showing the structure can be found in the main project folder. You can rename it to `.env` and add values for following fields inside:

### API_KEY

Google AI Studio API key. Obtained from https://aistudio.google.com/apikey

### MONGO_USER

MongoDB database username. You can make your own but changing it after first run does not update value previously stored inside MongoDB automatically.

### MONGO_PASSWORD

MongoDB database password. You can make your own but changing it after first run does not update value previously stored inside MongoDB automatically.

# Startup

The application can be started by running `docker compose up` command in the main project folder. Append ` --build` if you need to rebuild the image after code changes. On Windows systems, you can also execute provided `start.cmd` script file which does the same.

First run of the application may take a while depending on your hardware and network connection (up to 30 minutes) as RAG document embeddings are being generated. This happens in doc_embedding container and the main application will start after it has been completed.

**The main application consists of 3 containers:**

- frontend: at localhost:3000 <-- You will want to navigate there with your web browser
- backend: at localhost:8000
- database (MongoDB): at localhost:27017
