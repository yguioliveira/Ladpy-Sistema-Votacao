# Ladpy · Simulador de votação

Projeto Integrador I de Engenharia de Software da **PUC-Campinas**, concluído no primeiro semestre de 2026. O Ladpy é uma aplicação de terminal em **Python e MySQL** que simula uma eleição, do cadastro dos eleitores à apuração.

## Como a votação funciona

- **Gerenciamento.** Cadastra, consulta, edita e remove eleitores. A lista de candidatos vem do banco.
- **Abertura e votação.** Um mesário abre a urna e emite a zerézima. O sistema valida a identificação do eleitor, registra votos em candidatos ou votos nulos e gera um protocolo.
- **Encerramento e apuração.** Depois do fechamento, o sistema apresenta boletim de urna, comparecimento e totais por partido. A auditoria reúne registros de ocorrências e protocolos para conferência.

## Como o código está organizado

| Caminho | O que contém |
| --- | --- |
| [`main.py`](main.py) e [`menus/`](menus/) | Ponto de entrada e navegação pelo terminal. |
| [`database/`](database/) | Conexão MySQL, cadastro, operações da urna, consultas de apuração e modelagem SQL. |
| [`utils/`](utils/) | Validação de documentos, cifra de Hill, entrada de dados e registros de ocorrências. |

O script SQL define tabelas para eleitores, candidatos, votos, ocorrências e estado da urna. O registro do voto e a atualização do status do eleitor são confirmados na mesma transação. A cifra de Hill faz parte do exercício acadêmico. Use os dados de demonstração em um ambiente local.

## Executar localmente

Você precisa de **Python 3**, **MySQL** e uma conta local com acesso ao banco do projeto.

1. Clone o repositório e crie um ambiente virtual.

   ```bash
   git clone https://github.com/yguioliveira/Ladpy-Sistema-Votacao.git
   cd Ladpy-Sistema-Votacao
   python -m venv .venv
   ```

   Ative o ambiente com `.\.venv\Scripts\Activate.ps1` no PowerShell ou `source .venv/bin/activate` no Linux e no macOS. Depois, execute `python -m pip install -r requirements.txt`.

2. Execute [`database/banco_de_dados.sql`](database/banco_de_dados.sql) no cliente MySQL ou no MySQL Workbench para criar o banco `projetointegrador_db` e carregar os registros de demonstração.
3. Copie [`database/.env.example`](database/.env.example) para `.env` na raiz do projeto. Preencha `DB_HOST`, `DB_USER`, `DB_PASSWORD` e `DB_NAME` com a configuração local.
4. Na raiz do repositório, rode `python main.py`. Use **Gerenciamento** para consultar os cadastros e **Votação** para abrir a urna, acessar a auditoria ou ver os resultados.

## Equipe e minha contribuição

O projeto foi desenvolvido por **Guilherme Lima de Oliveira, Kevin Eziquiel Lima, Luca Meira Altoé, Murilo Xavier Sarra da Cunha e Pedro Henrique de Oliveira Frigeri**.

Trabalhei na navegação dos menus, na abertura e no encerramento da votação e nos registros de auditoria. Também contribuí com o boletim de urna e com a organização do script SQL.

[Licença MIT](LICENSE)
