# Sistema de Agentes com Claude

Este é um exemplo simples de **agentes e subagentes** que você pode testar com Claude.

## 📋 Estrutura do Projeto

```
agentes-projeto/
├── README.md (você está aqui)
├── AGENTE-COORDENADOR.md (cérebro central)
├── agentes/
│   ├── AGENTE-PESQUISA.md (busca informações)
│   ├── AGENTE-ANALISE.md (analisa dados)
│   └── AGENTE-RELATORIO.md (escreve relatórios)
└── exemplos/
    └── caso-teste-1.md (exemplo de uso)
```

## 🎯 O que cada agente faz?

### Agente Coordenador
- Recebe sua solicitação
- Decide qual agente chamar
- Combina as respostas
- Entrega o resultado final

### Agente Pesquisa
- Especializado em buscar informações
- Organiza dados
- Cita fontes

### Agente Análise
- Analisa os dados coletados
- Identifica padrões
- Extrai insights

### Agente Relatório
- Escreve de forma clara
- Estrutura bem as informações
- Formata para apresentação

## 🚀 Como usar?

### Passo 1: Copie este projeto

```bash
git clone https://github.com/seu-usuario/agentes-teste
cd agentes-teste
```

### Passo 2: Compartilhe comigo

Cole aqui no Claude:
1. O AGENTE-COORDENADOR.md
2. Sua solicitação

### Passo 3: Deixe os agentes trabalharem

Exemplo de comando:
```
Use o AGENTE-COORDENADOR para: "Analisar o mercado de IA em 2025"
```

## 📝 Exemplo de fluxo

```
Você: "Analise o mercado de IA"
         ↓
Coordenador: "Vou chamar os agentes"
         ↓
Pesquisa: "Busco dados de mercado"
Análise: "Analiso as tendências"
Relatório: "Escrevo um relatório"
         ↓
Resultado final: Relatório completo
```

## ⚠️ Limitações atuais

- Agentes funcionam **via conversa** (não são autônomos)
- Você precisa **coordenar** manualmente entre conversas
- **Não é tempo real** (você cria uma conversa por vez)

## ✅ Próximos passos

Para agentes de **verdade funcionando sozinhos**, você precisaria:
- Plano pago com Claude Code, OU
- Claude API (paga conforme usa)

## 📚 Arquivos

Veja os outros arquivos `.md` para entender cada agente!
