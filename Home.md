# Atheja - Web Search Engine Backend

Atheja is a scalable, modular backend framework designed for building web search engines. This Wiki serves as a comprehensive guide to its API endpoints, custom PHP functions, and development resources.

## Overview
Atheja provides a robust foundation for search engine backends, featuring:
- RESTful API for search and management
- Custom PHP utilities for common operations
- Modular architecture for extensibility
- Documentation for developers and maintainers

## API Endpoints

### Search Engine Endpoint
- **`/api/find`**  
  **Method:** `GET`  
  **Description:** Perform a search query  
  **Example:**  
  ```http
  GET /api/find?q=Lantern&type=general
  ```

### Admin Endpoints
- **`/api/`**  
  **Method:** `GET`  
  **Description:** Check system health and metrics

## Other Resources
- [Setup Guide](https://github.com/pisekpiskovec/atheja/wiki/Setup)
- [Contribution Guidelines](https://github.com/pisekpiskovec/atheja/wiki/Contributing)
- [Roadmap](https://github.com/pisekpiskovec/atheja/projects)