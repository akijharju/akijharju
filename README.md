# Hi, I'm Aki 👋

**[See my portfolio: akijharju.github.io](https://akijharju.github.io)**

I'm a data and AI engineering student at Kajaani University of Applied Sciences (KAMK), based in the Tampere region, Finland. I bring 10+ years of professional experience in education.

I'm now moving into data engineering and applied AI. I build Python applications that use machine learning and language models, connect them to other systems through APIs, and take them all the way to deployment. I care about clear documentation and solutions that other people can actually maintain.

## What I work with

- **AI and machine learning:** PyTorch, scikit-learn, computer vision (YOLO11, RT-DETR, EfficientNet, MobileNetV3), RAG and semantic search, bge-m3, ChromaDB, local LLMs with Ollama, ONNX
- **Data engineering:** Python (pandas, NumPy), SQL, DuckDB, PostgreSQL, MariaDB, dbt, Bronze/Silver/Gold data modelling
- **Backend and web:** FastAPI, REST APIs, React, TypeScript, Node.js, Express, JWT authentication
- **Infrastructure:** Docker, Docker Compose, Nginx, Azure, Terraform, Linux, Proxmox, CSC HPC (Slurm)
- **Ways of working:** Git (branches, merge requests, code review), CI/CD, pytest, Playwright, Scrum, AI agents in development (Claude Code)
- **Visualisation:** Power BI (DAX), Evidence, Streamlit, NiceGUI

## Selected projects

### 🌼 [FlowerModel](https://akijharju.github.io/projects/flowermodel.html) · [live demo](https://akijharju.github.io/flowermodel/)
A flower classifier that keeps learning from user feedback. Three containerised services on Azure communicate only through Blob and Queue Storage, and a background worker fine-tunes new models and deploys them only if they pass a validation gate based on validation loss. The demo runs the model in the browser with ONNX Runtime Web.
`PyTorch` `FastAPI` `Streamlit` `Azure` `Terraform` `Docker` `ONNX`

### 📄 Jankko Microservices: RAG-based document search *(team project, code not public)*
A microservice portal with five FastAPI services, an nginx gateway and a React user interface, built by a five-person Scrum team. My part was the RAG pipeline for document search: PDF text extraction page by page, chunking, bge-m3 embeddings in ChromaDB and semantic search, plus a feature in which a local language model evaluates supporting source passages with citations. I also wrote unit and integration tests (70% coverage gate in CI) and measured search accuracy with my own test dataset.
`Python` `FastAPI` `RAG` `bge-m3` `ChromaDB` `Ollama` `PostgreSQL` `React` `GitLab CI`

### 🚆 [Train Punctuality Monitor](https://github.com/akijharju/data-alustat) · [live demo](https://akijharju.github.io/data-alustat/)
A data platform that analyses the punctuality of trains departing from Tampere using open data from the Digitraffic API. Python ingestors load raw JSON into DuckDB, dbt builds Bronze, Silver and Gold layers with tests and documentation, and Evidence dashboards show delays and reliability trends by route.
`Python` `DuckDB` `dbt` `Evidence` `Docker` `uv`

### 🕳️ [Manhole Cover Detection](https://akijharju.github.io/projects/manhole-covers.html) *(team project)*
Computer vision for recognising manhole covers and assessing their maintenance needs from about 10,000 images. I focused on image annotation, the data pipeline, and training and evaluating the YOLO11 and RT-DETR models. On the test set, YOLO11m reached mAP50-95 0.75, precision 0.97 and recall 0.94.
`Python` `YOLO11` `RT-DETR` `DuckDB` `dbt` `FiftyOne`

### 📋 [JobTrack](https://github.com/akijharju/JobTrack) · [live demo](https://akijharju.github.io/JobTrack/)
A full-stack app for tracking job applications, built on my own from start to finish. Users can save job postings, follow application status and import postings from JSON with a preview step. Includes user-specific data, JWT authentication with hashed passwords, integration tests and a containerised setup.
`React` `Node.js` `Express` `MariaDB` `Docker Compose` `Nginx`

### 📊 [Power BI Reporting](https://github.com/akijharju/powerbi)
Power BI coursework covering a business report, DAX measures with time intelligence and calculation groups (month-over-month change, rolling averages) and a dataflow built on Euribor interest rate data.
`Power BI` `DAX` `Power Query`

### 🛒 UWB Shopping Cart Analytics *(team project, code not public)*
Analysis of over 30 million rows of indoor positioning data from shopping carts. I helped build the cleaning and filtering rules and moved the data from MariaDB to DuckDB for faster analysis. Worked in a Scrum team and acted as Product Owner in one sprint.
`Python` `DuckDB` `SQL` `Scrum`

## Currently

- Studying data and AI engineering at KAMK (From Data to AI)
- Looking for an internship or junior role as a data or AI engineer in the Tampere region
