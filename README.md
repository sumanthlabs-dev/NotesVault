# NotesVault — Open Source Academic Resource Platform

**Built by a student, for students.**

An open-source academic resource platform designed to make university education more accessible, organized, and efficient.

**Live Platform:** [https://notesvault.jo3.org/](https://notesvault.jo3.org/)

---

## About NotesVault

NotesVault is a full-stack educational web application that centralizes academic notes, presentations, question banks, solved problems, and announcements into a unified learning platform.

The project originated from a real problem experienced by university students: fragmented academic resources, difficulty finding reliable study materials, and inefficient exam preparation.

Rather than relying on scattered documents and messaging groups, NotesVault provides a structured and accessible environment where students can discover relevant academic resources.

NotesVault is deployed on Amazon Web Services (AWS) and is actively maintained with a focus on scalability, accessibility, and continuous improvement.

## Real-World Impact

NotesVault has been used by university students for academic preparation and resource discovery.

| Metric | Recorded Performance |
|---|---:|
| Active users | 276 |
| User engagement rate | 66% |
| Student satisfaction rating | 4.58/5 |
| Student feedback responses | 31 |

These figures represent historical platform analytics and student feedback, not current live statistics.

## Features

### Academic Resource Management

- Semester-wise and subject-wise organization
- Structured unit-wise academic notes
- Topic-wise explanations with definitions and examples
- Problem banks with solved questions
- PDF and PowerPoint resource access
- Previous question papers and question banks
- Centralized academic announcements

### Administration

- Dedicated administrative dashboard
- Create, update, and delete academic content
- Upload and manage educational resources
- Manage academic announcements
- Centralized MySQL database

### User Experience

- Responsive mobile and desktop interface
- Structured academic navigation
- Interactive 3D background
- Accessible and student-focused design
- Support for a range of devices

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Template Engine | Jinja2 |
| Production Database | MySQL |
| Cloud Infrastructure | Amazon Web Services (AWS) |
| Version Control | Git and GitHub |
| AI Research | RAG, FAISS, Sentence Transformers |
| Software License | MIT |

## System Architecture

    Students / Administrators
              |
              v
    notesvault.jo3.org
              |
              v
       AWS Infrastructure
              |
              v
       Flask Application
          /         \
         v           v
    MySQL Database   Academic Resources

The application uses Flask to manage routing, application logic, and communication between the user interface and database.

NotesVault was originally developed using SQLite and has since migrated to MySQL to support centralized database management and future scalability.

The application has also transitioned from its initial hosting environment to AWS cloud infrastructure.

## AI-Powered Learning — Experimental

NotesVault includes an experimental Retrieval-Augmented Generation (RAG) research pipeline intended to support intelligent academic assistance.

The pipeline explores retrieving relevant information from existing academic resources and using that information to support context-aware AI responses.

### Experimental Pipeline

    Academic Resources
            |
            v
    Content Extraction
            |
            v
    Document Chunking
            |
            v
    Semantic Embeddings
            |
            v
    FAISS Vector Index
            |
            v
    Context Retrieval
            |
            v
    AI-Generated Responses

### Technologies

- Retrieval-Augmented Generation (RAG)
- FAISS vector indexing
- Sentence Transformers
- BAAI/bge-small-en-v1.5 embedding model
- Semantic information retrieval

The experimental indexing pipeline has previously processed approximately 1,813 document chunks.

**Development Status:** The RAG pipeline is experimental and has not yet been integrated into the live production platform.

## Repository Structure

    NotesVault/
    |
    |-- rag/                 # Experimental RAG pipeline
    |-- static/
    |   |-- images/          # Static image assets
    |-- templates/           # HTML and Jinja2 templates
    |-- uploads/             # Academic resources
    |-- app.py               # Flask application
    |-- requirements.txt     # Python dependencies
    |-- Procfile             # Deployment configuration
    |-- .gitignore           # Git exclusion rules
    |-- LICENSE              # MIT License
    |-- README.md            # Project documentation

Production credentials, private database backups, and sensitive configuration files are excluded from the current repository structure.

## Getting Started

### Prerequisites

- Python 3
- MySQL Server
- Git
- pip

### Clone the Repository

    git clone https://github.com/sumanthlabs-dev/NotesVault.git
    cd NotesVault

### Create a Virtual Environment

    python -m venv venv

Windows:

    venv\Scripts\activate

Linux/macOS:

    source venv/bin/activate

### Install Dependencies

    pip install -r requirements.txt

### Database Configuration

NotesVault uses MySQL for its production database.

Local development requires a compatible database schema and database connection configuration.

A sanitized database configuration template, sample database schema, and complete local deployment instructions are planned for future releases.

Once the required configuration is available, the Flask application can be started using:

    python app.py

## Project Evolution

| Milestone | Status |
|---|---|
| Initial Flask application | Completed |
| Academic resource management | Completed |
| Administrative dashboard | Completed |
| Initial public deployment | Completed |
| Student adoption and feedback | Completed |
| SQLite to MySQL migration | Completed |
| AWS cloud deployment | Completed |
| Live domain integration | Completed |
| Experimental RAG pipeline | Developed |
| MIT open-source licensing | Completed |
| Production AI integration | Planned |

## Development Roadmap

- [x] Core academic resource platform
- [x] Responsive web interface
- [x] Administrative content management
- [x] MySQL database migration
- [x] AWS cloud deployment
- [x] Live domain integration
- [x] Experimental RAG indexing pipeline
- [x] Open-source licensing
- [ ] Public database schema and configuration templates
- [ ] Production-ready AI academic assistant
- [ ] Semantic search across academic resources
- [ ] Expansion to additional academic departments
- [ ] Student contribution and collaboration system
- [ ] Improved accessibility
- [ ] Automated testing
- [ ] CI/CD integration
- [ ] API documentation
- [ ] Performance and security optimization

## Contributing

Contributions are welcome from developers, students, educators, and open-source enthusiasts.

Potential contribution areas include:

- Backend development
- Frontend and user experience
- Database optimization
- Artificial intelligence and semantic search
- Cloud infrastructure
- Accessibility
- Documentation
- Automated testing
- Security improvements

### Contribution Workflow

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Commit your changes with a descriptive message.
5. Submit a pull request.

For major architectural changes or new features, please open an issue to discuss the proposed implementation.

## Long-Term Vision

NotesVault aims to evolve beyond a traditional notes repository into a collaborative, AI-powered academic ecosystem.

The long-term vision is to create an accessible educational platform where students can discover, contribute, share, and interact with academic resources through modern software and artificial intelligence.

The project is driven by the belief that access to organized educational resources should not be limited by financial circumstances or technical barriers.

## Maintainer

**Sumanth M**

Creator, developer, and primary maintainer of NotesVault.

Computer Science and Information Technology undergraduate with interests in artificial intelligence, software engineering, embedded systems, robotics, and cloud computing.

- GitHub: [@sumanthlabs-dev](https://github.com/sumanthlabs-dev)
- Live Platform: [notesvault.jo3.org](https://notesvault.jo3.org/)

## License

The software source code of NotesVault is licensed under the MIT License.

See the [LICENSE](LICENSE) file for more information.

Third-party educational materials, presentations, documents, and uploaded academic resources remain subject to their respective copyright and licensing terms.

## Support the Project

If you find NotesVault useful or believe in its vision, consider supporting the project by starring the repository, reporting issues, suggesting improvements, or contributing to its development.

---

**NotesVault — Making education more accessible through technology and open-source collaboration.**
