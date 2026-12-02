# RetinAI – Diabetic Retinopathy Detection System

A web application where doctors upload retinal fundus images and get an AI prediction of diabetic retinopathy (DR) and its severity, saved as a patient report they can search and download as a PDF.

The deep learning model runs as a separate service: [flask-api](https://github.com/OmerKilic0/flask-api).

## Features

- Sign up, log in and edit your profile
- Create a report for a patient, upload one or more retinal images, and get:
  - a DR / No DR result with a confidence score
  - a severity level: No DR, Mild, Moderate, Severe or Proliferative DR
  - the probability for each of the five classes
- Browse past reports and filter them by patient name and date range
- Download a report as a PDF
- Admin pages for managing users and reports

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.4, Spring Security, Spring Data JPA |
| Views | JSP and Thymeleaf, Bootstrap |
| Database | H2 (file-based, stored in `./data/drds`) |
| PDF | iText, Apache PDFBox |
| AI model | Keras CNN served by [flask-api](https://github.com/OmerKilic0/flask-api) |

## How it works

1. The doctor submits the patient's details and retinal images on the detection page.
2. The images are saved to the database and sent to the model API's `/predict` endpoint.
3. The prediction is stored with the report, and the doctor is redirected to the report page.

The model API address is set in `ReportController` (`https://flask-api-keras.onrender.com/predict`). To use your own model server, change that URL.

## Getting started

### Prerequisites

- JDK 17
- A running instance of the [model API](https://github.com/OmerKilic0/flask-api)

### Run locally

```bash
./mvnw spring-boot:run
```

Then open `http://localhost:8080`. Sample users are loaded from `src/main/resources/data.sql`.

### Run with Docker

```bash
docker build -t retinai .
docker run -p 8080:8080 retinai
```

## Main pages

| Path | Description |
| --- | --- |
| `/login`, `/signup` | Authentication |
| `/detection` | Upload images and create a report |
| `/reports` | Report list with search filters |
| `/reports/{id}` | Report details |
| `/profile` | Edit your profile |
| `/admin/manage-users`, `/admin/manage-reports` | Admin pages |

## Project structure

```
src/main/java/com/grad/drds/
├── controller/   # Auth, detection, report, user and admin controllers
├── entity/       # User_, ReportRequest, ReportRequestImage
├── repository/   # JPA repositories
├── security/     # Spring Security configuration
└── service/      # Users, reports and file storage
src/main/resources/
├── META-INF/resources/WEB-INF/jsp/   # JSP views
├── static/assets/                    # CSS, JS and vendor libraries
└── data.sql                          # Sample data
```
