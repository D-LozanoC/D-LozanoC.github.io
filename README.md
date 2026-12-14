# David Lozano | QA Engineering Portfolio

[![Live Portfolio](https://img.shields.io/badge/Portfolio-Visit-5B5FEF?style=flat-square)](https://d-lozanoc.github.io/)
[![GitHub](https://img.shields.io/badge/GitHub-D--LozanoC-181717?style=flat-square&logo=github)](https://github.com/D-LozanoC)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/david-lozano-clavijo/)

Personal portfolio focused on **Quality Assurance and Software Testing**. It presents selected academic and bootcamp projects, with an emphasis on test design, functional validation, defect reporting, and UI/API test automation.

**Live website:** [https://d-lozanoc.github.io/](https://d-lozanoc.github.io/)

---

## About

I am a QA Engineer, Technologist in Data Systematization, and Telematics Engineering student. My practical experience includes manual functional testing, requirements analysis, test case design and execution, web and mobile testing, API validation, defect documentation, and test automation.

This portfolio documents the context of each project, the application behavior I evaluated, my contributions, the techniques and tools used, and the available evidence.

## Featured projects

### 1. Urban Scooter — Final QA Engineering Project

**December 2026 · TripleTen · Manual and functional testing**

Quality assurance project for an electric scooter rental service. Customers use a web application to create and track rental requests, while couriers use an Android application to review, accept, and manage orders. Backend APIs support courier and order operations.

**My work**
- Analysed requirements and designed and executed checklists, data-validation scenarios, and test cases.
- Tested the customer-facing web flow, including rental information, order tracking, order states, and cancellation rules.
- Tested the Android courier application, including authentication, order management, push notifications, and connectivity scenarios.
- Validated API operations for courier creation, authentication and deletion, order tracking, and cancellation.
- Documented defects in Jira with reproduction steps and expected versus actual results.

**Test scope**
| Test artefacts | Count |
|---|---:|
| Web checklist items | 45 |
| Data-validation scenarios | 36 |
| Mobile test cases | 19 |
| API validations | 51 |
| **Total** | **151** |

**Defect reports:** 28 documented reports.

The 151 items include checklists, validation scenarios, and test cases; they are not all formal test cases with the same structure.

**Techniques and tools:** equivalence partitioning, boundary value analysis, decision tables, Chrome, Excel, Android Studio, Postman, Chrome DevTools, and Jira.

**Evidence:** [Test cases and defect reports](https://1drv.ms/x/c/abcff008918377e4/IQBW1-NGogwPQJ4s4_uyDeWHARe9RvK12xADL0jyy6Y8z1I?e=7y9GUa)

### 2. Urban Routes — UI Test Automation

**September 2026 · TripleTen · UI automation**

Automated validation of the end-to-end taxi-request flow in a web application, from entering route details to checking the driver information after assignment.

**My work**
- Implemented nine automated test methods using Python and pytest.
- Applied the Page Object Model (POM) through the `UrbanRoutesPage` class to organize locators and page interactions.
- Automated fare selection, phone confirmation, payment-card registration, ride preferences, and taxi-request steps.
- Used explicit waits and assertions to synchronize actions with the interface and verify expected behavior.
- Used the provided `retrieve_phone_code()` helper to obtain the phone confirmation code.

**Techniques and tools:** Python, Selenium WebDriver, pytest, Google Chrome, WebDriverWait, Expected Conditions, Git, and GitHub.

**Repository:** [qa-project-Urban-Routes-es](https://github.com/D-LozanoC/qa-project-Urban-Routes-es)

### 3. Urban Grocers — API Test Automation

**October 2026 · TripleTen · API automation**

Automated tests for the kit-creation API endpoint, focusing on how the `name` parameter handles valid and invalid input.

**My work**
- Designed and implemented nine individual automated tests with Python and pytest.
- Covered empty values, missing parameters, data types, special characters, spaces, and text-length boundaries.
- Applied positive and negative testing, equivalence partitioning, and boundary value analysis.
- Used Requests to send HTTP requests and validated status codes and JSON responses.
- Implemented the test-user and Bearer Token authentication flow.
- Organized configuration, test data, request helpers, and test functions into separate files.

**Techniques and tools:** Python, pytest, Requests, REST API, HTTP, JSON, Bearer Token, Git, and GitHub.

**Repository:** [qa-project-Urban-Grocers-app-es](https://github.com/D-LozanoC/qa-project-Urban-Grocers-app-es)

### 4. Remembo — Personal Knowledge Management System

**November 2024 – July 2026 · Universidad Distrital Francisco José de Caldas · Undergraduate thesis**

QA case study based on a personal knowledge management platform designed to help students organize, review, and retain academic knowledge through active-learning tools such as flashcards, quick assessments, progress tracking, and AI-supported personalization.

**My QA work**
- Analysed system requirements to identify expected behavior and functional conditions.
- Designed and executed manual functional test cases.
- Defined preconditions and test data for repeatable scenarios.
- Documented execution steps and compared actual results against expected results.
- Included test evidence in the project documentation.

Examples of documented test cases: `CP-302`, `CP-303`, `CP-304`, `CP-305`, and `CP-403`.

**QA focus:** requirements validation, manual functional testing, test case design, execution, and documentation.

**Project resources**
- [Undergraduate thesis repository](https://repository.udistrital.edu.co/items/7cfa8e5a-fc25-48ac-8019-9fdcdf2725ee)
- [Project repository](https://github.com/D-LozanoC/remembo)
- [Application prototype](https://remembo-six.vercel.app/)

---

## QA skills and tools

**Testing:** manual functional testing, web testing, mobile testing, API testing, positive and negative testing, test execution, and defect reporting.

**Test design:** requirements analysis, equivalence partitioning, boundary value analysis, decision tables, and checklists.

**Automation:** Python, pytest, Selenium WebDriver, Requests, Page Object Model, explicit waits, and assertions.

**Tools:** Postman, Jira, Android Studio, Chrome DevTools, Excel, Git, and GitHub.

## About this website

This portfolio is a static website built with **HTML, CSS, and vanilla JavaScript** and hosted through **GitHub Pages**. It includes:

- Responsive layout for desktop, tablet, and mobile screens.
- Project selector with dedicated project-detail panels.
- Tabbed sections for project summaries, contributions, technical details, and results.
- Light and dark themes.
- Keyboard navigation for project tabs and reduced-motion support.

No package installation, build process, or framework is required.

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/D-LozanoC/D-LozanoC.github.io.git
   cd D-LozanoC.github.io
   ```
2. Open `index.html` in a web browser.

To publish changes, commit and push them to the `main` branch. GitHub Pages serves the site from the repository root.

## Contact

- **Portfolio:** [d-lozanoc.github.io](https://d-lozanoc.github.io/)
- **GitHub:** [github.com/D-LozanoC](https://github.com/D-LozanoC)
- **LinkedIn:** [linkedin.com/in/david-lozano-clavijo](https://www.linkedin.com/in/david-lozano-clavijo/)

---

# Versión en español

Portafolio personal enfocado en **Quality Assurance y pruebas de software**. Reúne proyectos académicos y de TripleTen en los que he aplicado análisis de requisitos, diseño y ejecución de pruebas, validación funcional web y móvil, pruebas de API, documentación de defectos y automatización.

## Proyectos

- **Urban Scooter:** validación funcional de un servicio de alquiler de scooters eléctricos en su aplicación web para clientes, aplicación Android para repartidores y servicios API. Diseñé y ejecuté 151 elementos de prueba entre checklists, escenarios de validación y casos de prueba, y documenté 28 reportes de errores.
- **Urban Routes:** automatización de nueve pruebas del flujo de solicitud de un taxi con Python, Selenium WebDriver, pytest y Page Object Model.
- **Urban Grocers:** automatización de nueve pruebas API para validar el parámetro `name` del endpoint de creación de kits, utilizando Python, pytest y Requests.
- **Remembo:** caso de estudio de QA de un proyecto de grado. Diseñé y ejecuté pruebas funcionales manuales, validé requisitos y documenté casos con precondiciones, datos, pasos y resultados.

## Tecnologías y herramientas

**Pruebas y diseño:** pruebas funcionales, web, móviles y API; partición de equivalencia; análisis de valores límite; tablas de decisión; checklists y reporte de defectos.

**Automatización:** Python, pytest, Selenium WebDriver, Requests y Page Object Model.

**Herramientas:** Postman, Jira, Android Studio, Chrome DevTools, Excel, Git y GitHub.

## Sitio web

El portafolio está desarrollado como un sitio estático con HTML, CSS y JavaScript, y publicado mediante GitHub Pages. Incluye diseño adaptable, navegación por proyectos, secciones con pestañas y temas claro y oscuro.

Para ejecutarlo localmente, clona el repositorio y abre `index.html` en el navegador. No requiere instalar dependencias ni ejecutar un proceso de compilación.

**Portafolio:** [https://d-lozanoc.github.io/](https://d-lozanoc.github.io/)
