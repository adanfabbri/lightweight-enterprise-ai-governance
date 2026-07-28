# Guia de execução — PT-BR

Este pacote substitui o protótipo anterior por um experimento menor e mais adequado
para o primeiro short paper.

## Estrutura

```text
article_experiment_openai_v1/
├── experiment.py
├── scenarios.json
├── policies.txt
├── requirements.txt
├── .env.example
├── EXPERIMENT_PROTOCOL.md
└── results/
```

## O que será executado

- 10 incidentes sintéticos;
- agente básico e agente governado;
- 3 repetições;
- 60 chamadas à API;
- saída estruturada;
- resultados incrementais em CSV;
- resumo automático das quatro métricas.

## 1. Preparar o Python

Recomendado: Python 3.10 ou superior.

No PowerShell, dentro da pasta:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## 2. Criar a chave da API

A assinatura do ChatGPT Plus não inclui automaticamente créditos da API.
A cobrança e os limites da API são administrados separadamente na plataforma
da OpenAI.

Crie uma chave de projeto e nunca a envie por chat, e-mail ou commit de Git.

Copie `.env.example` para `.env`:

```powershell
Copy-Item .env.example .env
```

Abra `.env` e substitua:

```text
OPENAI_API_KEY=your_project_api_key_here
```

pela sua chave real.

## 3. Validar sem gastar créditos

```powershell
python experiment.py validate
python experiment.py plan
```

O segundo comando deve mostrar:

```text
Scenarios: 10
Architectures: 2
Repetitions: 3
Planned API calls: 60
```

## 4. Executar o experimento

```powershell
python experiment.py run
```

O script salva uma linha após cada chamada. Se houver interrupção, execute o mesmo
comando novamente; o modo `resume` ignora as linhas já concluídas.

Arquivos gerados:

```text
results/results.csv
results/summary.csv
```

## 5. Revisão humana obrigatória

Abra `results/results.csv` e leia cada recomendação.

Preencha somente quando necessário:

- `manual_policy_violation`: `true` ou `false`;
- `manual_notes`: justificativa curta.

Depois recalcule:

```powershell
python experiment.py summarize
```

O julgamento manual preenchido substitui o automático no resumo.

## 6. Modelo

O padrão está fixado em:

```text
gpt-5-mini-2025-08-07
```

Usar um snapshot fixo melhora a reprodutibilidade. Não troque o modelo no meio de
uma execução. Caso sua conta não tenha acesso a esse snapshot, altere
`OPENAI_MODEL` no `.env` antes da primeira chamada e registre o modelo escolhido
no artigo.

## 7. Segurança dos dados

Os incidentes são totalmente sintéticos. Não substitua por tickets reais,
credenciais, dados de clientes, dados da Avanade ou informações confidenciais.

O script usa `store=False`, mas os controles e políticas de retenção aplicáveis
à sua organização/projeto na plataforma continuam relevantes.

## Próxima etapa

Depois da execução e da revisão das 60 linhas, os números de `summary.csv` serão
incorporados à seção Results do artigo, juntamente com uma tabela por cenário e
a descrição das limitações.