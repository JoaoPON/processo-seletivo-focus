# LeadFlow

MVP que recebe leads por API, guarda tudo no Google Sheets, classifica a prioridade com IA (Gemini) e oferece um dashboard para os SDRs acompanharem leads, interações e agendamentos. Todos os dados de exemplo são fictícios.

## Funcionalidades

- `POST /api/webhooks/leads`: recebe e valida o JSON do formulário simulado (origem sempre `SITE`).
- Google Sheets como base: leads, interações e listas auxiliares.
- Cadastro e edição pelo dashboard **ou** direto na planilha (linhas novas são normalizadas a cada 5 minutos: UUID, data, origem, status).
- IA: prioridade (Alta/Média/Baixa), justificativa e sugestão de abordagem. Só `descricao` e `solucao_interesse` são enviados ao provedor; nome, e-mail e WhatsApp nunca são.
- Se a IA falhar, o lead continua salvo com `status_ia = Erro` e é reprocessado automaticamente.
- Dashboard com login (sessão por cookie, validação no backend), leads, agendamentos e painel de gerência.
- Perfis: `sdr`, `gerencia` e `admin`. A gerência cria e exclui contas.

## Requisitos

- Python 3.10 ou superior
- Conta Google com acesso ao Google Sheets API
- Chave do Gemini (AI Studio, free tier)

## Configuração

1. Instale as dependências:
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Crie uma **service account** no Google Cloud, ative a Google Sheets API e baixe o JSON da chave para `credentials/service_account.json`.
3. Crie a planilha (estrutura abaixo) e **compartilhe-a com o e-mail da service account** (campo `client_email` do JSON), com permissão de editor.
4. Copie `.env.example` para `.env` e preencha `GEMINI_API_KEY` e `SPREADSHEET_ID`.

## Estrutura da planilha

Os nomes das abas e das colunas (linha 1) precisam ser exatamente estes.

**Aba `Leads`**
`id | criado_em | empresa | nome_completo | email | whatsapp | nicho | cidade | descricao | solucao_interesse | origem | status | responsavel_sdr | prioridade_ia | justificativa_ia | sugestao_abordagem | status_ia`

**Aba `Interacoes`**
`id | id_lead | acao | pauta | responsavel | data_agendada | hora_agendada | data_realizada | hora_realizada | resultado | observacoes`

**Aba `Listas`** (uma lista por coluna, valores a partir da linha 2)
`nichos | cidades | membros | origem | status | acoes | prioridade_ia | status_ia | resultado`

Observações:
- `origem` usa `SITE` (webhook) ou `MANUAL` (dashboard e planilha).
- `status_ia` usa `Pendente`, `Processado` ou `Erro`.
- Não edite a coluna `id`: o UUID é a identidade permanente do lead.
- Os resultados `Atendeu` e `RD marcada` na lista `resultado` alimentam os indicadores do painel.

## Como rodar

Na raiz do projeto:

```bash
uvicorn backend.main:app --reload
```

Abra http://127.0.0.1:8000

Na primeira execução é criado o banco local `backend/login.db` com uma conta de demonstração:

| Usuário | Senha  | Perfil |
|---------|--------|--------|
| `admin` | 123456 | admin  |

> Conta apenas para demonstração local com dados fictícios. Troque a senha em qualquer outro uso.

## Testando o webhook

```bash
curl -X POST http://127.0.0.1:8000/api/webhooks/leads \
  -H "Content-Type: application/json" \
  -d '{
    "nome_completo": "Marina Azevedo",
    "empresa": "Empresa Exemplo",
    "email": "marina@exemplo.com",
    "whatsapp": "21999999999",
    "descricao": "Queremos automatizar o atendimento comercial.",
    "solucao_interesse": "Automação de Processos"
  }'
```

O lead aparece na aba `Leads` e, em alguns segundos, recebe a classificação da IA. Atualize a lista no dashboard para ver.

## Estrutura do projeto

```
backend/    API FastAPI, integração com Sheets, IA, login (SQLite)
frontend/   HTML, CSS e JS (módulos ES), servido pelo próprio backend
```