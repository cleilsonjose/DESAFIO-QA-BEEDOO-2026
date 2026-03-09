# 🧪 DESAFIO-QA-BEEDOO-2026

> **Aplicação Testada**: https://creative-sherbet-a51eac.netlify.app/  
> **Repositório**: [DESAFIO-QA-BEEDOO-2026](https://github.com/cleilsonjose/DESAFIO-QA-BEEDOO-2026)

---

## 🔍 Análise Inicial da Aplicação

### 🎯 Objetivo da Aplicação
A aplicação é um **módulo de gestão de cursos** para uma plataforma de educação, permitindo:
- ✅ Cadastrar novos cursos com validações de negócio
- ✅ Listar cursos disponíveis com informações essenciais
- ✅ Excluir cursos com confirmação de segurança

> **Contexto de Negócio**: Provavelmente parte de um LMS (Learning Management System) para treinamento corporativo ou educacional.

---

## 🔄 Fluxos Principais Mapeados

### Fluxo 1: Cadastro de Curso
1. Acessar página de cadastro
2. Preencher campos obrigatórios (Nome, Descrição, Instrutor, URL Imagem, Datas, Vagas, Tipo)
3. Selecionar Tipo → exibe campo condicional (Endereço ou Link de Inscrição)
4. Clicar em "Salvar"
5. Redirecionamento para listagem

### Fluxo 2: Listagem de Cursos
1. Visualizar cards com: Nome, Descrição, Datas, Vagas, Tipo
2. Verificar informações de cada curso cadastrado

### Fluxo 3: Exclusão de Curso
1. Clicar em "Excluir" no card do curso
2. Sistema exibe mensagem de sucesso
3. Curso deve ser removido da lista

---

## ⚠️ Pontos Críticos para Teste

| Prioridade | Ponto Crítico | Justificativa de Risco |
|------------|--------------|----------------------|
| 🔴 Alta | Validação de campos obrigatórios | Campos vazios comprometem integridade dos dados |
| 🔴 Alta | Validação de datas (Fim ≥ Início) | Dados inconsistentes quebram relatórios e lógica de negócio |
| 🔴 Alta | Validação de vagas (inteiro positivo) | Valores inválidos afetam controle de capacidade |
| 🟠 Média | Campos condicionais (Presencial/Online) | Regra de negócio complexa propensa a falhas de UX |
| 🟠 Média | Exclusão com feedback visual | Usuário precisa de confirmação clara da ação |
| 🟡 Baixa | Validação de formato de URL | Imagens quebradas prejudicam experiência visual |

---

## 📊 Resumo da Execução dos Testes

### 📈 Estatísticas Gerais
| Total de Cenários | ✅ Pass | ❌ Fail |
|------------------|--------|--------|
| 19 | 6 (32%) | 13 (68%) |

### 🐞 Bugs Encontrados
| Severidade | Quantidade |
|------------|-----------|
| 🔴 Crítica | 1 |
| 🟠 Alta | 3 |
| 🟡 Média | 1 |
| 🟢 Baixa | 1 |
| **TOTAL** | **6 bugs** |

### 🔗 Links de Acesso

| Artefato | Link |
|----------|------|
| 📊 Planilha de Testes | [Acessar Planilha Google Sheets](https://docs.google.com/spreadsheets/d/1ZOxCKN2AJaArW-FfpMU01FpZMCUPAaRJ1X3hA5j00kA/edit?usp=sharing) |
| 🎬 Evidências (Prints) | [Acessar Drive com Evidências](https://drive.google.com/drive/folders/1ukz-Y3OyMLDZDiuhYNEJPr41S60N_-aJ?usp=drive_link) |

> **A planilha contém 5 abas:** Cenários de Teste, Dados de Teste, Matriz de Rastreabilidade, Bug Reports e Cenários Gherkin (BDD).

---

## 🤝 Uso de Inteligência Artificial

Este desafio foi desenvolvido com apoio de ferramentas de IA, conforme permitido. Minha abordagem:

| Momento | Como utilizei a IA | Como validei/adaptei |
|---------|-------------------|---------------------|
| Geração de cenários | Sugestão de casos negativos e edge cases | Revisei com base no comportamento real da aplicação |
| Estrutura de bug report | Template inicial padronizado | Personalizei com severidade baseada em impacto real |
| Revisão de Gherkin | Verificação de sintaxe Dado/Quando/Então | Ajustei linguagem para ser compreensível por todos |
| Organização do README | Estruturação inicial das seções | Adaptei conteúdo com base na minha análise real |

> **Reflexão crítica**: A IA acelerou a estruturação e documentação, mas **não substituiu** o julgamento de valor sobre prioridade, severidade e contexto de negócio. Todos os testes foram executados manualmente e cada bug foi validado com evidências reais.

---

## 🏗️ Observação Arquitetural

### Armazenamento de Dados (localStorage)

Durante a análise técnica, identifiquei que a aplicação utiliza **localStorage** do navegador para persistência dos dados dos cursos.

**Implicações:**

| Aspecto | Comportamento Observado |
|---------|----------------------|
| ✅ Persistência | Dados permanecem entre sessões no mesmo navegador |
| ✅ Acessibilidade | Usuário pode visualizar/Modificar via DevTools (comportamento esperado) |
| ⚠️ Limitação | Dados não sincronizam entre dispositivos/navegadores diferentes |
| ⚠️ Limitação | Dados são perdidos se limpar cache do navegador |
| ⚠️ Limitação | Não há backend — validações ocorrem apenas no frontend |

> 💡 **Recomendação para produção**: Implementar backend com API + banco de dados para persistência real, segurança adequada e sincronização entre dispositivos.

---

## 📝 Considerações Finais

Este desafio demonstrou minha capacidade de:

- ✅ **Analisar** uma aplicação de forma estruturada
- ✅ **Planejar** testes com cobertura de cenários positivos, negativos e edge cases
- ✅ **Executar** testes e documentar resultados com evidências
- ✅ **Reportar** bugs com clareza, severidade justificada e impacto no negócio
- ✅ **Comunicar** decisões técnicas de forma transparente

> *"Qualidade não é um ato, é um hábito. Cada bug encontrado é uma oportunidade de melhorar a experiência do usuário."*

---

**Desenvolvido por**: Cleilson José de Araújo 
**Contato**: [cleilsonjosedev@gmail.com] | [LinkedIn](https://www.linkedin.com/in/cleilsonjose/)

> ✨ *"Testar não é quebrar o sistema. É garantir que ele funcione quando mais importa."*