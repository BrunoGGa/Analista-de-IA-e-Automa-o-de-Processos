# Sistema Inteligente de Preços de Fornecedores

Arquitetura modular **Human-in-the-Loop** para leitura, extração, normalização e catalogação de listas de preços em PDF utilizando IA multimodal, separando claramente **Interação Humana**, **Orquestração por Script** e **Execução de IA**.

Embora o exemplo de referência utilize **Google Workspace** (Drive, Sheets e Apps Script + Gemini API), o fluxo e o contrato de dados JSON são agnósticos e podem ser replicados em qualquer stack (Microsoft 365, Python/Node.js, SharePoint, S3, ERPs ou SQL).

---

## 1. Fluxo de Ponta a Ponta (Mermaid)

```mermaid
flowchart LR
  subgraph H1["1. Interação Humana"]
    A["Depositar PDF em 01_Entrada"]
  end

  subgraph S1["2. Orquestração (Código.gs)"]
    B["Ler PDFs em 01_Entrada<br/>Carregar regras ativas (Activo = SIM) + Maestro_Productos"]
    C["Enviar PDF (Base64) + Prompt com schema JSON"]
  end

  subgraph AI["3. IA Multimodal (Gemini)"]
    D["Extrair itens, preços, variações<br/>ou sugerir novo modelo"]
  end

  subgraph S2["4. Validação e Roteamento (Código.gs)"]
    E{"JSON válido, itens > 0<br/>e formato_reconhecido = true?"}
    F["Gravar em Precios_Proveedores<br/>Mover PDF -> 02_Processados"]
    G["Salvar modelo (Activo = NÃO)<br/>Registrar em Alertas_Revision<br/>Mover PDF -> 03_Revisao_Manual"]
  end

  subgraph S3["5. Catálogo Genérico (Maestro_SKU_Generator.gs)"]
    H["Detectar categorias 1-7 / variações<br/>Gerar SKU único e atualizar Maestro_Productos"]
  end

  subgraph H2["6. Auditoria Humana"]
    I["Revisar OCR / preços atípicos<br/>Ativar modelo (NÃO -> SIM)<br/>Devolver PDF para 01_Entrada"]
  end

  A --> B --> C --> D --> E
  E -- Sim --> F --> H
  E -- Não / Erro --> G --> I --> A
```

---

## 2. Estrutura de Armazenamento (Pastas)

O ciclo de vida de cada arquivo PDF é controlado por três diretórios:

| Pasta | Função | Regra de Movimentação |
| :--- | :--- | :--- |
| `01_Entrada/` | Fila de ingestão | Recebe PDFs novos (upload manual ou automação) e arquivos devolvidos para reprocessamento. |
| `02_Processados/` | Histórico aprovado | Destino automático quando o formato é reconhecido (`Activo = SIM`), o JSON é válido e os preços são gravados. |
| `03_Revisao_Manual/` | Quarentena de exceções | Destino automático para fornecedor/layout novo (`Activo = NÃO`), falha de schema JSON ou erro de leitura. |

---

## 3. Separação de Responsabilidades

| Raia | Componentes | Responsabilidades |
| :--- | :--- | :--- |
| **Interação Humana** | Operadores / UI | Subir PDFs em `01_Entrada`, auditar outliers de OCR, ativar modelos (`NÃO -> SIM`) e reenviar arquivos de `03_Revisao_Manual` para `01_Entrada`. |
| **Orquestração por Script** | `Código.gs` e `Maestro_SKU_Generator.gs` | Gerenciar pastas, validar schema JSON, gravar dados em lote, registrar alertas e gerar SKUs únicos sem depender de fornecedores específicos. |
| **Execução de IA** | API Gemini (JSON estrito) | Interpretar PDFs visual/textualmente, extrair tabelas/variações, mapear SKUs existentes ou propor novos modelos. |

---

## 4. Estrutura da Base de Dados (`Base_Precios_Proveedores`)

* **`Maestro_Productos`**: Catálogo mestre interno com SKUs únicos genéricos (`SKU`, `Nombre_Estandar`, `Categoria`, `Unidad_Medida`, `Notas`).
* **`Precios_Proveedores`**: Tabela transacional com as cotações extraídas, `Estado_SKU` (`Confirmado | Pendente | Novo`) e `Archivo_Origen`.
* **`Plantillas_Proveedores`**: Regras de extração por fornecedor. Modelos propostos pela IA nascem com `Activo = NÃO`.
* **`Alertas_Revision`**: Log de exceções para auditoria (`Fecha_Deteccion`, `Archivo_Origen`, `Motivo_Alerta`, `Estado`, `Notas_Usuario`).

---

## 5. Arquitetura Modular de Scripts

A solução separa a ingestão/extração da geração de catálogo:

```text
├── Código.gs                   # Orquestrador: lê 01_Entrada, chama IA, valida JSON, grava preços e move arquivos
└── Maestro_SKU_Generator.gs    # Gerador genérico: lê Precios_Proveedores e cria SKUs únicos em Maestro_Productos
```

### Regras do `Maestro_SKU_Generator.gs`
1. **Desacoplado de fornecedor:** Não usa dicionários fixos de marcas ou materiais.
2. **Categorias numéricas (1–7):** Detecta padrões como `1..7`, `Grade 1..7`, `Nivel 1..7` e anexa `-V{n}` ao SKU.
3. **Deduplicação e fallback:** Se houver variação textual distinta, gera um sufixo curto determinista via hash MD5 para evitar colisões e ignora SKUs já existentes em `Maestro_Productos`.

---

## 6. Validação e Auditoria (Human-in-the-Loop)

* **Validação automática (Script):** Verifica integridade do JSON, `items.length > 0` e a flag `formato_reconhecido`.
* **Auditoria humana:**
  1. Conferir anomalias de OCR e casas decimais antes de aprovar `Estado_SKU = Confirmado`.
  2. Em `Plantillas_Proveedores`, revisar a regra sugerida pela IA e alterar `Activo` de `NÃO` para `SIM`.
  3. Marcar o alerta como `Resolvido` e mover o PDF de `03_Revisao_Manual/` de volta para `01_Entrada/`.

---

## 7. Portabilidade (Exemplo Google vs. Outros Sistemas)

| Camada | Exemplo Google Workspace | Microsoft 365 | ERP / APIs Externas |
| :--- | :--- | :--- | :--- |
| **Pastas / Storage** | Google Drive | SharePoint / OneDrive | AWS S3 / Azure Blob / SFTP |
| **Base de Dados** | Google Sheets | Excel Online / Dataverse | PostgreSQL / SQL Server / ERP |
| **Orquestração** | Apps Script (`.gs`) | Power Automate / Azure Functions | Python / Node.js / Airflow |
| **IA Multimodal** | Gemini API (JSON) | Azure OpenAI / AI Builder | Vertex AI / Claude / LLM privado |

---

## 8. Configuração Rápida (Google Apps Script)

1. Crie as pastas `01_Entrada`, `02_Procesados` e `03_Revisao_Manual` no Google Drive.
2. Crie a planilha `Base_Precios_Proveedores` com as 4 abas descritas acima.
3. Adicione `Código.gs` e `Maestro_SKU_Generator.gs` ao projeto Apps Script.
4. Em **Configurações do projeto → Propriedades do script**, configure:
   * `GEMINI_API_KEY`: sua chave da API Gemini.
5. *(Opcional)* Configure um acionador temporal a cada **15 minutos** para `procesarPDFsEntrada`.
