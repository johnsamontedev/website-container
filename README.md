# Website Container

A simple Flask web application containerized with Docker.

## Overview

This project serves a lightweight website using Flask and can be easily deployed using Docker.

## Tech Stack

- **Python 3.11** - Runtime environment
- **Flask** - Web framework
- **Docker** - Containerization

## Project Structure

```
website-container/
├── app.py              # Flask application entry point
├── dockerfile          # Docker configuration
├── requirements.txt    # Python dependencies
├── static/
│   └── css/
│       └── style.css   # Stylesheet
└── templates/
    └── index.html      # Main HTML template
```

## Getting Started

### Prerequisites

- Python 3.11+
- Docker (optional, for containerized deployment)

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/johnsamontedev/website-container.git
   cd website-container
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the application:
   ```bash
   flask run
   ```

4. Open your browser and navigate to `http://localhost:5000`

### Docker Deployment

1. Build the Docker image:
   ```bash
   docker build -t website-container .
   ```

2. Run the container:
   ```bash
   docker run -p 5000:5000 website-container
   ```

3. Access the website at `http://localhost:5000`

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**John Samonte** - [johnsamonte.com](https://johnsamonte.com)
