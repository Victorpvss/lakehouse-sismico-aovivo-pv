# lakehouse-sismico-aovivo-pv

Pipeline medalhão de terremotos no Databricks, configurado como **Databricks Asset Bundle (DAB)**.

## Estrutura do repositório

- `databricks.yml` — Configuração principal do bundle (`lakehouse_sismico`), variáveis (`ano`, `extrair`) e targets (`dev`, `prod`).
- `resources/lakehouse_sismico.job.yml` — Definição do Job `lakehouse_sismico_pipeline` (computação Serverless).
- `src/bronze_ingestao.py` — Extração das APIs FDSN (`usgs` / `emsc`) para Volumes e carga incremental via Auto Loader (`sismos.bronze.<fonte>_raw`).
- `src/03_silver.py` — Normalização das fontes para um contrato único e `MERGE` em `sismos.silver.eventos`.
- `src/04_gold.py` — Agregação mensal de terremotos por fonte em `sismos.gold.terremotos_por_mes`.

## Fluxo do Job

```text
bronze_usgs ─▶ silver_usgs ─┐
                            ├─▶ gold_terremotos_por_mes
bronze_emsc ─▶ silver_emsc ─┘
```

> `silver_emsc` também aguarda `silver_usgs` para evitar conflitos de escrita concorrente (`MERGE`) na tabela Delta `sismos.silver.eventos`.

### Parâmetros

- **Nível do Job**: `ano` (padrão `"2025"`) e `extrair` (padrão `"sim"`).
- **Nível de Task (`base_parameters`)**: `fonte` (`"usgs"` ou `"emsc"`) e `simular_revisao` (`"nao"` na Silver).

## Como usar com o Databricks CLI

1. **Autentique-se no workspace** (ou configure `host` em `databricks.yml` / variável `DATABRICKS_HOST`):

   ```bash
   databricks auth login --host https://<seu-workspace>.cloud.databricks.com
   ```

2. **Valide o bundle**:

   ```bash
   databricks bundle validate
   ```

3. **Faça o deploy** (usa o target padrão `dev`; para produção, use `-t prod`):

   ```bash
   databricks bundle deploy
   ```

4. **Execute o pipeline**:

   ```bash
   databricks bundle run lakehouse_sismico_pipeline
   ```

   Para sobrescrever parâmetros em tempo de execução (ex.: ano `2024` sem chamar as APIs novamente):

   ```bash
   databricks bundle run lakehouse_sismico_pipeline --params ano=2024,extrair=nao
   ```
