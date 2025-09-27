# Plano de Testes – API ServeRest (Individual)

Este repositório contém o **plano de testes individual da API ServeRest**, desenvolvido como parte das atividades da disciplina 
O trabalho evoluiu em duas etapas:

1. **Challenge anterior** → testes planejados e executados no **Postman**.  
2. **Evolução pré-Challenge** → aplicação do feedback recebido e incremento do uso do **Robot Framework** para automação de testes.

---

## 📂 Estrutura do Repositório

```
serveRest-plano-testes/
│
├── Documentos/
│   ├── Plano_de_Testes_Revisado.docx   # plano revisado (Word, editável)
│   ├── Plano_de_Testes_Revisado.pdf    # plano revisado (PDF, leitura rápida)
│   ├── MELHORIAS_PLANOTESTES.md        # documento explicando mudanças aplicadas
├
│  
│
└── README.md                           # este arquivo
```

---

## 📌 Feedback recebido

- Plano consistente e bugs bem registrados.  
- Necessário reforçar **testes de borda**.  
- Detalhar **mensagens de erro** em cenários negativos.  
- Ampliar **cenários de carrinhos**.  

---

## 🔧 Melhorias aplicadas

As melhorias estão descritas em detalhes no arquivo [`melhorias/MELHORIAS_PLANOTESTES.md`](melhorias/MELHORIAS_PLANOTESTES.md), mas os principais pontos foram:

- Inclusão de cenários de **borda** (nome muito longo, payload vazio, produto com quantidade negativa).  
- Registro das **mensagens de erro esperadas** (ex.: `"Email já cadastrado"`, `"Usuário não encontrado"`).  
- Ampliação de **cenários de carrinhos** (criar válido, inválido, excluir válido, inexistente, sem token).  
- Repriorização dos testes (P0, P1, P2).  
- Planejamento do incremento com **Robot Framework** (RequestsLibrary, keywords reutilizáveis, relatórios HTML/JUnit).  

---

## 🤖 Abordagem de Automação

- **Ferramenta anterior:** Postman (mantido como histórico).  
- **Nova ferramenta:** Robot Framework.  
- **Biblioteca utilizada:** RequestsLibrary.  
- **Estrutura planejada:**
  ```
  suites/usuarios/
  suites/produtos/
  suites/carrinhos/
  resources/keywords.robot
  variables/variables.robot
  ```
- **Execução:**  
  ```bash
  robot -d results suites/
  ```
- **Relatórios:** HTML e JUnit (para futura integração com Jira/QAlity).

---

## 📅 Autor

- **Lázaro Felipe Bezerra dos Santos**  
- **Universidade Federal Rural do Semi-Árido (UFERSA)**  
