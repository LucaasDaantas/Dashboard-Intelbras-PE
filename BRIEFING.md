# Briefing — Dashboard Intelbras PE (KGM LAN)

## 1. Objetivo
Criar uma versão melhorada e confiável do Dashboard de Preços Intelbras para uso comercial na **KGM LAN** (2 monitores, apoio rápido para atendimento no WhatsApp Business e consultas no WinThor), baseada nas planilhas mensais da Intelbras.

## 2. Arquivos de referência
- **Dashboard anterior (referência):** `C:\Users\lucas.dantas\Downloads\Dashboard_Intelbras_PE.html`
- **Planilha base atual:** `C:\Users\lucas.dantas\Desktop\LUCAS DANTAS\intelbras\2026\12 - Tabela de Preços Distribuição - Dezembro2026 v2.xlsx`
- **Pasta oficial do projeto:** `C:\Users\lucas.dantas\Desktop\LUCAS DANTAS\PROJETOS\Dashboard-Intelbras-PE`

## 3. Decisões e regras comerciais já confirmadas pelo Lucas
- **Formato:** Dashboard HTML (arquivo local para navegador — descartada extensão do Chrome).
- **Atualização mensal:** Importar/arrastar o arquivo `.xlsx` diretamente dentro do próprio Dashboard HTML, salvando os dados localmente no navegador (`IndexedDB`) para manter a última tabela carregada ao reabrir.
- **Modo offline:** Leitor de `.xlsx` embutido no próprio HTML (funcionamento 100% offline e imune a bloqueios de rede).
- **UF de Destino:** Sempre usar os valores referentes a **Pernambuco (PE)**.
- **Preços exibidos e regras comerciais:**
  - **PP**, **PSD** (preço de revenda para o cliente) e **PSCF** (preço para consumidor final).
  - Exibir a coluna **`Preço Referência`**.
  - Quando a coluna `Preço Referência` informar que é permitido usar o preço PP + 1 centavo: **calcular e exibir automaticamente `PP + R$ 0,01`** (mantendo também o PP original visível).
  - Quando a coluna `Preço Referência` for **`S/Controle de Venda`**: destacar que o vendedor pode trabalhar com **PP ou PSD**.

## 4. Bugs do HTML antigo a corrigir obrigatoriamente
1. Filtro e ordenação quebrados em `Switches` (`"Capacidade\nRede RJ45"` gera `SyntaxError` em `onclick` inline) -> substituir `onclick` inline por `data-*` + event delegation.
2. Preços `"0.0"` exibidos como `R$ 0,00` -> tratar `<= 0` como indisponível (`—` / Sob consulta).
3. Ordenação inconsistente com células vazias ou texto misturado com número.
4. Escape seguro de HTML em todos os campos renderizados.
5. Performance na aba `Consolidada` (debounce na busca + paginação ou renderização incremental).
6. Contraste baixo em abas ativas escuras (`Consolidada`, `Displays`, `Projetos`, `TMR`).
7. Busca sensível a acentos e restrita apenas à aba ativa (adicionar busca tolerante a acentos + opção de busca global).
8. Painel lateral fixo de 280px desperdiçando espaço nas 6 abas sem filtros (ocultar quando não houver filtros e permitir recolher).
9. Altura fixa `calc(100vh - 95px)` -> trocar por layout flex vertical.
10. Limpeza automática na importação: duplicatas com dados conflitantes (ex.: `VHL` em Câmeras Analógicas), normalização de filtros (`8` vs `8x`, espaços duplos), remoção de `\t`/`\n` soltos, tratamento de `?`.

## 5. Plano por etapas
- **Etapa 1 (próxima):** Inspecionar `12 - Tabela de Preços Distribuição - Dezembro2026 v2.xlsx` (todas as abas, cabeçalhos, como funciona o cálculo/UF de Pernambuco e todos os valores únicos de `Preço Referência`) e validar com o Lucas antes de codar.
- **Etapa 2:** Desenvolver o novo Dashboard HTML offline com importador de `.xlsx`, persistência em `IndexedDB` e correção de todos os bugs.
- **Etapa 3:** Implementar a regra visual/cálculo de `Preço Referência` (`PP + R$ 0,01` e `S/Controle de Venda`), cópia rápida (1 clique), filtro "Ocultar sem preço" e visualização completa da descrição.
- **Etapa 4:** Testar com a planilha real `Dezembro2026 v2.xlsx`, validar valores contra o Excel e entregar link clicável para abrir no navegador.
