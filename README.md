# Address Management Frontend

### Interface Web para Gerenciamento de Endereços

**JavaScript | HTML5 | CSS3 | REST API | Fetch API | Systems Integration**

[English](#english) | [Português](#português) | [API Integration](#api-integration)

---

## English

### About the Project

This web application was developed as the frontend component of the final Java Backend Development project at SENAI.

The application integrates two different APIs to simplify address registration and management.

Users can retrieve Brazilian address information through the public ViaCEP API and store the retrieved data through a Spring Boot REST API connected to a MySQL database.

The project demonstrates practical knowledge of web development, REST API consumption, asynchronous JavaScript, JSON data processing and systems integration.

### Main Features

- Brazilian postal code (CEP) lookup
- Automatic address form completion
- Integration with the public ViaCEP API
- Integration with a Spring Boot REST API
- Address registration
- Dynamic listing of saved addresses
- Address deletion with confirmation
- Basic input validation
- Dynamic HTML rendering
- Asynchronous HTTP requests

### Technologies

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | User interface styling |
| JavaScript | Application logic |
| Fetch API | Asynchronous HTTP requests |
| JSON | Data exchange |
| ViaCEP | External address lookup |
| Spring Boot REST API | Backend integration |
| MySQL | Data persistence through the backend |

### Backend Repository

[Address Management Backend API](https://github.com/Rodrigo-TL/Projeto_Final_JAVA_Back-End)

---

## Português

> 🎓 **Final Course Project | Projeto Final de Curso**
>
> **SENAI Brasília — 2026**
>
> Java Backend Developer | Desenvolvedor Java Backend
>
> 200 hours | 200 horas
>
> Frontend component of the final course project, developed to demonstrate practical skills in REST API integration, asynchronous JavaScript and client-server communication.
>
> Componente frontend do projeto final de curso, desenvolvido para demonstrar competências práticas em integração de APIs REST, programação assíncrona com JavaScript e comunicação cliente-servidor.

### Sobre o Projeto

Esta aplicação web foi desenvolvida como componente frontend do projeto final do curso de Desenvolvedor Java Backend do SENAI.

A aplicação integra duas APIs distintas para simplificar o cadastro e o gerenciamento de endereços.

O usuário pode consultar informações de endereços brasileiros por meio da API pública ViaCEP e armazenar os dados obtidos utilizando uma API REST desenvolvida com Spring Boot e integrada a um banco de dados MySQL.

O projeto demonstra conhecimentos práticos em desenvolvimento web, consumo de APIs REST, programação assíncrona com JavaScript, processamento de dados JSON e integração de sistemas.

### Principais Funcionalidades

- Consulta de endereços por CEP
- Preenchimento automático de formulários
- Integração com a API pública ViaCEP
- Integração com API REST desenvolvida em Spring Boot
- Cadastro de endereços
- Listagem dinâmica de endereços cadastrados
- Exclusão de registros mediante confirmação
- Validação básica de entrada de dados
- Manipulação dinâmica de elementos HTML
- Requisições HTTP assíncronas

### Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura da página web |
| CSS3 | Estilização da interface |
| JavaScript | Lógica da aplicação |
| Fetch API | Requisições HTTP assíncronas |
| JSON | Intercâmbio de dados |
| ViaCEP | Consulta externa de endereços |
| Spring Boot REST API | Integração com o backend |
| MySQL | Persistência de dados por meio do backend |

### Repositório Backend

[API de Gerenciamento de Endereços](https://github.com/Rodrigo-TL/Projeto_Final_JAVA_Back-End)

---

## Application Architecture | Arquitetura da Aplicação

```mermaid
flowchart TD
    A[User / Usuário] --> B[Web Interface]
    B --> C[JavaScript - Fetch API]
    C --> D[ViaCEP API]
    D --> C
    C --> E[Spring Boot REST API]
    E --> F[Spring Data JPA]
    F --> G[(MySQL)]
```

### Data Flow | Fluxo de Dados

| Step | English | Português |
|---|---|---|
| 1 | User enters a postal code | Usuário informa o CEP |
| 2 | JavaScript requests address information | JavaScript solicita os dados do endereço |
| 3 | ViaCEP returns JSON data | ViaCEP retorna os dados em JSON |
| 4 | The form is automatically populated | O formulário é preenchido automaticamente |
| 5 | The user confirms the registration | O usuário confirma o cadastro |
| 6 | The frontend sends data to the backend | O frontend envia os dados ao backend |
| 7 | The backend stores data in MySQL | O backend armazena os dados no MySQL |
| 8 | The address table is refreshed | A tabela de endereços é atualizada |

---

## Project Structure | Estrutura do Projeto

| File | English | Português |
|---|---|---|
| `index.html` | Web interface and CSS styling | Interface web e estilização CSS |
| `app.js` | Application logic and API integration | Lógica da aplicação e integração com APIs |
| `README.md` | Project documentation | Documentação do projeto |

---

## API Integration

### External API | API Externa

**ViaCEP**

The application retrieves address information using the Brazilian postal code.

A aplicação recupera informações de endereço utilizando o CEP brasileiro.

```http
GET https://viacep.com.br/ws/{cep}/json/
```

### Example Request | Exemplo de Requisição

```http
GET https://viacep.com.br/ws/01001000/json/
```

### Example Response | Exemplo de Resposta

Selected fields returned by the API.

Campos selecionados da resposta da API.

```json
{
  "cep": "01001-000",
  "logradouro": "Praça da Sé",
  "bairro": "Sé",
  "localidade": "São Paulo",
  "uf": "SP"
}
```

[ViaCEP Official Documentation](https://viacep.com.br/)

---

### Backend REST API

The frontend communicates with a Spring Boot REST API running locally.

O frontend comunica-se com uma API REST Spring Boot executada localmente.

**Base URL**

```text
http://localhost:8080/api/enderecos
```

### HTTP Methods Used by the Frontend

| Method | Endpoint | English | Português |
|---|---|---|---|
| GET | `/api/enderecos` | List addresses | Listar endereços |
| POST | `/api/enderecos` | Register address | Cadastrar endereço |
| DELETE | `/api/enderecos/{id}` | Delete address | Excluir endereço |

### Example JSON Payload

```json
{
  "cep": "01001000",
  "logradouro": "Praça da Sé",
  "bairro": "Sé",
  "localidade": "São Paulo",
  "uf": "SP"
}
```

---

## Getting Started | Como Executar o Projeto

### Prerequisites | Pré-requisitos

- Web browser / Navegador web
- Git
- Internet connection / Conexão com a internet
- Spring Boot backend
- MySQL database / Banco de dados MySQL

### 1. Clone the Repository | Clonar o Repositório

```bash
git clone https://github.com/Rodrigo-TL/Projeto_Final_JAVA-Front-End.git
```

```bash
cd Projeto_Final_JAVA-Front-End
```

### 2. Start the Backend | Iniciar o Backend

Follow the instructions in the backend repository.

Siga as instruções disponíveis no repositório backend.

[Backend Setup and Documentation](https://github.com/Rodrigo-TL/Projeto_Final_JAVA_Back-End)

Make sure the backend is running on port `8080`.

Certifique-se de que o backend esteja em execução na porta `8080`.

### 3. Run the Frontend | Executar o Frontend

Open the following file in your browser.

Abra o seguinte arquivo no navegador.

```text
index.html
```

Alternatively, use the Live Server extension in Visual Studio Code.

Como alternativa, utilize a extensão Live Server no Visual Studio Code.

### 4. Test the Application | Testar a Aplicação

**English**

1. Enter the postal code `01001000`.
2. Move the cursor outside the postal code field.
3. Wait for the address information to load.
4. Click the "Salvar no Banco" button.
5. Verify that the address appears in the table.
6. Test the deletion functionality using a test record.

**Português**

1. Informe o CEP `01001000`.
2. Clique fora do campo de CEP.
3. Aguarde o preenchimento automático do endereço.
4. Clique no botão "Salvar no Banco".
5. Verifique se o endereço aparece na tabela.
6. Teste a funcionalidade de exclusão utilizando um registro de teste.

---

## Technical Skills | Competências Técnicas

- REST API Integration
- Asynchronous JavaScript
- HTTP Requests
- JSON Data Processing
- DOM Manipulation
- External API Consumption
- Client-Server Communication
- Data Persistence Integration
- Frontend and Backend Integration

---

## Roadmap | Melhorias Futuras

### Completed | Implementado

- [x] HTML5 user interface
- [x] CSS styling
- [x] JavaScript application logic
- [x] ViaCEP API integration
- [x] Automatic form completion
- [x] Spring Boot API integration
- [x] Address registration
- [x] Address listing
- [x] Address deletion
- [x] Bilingual documentation

### Planned Improvements | Melhorias Planejadas

- [ ] Address update functionality using PUT
- [ ] Improved postal code validation
- [ ] HTTP response status validation
- [ ] Improved error handling
- [ ] Loading indicators
- [ ] Responsive web design
- [ ] Search and filtering
- [ ] Pagination
- [ ] Automated frontend testing
- [ ] Accessibility improvements
- [ ] User interface modernization

---

## Author | Autor

**Rodrigo Leandro**

Systems Analysis and Development | Software Engineering Student

IT Project Management | Business Process Management | Systems Integration | Java Backend Development

Brasília, Brazil

[LinkedIn](https://www.linkedin.com/in/rodrigo-leandro021/)

[GitHub](https://github.com/Rodrigo-TL)
