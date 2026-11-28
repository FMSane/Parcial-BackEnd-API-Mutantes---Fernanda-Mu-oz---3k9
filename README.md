# Mutant DNA Detector — REST API (Backend)

RESTful API built with **Java 17** and **Spring Boot** that analyzes DNA sequences sent to the `/mutant` endpoint to determine whether they belong to a mutant.

- **Interactive Frontend Client:** [mutantes-front](https://github.com/FMSane/mutantes-front)
- **Live Backend Service:** [https://parcial-backend-api-mutantes-fernanda.onrender.com](https://parcial-backend-api-mutantes-fernanda.onrender.com/)

## Problem Overview

The DNA sequence is received as a `String[]` array representing an $N \times N$ matrix containing only the nitrogenous bases `"A"`, `"C"`, `"T"`, and `"G"`. A DNA sample is classified as **mutant** if **more than one sequence of four consecutive identical characters** is detected horizontally, vertically, or diagonally.

![DNA Matrix Example](https://github.com/user-attachments/assets/12ddcc6c-0965-48ae-97e3-ef7299a85c58)

## Architecture

The system follows a client-server architecture where clients interact with the API via JSON payloads over HTTP. Analyzed DNA sequences are persisted in a relational database to avoid duplicate checks and compute aggregated statistics. To scale horizontally under high read traffic, **Redis** can be introduced as an in-memory key-value cache to serve repeated DNA queries with minimal latency.

## Running the Project Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/FMSane/Parcial-BackEnd-API-Mutantes---Fernanda-Mu-oz---3k9.git](https://github.com/FMSane/Parcial-BackEnd-API-Mutantes---Fernanda-Mu-oz---3k9.git)
   cd Parcial-BackEnd-API-Mutantes---Fernanda-Mu-oz---3k9

2. **Build the project and run tests:**
    ```bash
    ./gradlew build

3. **Start the Spring Boot server:**
    ```bash
    ./gradlew bootRun

## API Endpoints
`POST /mutant`
Analyzes a DNA matrix and returns whether it belongs to a mutant.
Request Body:
    ```JSON
    {
        "ATGCGA",
        "ATGTCA",
        "TCTAGA",
        "ATCTAA",
        "CCATTA",
        "TCTCTT"
      ]
    }
    ```

Responses:
- `200 OK` — Mutant DNA detected:
    ```JSON
    true

- `403 Forbidden` — Human DNA (not a mutant):
    ```JSON
    {
      "error": "Not a mutant"
    }
    
- `403 Forbidden` — Malformed matrix or invalid characters:
    ```JSON
    {
      "error": "invalid dna format"
    }
    
`GET /stats`
Returns consolidated verification statistics from the database and calculates the mutant-to-human ratio (`count_mutant_dna / count_human_dna`, defaulting to `count_mutant_dna` when human count is `0`).

- Response (200 OK):
    ```JSON
    {
      "count_mutant_dna": 40,
      "count_human_dna": 100,
      "ratio": 0.4
    }
