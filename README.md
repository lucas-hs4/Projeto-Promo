# RadarPromo — Monitoramento de Preços e ETL Full-Stack

Sistema autônomo em produção 24/7 para coleta automatizada, tratamento e monitoramento histórico de preços de HQs, mangás e livros físicos no Brasil. Varre vitrines de editoras e marketplaces, persiste séries temporais no PostgreSQL, exibe gráficos interativos em um painel PWA e envia alertas push em tempo real para o celular.


## Destaques Técnicos e Arquitetura

- **Pipelines de Extração (Playwright + GraphQL):** Leitura em lote diretamente no DOM (`evaluate_all`) para vitrines Magento/Loja Integrada, consumo direto da API GraphQL VTEX particionada por ano (contornando o limite de paginação) e filtros de formato físico vs. digital (Kindle).
- **Engenharia de Dados no PostgreSQL:** Modelagem relacional com séries temporais (`produtos` e `historico_precos`), índices compostos e parciais (`idx_hist_prod_data`, `idx_prod_plat_cat`, `idx_prod_fav`), busca sem acentos (`unaccent`), ordenação alfanumérica natural via `REGEXP_REPLACE`, cache de menor preço histórico e *commits* em lote.
- **Controle de Concorrência e Operação 24/7:** Agendador em *background* com fila de execução protegida por `threading.Lock` (otimizado para rodar em servidor Linux com 8 GB de RAM sem paralelizar instâncias do Chromium) e leitura de logs do `systemd` (`journalctl`) direto na interface web.
- **PWA e Alertas Push:** Interface escura instalável como Progressive Web App (Service Worker + gráficos SVG nativos) integrada ao `ntfy.sh` via `httpx` para alertas de preço-alvo e recorde histórico.

## Stack Tecnológica

- **Back-end & Scraping:** Python, Flask, Playwright, HTTPX, Threading
- **Banco de Dados:** PostgreSQL (`psycopg2`, `unaccent`, índices parciais/compostos)
- **Front-end:** HTML5, CSS3, JavaScript, SVG nativo, PWA
- **Infraestrutura:** Ubuntu Server, `systemd`, `journalctl`, Tailscale VPN

## Estrutura do Projeto

- `app.py` — Servidor Flask, fila de varreduras, agendador automático e rotas REST/PWA.
- `main.py` — Orquestrador do Playwright, bloqueio seletivo de rede/rastreadores e regras de disparo de alertas.
- `scraper.py` — Motores de extração (Panini, JBC, NewPOP, Pipoca & Nanquim, MPEG, Amazon e Mercado Livre) e classificação automática.
- `database.py` — Conexão PostgreSQL, migrações automáticas, índices e consultas analíticas.
- `notificador.py` — Envio de notificações push via Ntfy.
- `templates/index.html` — Interface responsiva, filtros, gráficos SVG e modais de operação (Fila, Logs e Terminal Ao Vivo).

## Como Executar

1. Clone o repositório e crie o ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   pip install flask psycopg2-binary playwright httpx python-dotenv
   playwright install chromium