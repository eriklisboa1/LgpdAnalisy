# 🛡️ Legal-BERT LGPD API

Este projeto integra um modelo de **Reconhecimento de Entidades Nomeadas (NER)** treinado para a **LGPD** utilizando **Hugging Face Transformers** com **FastAPI em Python**, e um cliente em **Java Spring Boot** que consome o serviço.  

A finalidade é detectar automaticamente **dados pessoais e sensíveis** (nome, CPF, e-mail, endereço, CEP, telefone, datas, etc.) em textos, facilitando auditorias, anonimização e conformidade com a Lei Geral de Proteção de Dados.

---

## 📂 Estrutura do Projeto

```

/
├── app.py                # Servidor FastAPI em Python (modelo Hugging Face)
├── legal-bert-lgpd/      # Pasta com o modelo clonado do Hugging Face
├── Demo-Huggin/          # Projeto Spring Boot em Java
│   └── src/main/java/... # Controller que consome a API Python
├── postman_collection/   # Pasta contendo a Collection do Postman para testes
└── README.md             # Documentação

````

---

## 🚀 Como rodar o servidor em Python (FastAPI)

### 1. Clonar o modelo Hugging Face
```bash
git clone https://huggingface.co/celiudos/legal-bert-lgpd
````

### 2. Instalar dependências

Crie um ambiente virtual (opcional) e instale os pacotes necessários:

```bash
pip install fastapi uvicorn[standard] torch transformers
```

### 3. Rodar o servidor

Execute o comando abaixo para iniciar a API local:

```bash
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

Se tudo estiver correto, a API estará disponível em:

* Swagger Docs: [http://localhost:8000/docs](http://localhost:8000/docs)
* Endpoint principal: `POST http://localhost:8000/analyze`

---

## 📡 API Python (FastAPI)

### Endpoint

```http
POST /analyze
```

### Exemplo de requisição

```json
{
  "text": "João Pedro, CPF 123.456.789-00, email joao@email.com, residente em São Paulo."
}
```

### Exemplo de resposta

```json
{
  "text": "João Pedro, CPF 123.456.789-00, email joao@email.com, residente em São Paulo.",
  "entities": [
    {
      "entity_group": "NOME",
      "score": 0.98,
      "word": "João Pedro",
      "start": 0,
      "end": 10
    },
    {
      "entity_group": "CPF",
      "score": 0.99,
      "word": "123.456.789-00",
      "start": 12,
      "end": 26
    },
    {
      "entity_group": "EMAIL",
      "score": 0.97,
      "word": "joao@email.com",
      "start": 34,
      "end": 48
    },
    {
      "entity_group": "ENDERECO",
      "score": 0.96,
      "word": "São Paulo",
      "start": 62,
      "end": 71
    }
  ]
}
```

---

## ☕ Como rodar o cliente em Java (Spring Boot)

O projeto **Spring Boot** funciona como cliente que chama a API Python.

### Dependências principais (`pom.xml`)

* `spring-boot-starter-web`
* `spring-boot-starter-json`

### Controller principal

```java
@RestController
@RequestMapping("/ner")
public class LegalBertLgpdController {

    private static final String LOCAL_API_URL = "http://localhost:8000/analyze";
    private final RestTemplate restTemplate = new RestTemplate();

    @PostMapping("/legal-bert-lgpd")
    public ResponseEntity<String> analyzeText(@RequestBody Map<String, String> body) {
        try {
            String inputText = body.get("text");

            HttpHeaders headers = new HttpHeaders();
            headers.setContentType(MediaType.APPLICATION_JSON);
            headers.setAccept(Collections.singletonList(MediaType.APPLICATION_JSON));

            String payload = "{ \"text\": \"" + inputText + "\" }";
            HttpEntity<String> entity = new HttpEntity<>(payload, headers);

            ResponseEntity<String> response = restTemplate.exchange(
                    LOCAL_API_URL,
                    HttpMethod.POST,
                    entity,
                    String.class
            );

            return ResponseEntity.ok(response.getBody());

        } catch (Exception e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body("Erro ao consultar API local: " + e.getMessage());
        }
    }
}
```

### Executando

```bash
./mvnw spring-boot:run
```

Endpoint disponível em:

```http
POST http://localhost:8080/ner/legal-bert-lgpd
```

---

## 🧪 Testes com Postman

* A pasta `postman_collection/` contém a Collection pronta para importar no Postman.
* Você pode enviar exemplos como:

```json
{
  "text": "Carlos Silva, telefone (11) 98888-7766, residente em Rua das Palmeiras, Salvador - BA."
}
```

---

## 🎯 Finalidade

Este projeto serve para:

* **Detecção de dados pessoais (LGPD)** em textos.
* **Anonimização automática** (ex.: substituir CPF e nomes por `***`).
* **Compliance e auditoria** em documentos jurídicos.
* **Extração de entidades estruturadas** para bancos de dados.

---

## 📌 Tecnologias

* [Python 3.9+](https://www.python.org/)
* [FastAPI](https://fastapi.tiangolo.com/)
* [Transformers (Hugging Face)](https://huggingface.co/transformers/)
* [Torch](https://pytorch.org/)
* [Java 17+](https://www.oracle.com/java/)
* [Spring Boot](https://spring.io/projects/spring-boot)
* [Postman](https://www.postman.com/)

---

## 📜 Licença

Este projeto é para fins de estudo e demonstração, respeitando a LGPD e boas práticas de privacidade de dados.

```

---

👉 Quer que eu adicione também um **diagrama em Mermaid** mostrando o fluxo `Usuário → Spring Boot → FastAPI → Modelo LGPD` dentro desse README?
```
