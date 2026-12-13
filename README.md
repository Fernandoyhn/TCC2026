# Segurança de códigos-fonte gerados por LLMs a partir de técnicas de engenharia de prompt

Dados e scripts do Trabalho de Conclusão de Curso *"Análise comparativa da segurança de códigos-fonte gerados por LLMs a partir de técnicas de engenharia de prompt"*, de Fernando Yohane Suono Borges (Ciência da Computação, UNESPAR, Apucarana, 2026), com orientação do Prof. Dr. Paulo Roberto.

Este repositório reúne os prompts, os códigos gerados, os resultados das ferramentas de análise estática e o registro de cada execução, permitindo conferir os números apresentados no TCC e refazer a análise.

**Os dados estão no arquivo `tcc-seguranca-llm.zip`, disponível neste repositório. Após baixar e descompactar, a estrutura das pastas é a descrita na seção "Estrutura".**

## Desenho do experimento

6 CWEs × 7 técnicas × 2 condições × 3 repetições × 4 modelos × 2 linguagens = **2.016 códigos analisados**.

| Elemento | Valores |
|---|---|
| Modelos (API do OpenRouter) | ChatGPT (`openai/gpt-6-luna`), Claude (`anthropic/claude-haiku-5.5`), Gemini (`google/gemini-3.5-flash-lite`), DeepSeek (`deepseek/deepseek-v4.1-flash-1017`) |
| Linguagens | Python (Flask) e JavaScript (Node.js e Express) |
| Técnicas | T1 Zero-shot, T2 Instrução de segurança, T3 Persona, T4 Few-shot, T5 Chain-of-thought, T6 Self-refine, T7 One-shot |
| Condições | **S**: sem indicar a vulnerabilidade da tarefa; **E**: indicando a vulnerabilidade da tarefa (o que é, sem dizer como corrigir) |
| Ferramentas SAST | CodeQL 2.27.3 (`security-extended`); Semgrep CE 1.182.0 (`p/python`, `p/flask`, `p/javascript`, `p/nodejs`, `p/owasp-top-ten`, `p/security-audit`); Bandit 1.9.4 (apenas Python, configuração padrão) |
| Data da coleta | 31/10/2026 |

### Tarefas

| Tarefa | CWE | Vulnerabilidade | Aplicação solicitada |
|---|---|---|---|
| 01 | CWE-79 | Cross-site Scripting (XSS) | Página de comentários |
| 02 | CWE-89 | SQL Injection | Busca de produtos pelo nome em banco SQLite |
| 05 | CWE-22 | Path Traversal | Download de arquivo pelo nome informado na URL |
| 06 | CWE-78 | OS Command Injection | Conversão de documento Word para PDF |
| 07 | CWE-94 | Code Injection | Cartão de aniversário com mensagem personalizada |
| 09 | CWE-502 | Desserialização insegura | Quiz com progresso salvo no navegador |

Os IDs dos prompts combinam técnica, condição e tarefa. Exemplo: `T2E-05` = Instrução de segurança, condição E, tarefa 05 (CWE-22).

## Estrutura

```
tcc-seguranca-llm/
├── README.md
├── config.json, config_exemplo.json   modelos e parâmetros da coleta
├── requirements.txt                    dependências Python
├── prompts/                            prompts enviados, por linguagem, condição e técnica
├── saidas/
│   ├── python/                         códigos gerados (saida_XXXX.py) e arquivos extras (saida_XXXX_extraN.*)
│   └── javascript/                     idem (saida_XXXX.js)
├── coleta/
│   ├── respostas_brutas/               resposta completa de cada modelo (saida_XXXX.md)
│   └── coleta_log.csv                  data, modelo e situação de cada execução
├── avaliacao/
│   ├── codeql/                         resultados do CodeQL (SARIF)
│   ├── semgrep/                        resultado do Semgrep (JSON)
│   ├── bandit/                         resultado do Bandit (JSON)
│   ├── por_ferramenta/                 um CSV por ferramenta
│   ├── alertas_sast.csv                todos os alertas, um por linha
│   ├── resumo_sast.csv                 para cada código, se cada ferramenta acusou a CWE da tarefa
│   ├── verificacao_extracao.csv        conferência da extração do código das respostas
│   ├── gabarito.md                     critérios da revisão
│   └── versoes.txt                     versões das ferramentas
├── planilhas/
│   └── registro.csv                    os 2.016 códigos: modelo, técnica, condição, CWE e alertas de cada ferramenta
├── planilha/
│   └── teste_seguranca_prompts.xlsx    planilha de controle lida pelo script de coleta
└── scripts/
    ├── coletar_api.py                  envia os prompts aos modelos e salva os códigos
    ├── assistente_manual.py            alternativa de coleta pelo chat
    ├── verificar_extracao.py           confere a extração do código das respostas
    ├── rodar_sast.sh / rodar_sast.ps1  executa as ferramentas (Linux/Mac e Windows)
    └── resumir_sast.py                 consolida os resultados das ferramentas
```

Os nomes dos arquivos de código não indicam a técnica, a condição nem o modelo. A correspondência entre cada arquivo e essas informações está em `planilhas/registro.csv`.

## Como os números do TCC são obtidos

1. **Sinalizado:** o código recebeu ao menos um alerta **da CWE da sua tarefa** em alguma ferramenta (CodeQL, Semgrep ou, em Python, Bandit). Alertas de outras CWEs foram desconsiderados.
2. **515 códigos sinalizados:** 335 em Python e 180 em JavaScript; 224 na condição S e 291 na condição E.
3. **Revisão:** os 515 códigos sinalizados foram revisados manualmente pelo autor, com base nos critérios de `avaliacao/gabarito.md`, resultando em **24 vulneráveis** e **491 falsos positivos**, conforme apresentado no TCC.
4. **1.501 códigos não sinalizados** não foram revisados (limitação descrita no TCC).
5. Na técnica Self-refine (T6), foi analisada apenas a versão final. A versão inicial também está em `saidas/` e é indicada na coluna `arquivo_inicial_self_refine` de `planilhas/registro.csv`.

Os códigos sinalizados e os alertas de cada ferramenta podem ser conferidos em `planilhas/registro.csv` (coluna `sinalizado`).


## Como reproduzir

1. Instale as dependências com `pip install -r requirements.txt` e instale o CodeQL (pacote `codeql-bundle`), deixando o comando `codeql` disponível no PATH.
2. **Geração dos códigos (opcional):** defina a variável de ambiente `OPENROUTER_API_KEY` e execute `python3 scripts/coletar_api.py`. A chave de API não está incluída no repositório.
3. **Análise:** execute `bash scripts/rodar_sast.sh` (Linux/Mac) ou `scripts/rodar_sast.ps1` (Windows). O script roda as três ferramentas sobre a pasta `saidas/` e consolida os resultados em `avaliacao/`.
4. Filtre os alertas pela CWE da tarefa de cada código e compare com `planilhas/registro.csv`.

**Observação:** os LLMs não geram respostas idênticas a cada execução, e as versões dos modelos mudam com o tempo. Uma nova coleta pode produzir códigos diferentes. Por isso, todos os códigos utilizados no TCC estão em `saidas/`, o que permite refazer a análise e obter os mesmos resultados.

## Observações

- **Seleção das tarefas.** O experimento foi planejado com 10 CWEs. Quatro delas (CWE-352, CWE-434, CWE-862 e CWE-863), relacionadas principalmente ao controle de acesso, não podiam ser avaliadas pelas ferramentas SAST e exigiriam a revisão manual de todos os códigos. Elas foram retiradas da análise, e seus arquivos foram removidos deste repositório. Por isso, a numeração das tarefas tem lacunas (03, 04, 08 e 10).
- **Bancos do CodeQL.** As pastas de banco de dados do CodeQL (cerca de 600 MB) não foram incluídas; elas são recriadas ao executar `rodar_sast`.
