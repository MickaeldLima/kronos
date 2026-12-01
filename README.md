# Kronos — Sistema de Registro de Ponto (REP-A)

Sistema web de controle de ponto eletrônico alternativo (REP-A), desenvolvido
como Trabalho de Conclusão de Curso (TCC) do curso Técnico em Informática
(Centro de Ensino Grau Técnico, 2025). Voltado para pequenas e médias empresas,
com foco em usabilidade, transparência e conformidade legal (CLT e Portaria
MTP nº 671/2021).

## Stack

- **Backend:** Python, Flask, Flask-SQLAlchemy, Flask-Login
- **Banco:** MySQL (hospedado no Railway)
- **Frontend:** HTML5, CSS, JavaScript
- **Design/Prototipação:** Figma
- **Versionamento:** Git/GitHub
- **Gestão:** Trello (Kanban)

## Funcionalidades

- Autenticação de colaborador (matrícula + senha)
- Registro de ponto (entrada/saída)
- Recuperação de senha por e-mail
- Cadastro, edição e busca de colaboradores (admin)
- Geração de relatórios de ponto em PDF
- Logout e controle de sessão

## Screenshots

| Tela de registro de ponto | Tela de login |
|---|---|
| ![Registro de ponto](docs/screenshots/p16_img1.png) | ![Login](docs/screenshots/p17_img1.png) |

| Recuperação de senha | Tela de colaborador |
|---|---|
| ![Recuperar senha](docs/screenshots/p17_img2.png) | ![Colaborador](docs/screenshots/p27_img1.png) |

| Teste de login válido | QR Code de demonstração |
|---|---|
| ![Teste login](docs/screenshots/p33_img1.png) | ![QR Code](docs/screenshots/p42_img1.png) |

## Requisitos não funcionais atendidos

- Usabilidade, desempenho, segurança da informação
- Conformidade com CLT e Portaria MTP nº 671/2021
- Disponibilidade e integridade dos dados

## Problemas técnicos resolvidos

- Fuso horário incorreto no registro de ponto (corrigido via declaração explícita no Python)
- Autenticação frágil (adicionada camada de senha gerada e enviada por e-mail)
- Colaboração em tempo real (migrado para VS Code Live Share)
- Estilização quebrada na modularização (centralizada pasta `static/`)
- Marca d'água no deploy (conversão para Base64)
- Código extenso (modularização por áreas)

## Autores

- **Mickael Gomes de Lima** — [GitHub](https://github.com/MickaeldLima)
- Talita Elen Cavalcanti Martins — [@talitecm](https://github.com/talitecm)
- Maria Auxiliadora Saraiva de Abreu Neta
- Johnvitor Gomes Lopes

**Orientador:** Prof. Stanley de Oliveira Souza
**Coorientador:** Prof. Alisson Araújo de Lima — [@alissonadl](https://github.com/alissonadl)

## Documentação

- [TCC completo (PDF)](docs/tcc-kronos.pdf)

## Como rodar

```bash
pip install -r requirements.txt
python -m flask run --debug
```

---
Projeto acadêmico — Centro de Ensino Grau Técnico, 2025.