# Sistema de Faltas — UFPB

Plataforma web para monitoramento de faltas de alunos por gestores (coordenadores e professores) do curso de Ciência da Computação.

Trabalho desenvolvido para a disciplina de **Interação Humano-Computador (IHC)** — Aula 10, Trabalho 01.

## 🎯 Objetivo

Suprir limitações do SIGAA na visualização e monitoramento de faltas, oferecendo:

- Dashboard com visão geral por perfil (coordenador / professor)
- Alertas de alunos próximos do limite de 25% de faltas (reprovação por falta)
- Gráficos por turma e por aluno
- Filtro e busca avançada

## 🚀 Como rodar

A aplicação é 100% estática (HTML + CSS + JavaScript) e roda no GitHub Pages.

```
1. Clone o repositório
2. Abra index.html localmente OU
3. Acesse a URL do GitHub Pages
```

## 🔑 Contas demo

| Perfil | Email | Senha |
|--------|-------|-------|
| Coordenador | `coord@ufpb.br` | `123` |
| Professor (João Silva) | `joao@ufpb.br` | `123` |
| Professor (Maria Santos) | `maria@ufpb.br` | `123` |
| Professor (Carlos Lima) | `carlos@ufpb.br` | `123` |

## 🧪 Avaliação heurística

A plataforma foi desenvolvida em duas versões com avaliação heurística aplicando as **8 Regras de Ouro de Shneiderman**:

- **v1** (versão atual): contém fragilidades propositais para servir de base à avaliação
- **v2**: correções aplicadas após a avaliação

### Fragilidades propositais da v1 (uma por regra de Shneiderman)

| # | Regra | Fragilidade |
|---|---|---|
| 1 | Consistência | Vermelho usado em status "crítico" E em botão "Sair" |
| 2 | Usabilidade universal | Texto secundário com contraste fraco, sem tooltips, sem atalhos |
| 3 | Feedback informativo | Filtros não mostram quantos resultados foram encontrados |
| 4 | Diálogos com encerramento | Login bem-sucedido sem mensagem de boas-vindas |
| 5 | Prevenção de erros | Login aceita qualquer formato de email, sem validação |
| 6 | Reversão fácil | Sem botão "limpar filtros" e sem breadcrumb pra voltar |
| 7 | Controle do usuário | Filtros aplicam automaticamente, modal abre sozinho ao logar |
| 8 | Reduzir carga de memória | Sem breadcrumb, legenda do gráfico só aparece no hover |

## 📁 Estrutura

```
sistema-faltas/
├── index.html              # Login
├── coordenador.html        # Dashboard do coordenador
├── professor.html          # Dashboard do professor
├── disciplina.html         # Detalhe da disciplina
├── aluno.html              # Detalhe do aluno
├── alertas.html            # Painel de alertas
├── css/
│   ├── base.css            # Reset, variáveis, tipografia
│   └── components.css      # Cards, botões, tabelas, badges
├── js/
│   ├── data.js             # Dados fictícios
│   ├── auth.js             # Login fake (localStorage)
│   ├── utils.js            # Cálculos de % e status
│   ├── dashboard.js        # Lógica dos dashboards
│   ├── disciplina.js       # Lógica da tela de disciplina
│   ├── aluno.js            # Lógica da tela de aluno
│   └── alertas.js          # Lógica da tela de alertas
└── README.md
```

## 📊 Dados fictícios

- **25 alunos** de Ciência da Computação
- **7 disciplinas** (mesmas do print do SIGAA usado como inspiração)
- **~80 registros** de matrícula/frequência
- Distribuição planejada: ~15% críticos, ~25% em atenção, ~60% OK
