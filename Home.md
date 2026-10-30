# Índice de conhecimento

Este arquivo é o ponto de entrada para conhecimento durável do projeto.

Não crie categorias antecipadamente. Acrescente links quando páginas reais forem criadas.

## Páginas disponíveis

- [Oportunidades de Melhoria da Página Inicial](oportunidades-melhoria) — Diagnóstico técnico e catálogo de melhorias de performance, UX, produtividade e código (`HUMAN_VALIDATED`).
- [Plano: Ícones Inteligentes e Persistência Definitiva de Dados](plano-icones-e-persistencia) — Arquitetura e implementação do resolvedor automático de DashboardIcons com catálogo visual, travamento em 0ms (`Lock-on-First-Resolve`) e backup automático em `chrome.bookmarks` + `user-defaults.json` (`HUMAN_VALIDATED`).
- [Plano: Evolução de Layout, UX, Configurações, Cores e Navegabilidade](plano-evolucao-ux-layout) — Roadmap técnico em 5 pilares (Navegabilidade `Ctrl+T`, Layout/Blur/Frameless, Novos Temas, Popover Rápido de Aparência e Trava de Layout) derivado do benchmark de mercado (`HUMAN_VALIDATED`).
- [Plano: Diagnóstico de Configurações, Correções Estruturais e Quick Settings Popover](plano-diagnostico-configs-e-quick-popover) — Auditoria completa de `settings.html`, correção dos 6 problemas detectados (Wallpaper local/URL, preservação de cores nativas dos temas, reatividade em tempo real) e expansão do Quick Popover em 3 micro-abas (`HUMAN_VALIDATED`).
- [Plano: Modularização da Arquitetura CSS (`ACT-007`)](plano-modularizacao-css) — Arquitetura proposta para dividir o monólito `css/style.css` (~3.340 linhas) em 7 módulos temáticos sem regressão de especificidade (`HUMAN_VALIDATED`).
- [Referências e Inspirações de Design e Produto](referencias-e-inspiracoes) — Hub central de referências de mercado, benchmarks comparativos e ideias de UX/produto (`HUMAN_VALIDATED`):
  - [Aurora: Productive and cozy new tab](aurora)
  - [SquarePage](squarepage)
  - [Google New Tab (Padrão do Chrome)](google-new-tab)
  - [Stackable - Bookmark and Tab Manager](stackable)
  - [Super Bookmark Desktop](super-bookmark-desktop)
  - [Websktop Speed Dial](websktop-speed-dial)
  - [nightTab - Power-User Grid & Customization Master](nighttab)
  - [Bonjourr & Tabliss - Minimalismo Estético, Blur e Quick Settings](bonjourr)
  - [Toby & Workona - Gestão Visual de Coleções, Sessões e Abas](toby)
  - [Homepage, Homarr & Glance - Dashboards Modernos e Type-to-Search](homepage-homarr-glance)

## Regra de organização

- prefira atualizar uma página existente;
- crie página nova quando o assunto tiver valor futuro próprio;
- salve planos técnicos e roadmaps de implementação na wiki (ex: `plano-*.md`) e vincule-os no `TASKS.md`;
- crie pasta apenas quando houver agrupamento real ou crescimento previsível;
- mantenha este índice curto e navegável.
