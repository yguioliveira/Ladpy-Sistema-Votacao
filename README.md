<p align="center">
  <img src="docs/assets/banner.webp" width="100%" alt="Ladpy: uma eleição simulada no terminal, da zerézima ao boletim de urna. Python e MySQL, Projeto Integrador I em equipe.">
</p>

# Ladpy · Simulador de votação

Projeto Integrador I de Engenharia de Software da **PUC-Campinas**, concluído no primeiro semestre de 2026. O Ladpy é uma aplicação de terminal em **Python e MySQL** que simula uma eleição, do cadastro dos eleitores à apuração.

## Como a votação funciona

- **Gerenciamento.** Cadastra, consulta, edita e remove eleitores. A lista de candidatos vem do banco.
- **Abertura e votação.** Um mesário abre a urna e emite a zerézima. O sistema valida a identificação do eleitor, registra votos em candidatos ou votos nulos e gera um protocolo.
- **Encerramento e apuração.** Depois do fechamento, o sistema apresenta boletim de urna, comparecimento e totais por partido. A auditoria reúne registros de ocorrências e protocolos para conferência.

## Saída real do terminal

Execução local com os dados de demonstração e três votos simulados, usando MariaDB como servidor compatível com MySQL.

```text
=== ZEREZIMA ===
Nome: Fernanda Rocha | Numero: 35 | Partido: PJS | Votos: 0
Nome: Lucas Martins | Numero: 44 | Partido: MPT | Votos: 0
Nome: Mariana Costa | Numero: 10 | Partido: PAC | Votos: 0
Nome: Patricia Nunes | Numero: 55 | Partido: NOV | Votos: 0
Nome: Roberto Almeida | Numero: 22 | Partido: UPD | Votos: 0

=== ESTATISTICA DE COMPARECIMENTO ===
Eleitores aptos: 5
Pessoas que votaram: 3
Percentual de comparecimento: 60.00%

=== VENCEDOR DA ELEICAO ===
Nome: Roberto Almeida
Numero: 22
Partido: UPD
Total de votos: 2
```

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

## Limitações

- É um simulador acadêmico, sem qualquer uso em eleições reais.
- A cifra de Hill é um exercício de estudo e não protege dados sensíveis.
- Os dados de demonstração são fictícios e devem ficar em um ambiente local.
- Não há suíte de testes automatizados.

## Licença

[Licença MIT](LICENSE)
