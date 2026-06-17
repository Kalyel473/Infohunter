# 🔎 InfoHunter BR

> **Scanner de Information Disclosure** — detecta os vazamentos clássicos de exposição de informação em alvos web, com um toque brasileiro: validação real de **CPF/CNPJ**.

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white">
  <img alt="Licença" src="https://img.shields.io/badge/uso-autorizado%20apenas-red">
  <img alt="Dependências" src="https://img.shields.io/badge/deps-requests%20%2B%20colorama-success">
  <img alt="Arquivo único" src="https://img.shields.io/badge/arquivo-%C3%BAnico-blueviolet">
</p>

```
 ___        __     _   _             _            ____  ____
|_ _|_ __  / _| __| | | |_   _ _ __ | |_ ___ _ __| __ )|  _ \
 | || '_ \| |_ / _` |_| | | | | '_ \| __/ _ \ '__|  _ \| |_) |
 | || | | |  _| (_) |  _  | |_| | | | | ||  __/ |  | |_) |  _ <
|___|_| |_|_|  \___/|_| |_|\__,_|_| |_|\__\___|_|  |____/|_| \_\
        Scanner de Information Disclosure · v1.0
```

---

## ⚠️ Aviso Legal

> **Use SOMENTE em alvos para os quais você tem AUTORIZAÇÃO POR ESCRITO para testar.**
>
> No Brasil, acesso não autorizado a sistemas é crime (**Lei 12.737/2012** — "Lei Carolina Dieckmann") e a exposição de dados pessoais fere a **LGPD** (Lei 13.709/2018). Você é o **único responsável** pelo uso desta ferramenta. Os autores não se responsabilizam por uso indevido.

---

## 📖 Sobre

O **InfoHunter BR** é um scanner de superfície que automatiza a caça aos **6 vazamentos clássicos de Information Disclosure** — o tipo de exposição que entrega tecnologia, segredos e dados sensíveis sem precisar de exploit nenhum.

É um **único arquivo Python**, sem chaves de API e com apenas duas dependências. Foi pensado para ser jogado direto numa engagement, num CTF ou num laboratório de estudos.

### O que ele procura

| # | Módulo | O que detecta |
|---|--------|---------------|
| 1 | **Headers** | Headers HTTP que entregam tecnologia/versão (`Server`, `X-Powered-By`, `X-AspNet-Version`...), versões exatas e cookies sem `HttpOnly`. |
| 2 | **Arquivos sensíveis** | `.git`, `.env`, backups (`.sql`, `.zip`, `.bak`), `wp-config.php~`, `phpinfo.php`, `actuator/heapdump`, `.htpasswd` e dezenas de outros — **com validação de conteúdo** para matar falso-positivo. |
| 3 | **Directory Listing** | Diretórios abertos (`Index of /`) em pastas comuns (`uploads/`, `backup/`, `logs/`...), elevando a severidade se houver arquivos perigosos listados. |
| 4 | **Erros verbosos** | Stack traces e mensagens de erro reveladoras (SQL, PHP, Python, Java, ASP.NET, Rails), vazamento de caminhos do servidor e modo DEBUG ativo — induzidos com payloads. |
| 5 | **Comentários, Segredos & PII** | Comentários sensíveis no HTML/JS, segredos (chaves privadas, AWS, Google API, JWT, Slack, senhas em código) e **vazamento de CPF/CNPJ válidos** (com validação de dígito verificador). |
| 6 | **Metadados** | Metadados de arquivos baixáveis: autor/criador em **PDF**, criador/empresa em **Office** (docx/xlsx/pptx) e **EXIF/GPS** em imagens. |

### Diferenciais

- ✅ **Validação de conteúdo** — cada arquivo "achado" é confirmado pelo conteúdo real (ex.: um `.git/HEAD` precisa começar com `ref:`), reduzindo falso-positivo.
- ✅ **Detecção de soft-404** — aprende como o alvo responde a caminhos inexistentes (baseline) e filtra páginas que retornam `200` para tudo.
- ✅ **Validação real de CPF/CNPJ** — só reporta documentos com dígito verificador válido, e sempre **mascarados** (ex.: `123******45`).
- ✅ **Multithread** — varredura paralela de caminhos (padrão: 15 threads).
- ✅ **Relatórios** — exporta em `json`, `csv`, `txt` ou todos de uma vez.
- ✅ **Burp-friendly** — suporte a proxy (`--proxy`) e ignorar SSL (`-k`).

---

## 📦 Instalação

Requer **Python 3.7+**.

```bash
# 1. Clone ou baixe o arquivo
git clone https://github.com/kalyel473/infohunter-br.git
cd infohunter-br

# 2. Instale as dependências
pip install requests colorama
```

> Apenas duas dependências: [`requests`](https://pypi.org/project/requests/) (HTTP) e [`colorama`](https://pypi.org/project/colorama/) (cores no terminal, especialmente no Windows).

---

## 🚀 Uso

### Sintaxe básica

```bash
python Infohunter.py <alvo> [opções]
```

### Exemplos

```bash
# Varredura completa (todos os 6 módulos)
python Infohunter.py https://alvo.com.br

# Só arquivos sensíveis e directory listing, com 30 threads
python Infohunter.py alvo.com.br -m files,listing -t 30

# Salvar relatório em todos os formatos
python Infohunter.py https://alvo.com.br -o relatorio --format all

# Rotear pelo Burp Suite e ignorar SSL inválido
python Infohunter.py https://alvo.com.br --proxy http://127.0.0.1:8080 -k

# Extrair metadados de um arquivo específico
python Infohunter.py https://alvo.com.br -m metadata --meta-url https://alvo.com.br/arquivo.pdf

# Varredura "educada": delay entre requests e User-Agent custom
python Infohunter.py alvo.com.br --delay 0.5 -A "MeuPentest/1.0"

# Listar a wordlist de caminhos embutida e sair
python Infohunter.py --list-paths
```

> O alvo pode ser informado **com ou sem esquema**. Sem `http://`/`https://`, a ferramenta tenta HTTPS primeiro e cai para HTTP automaticamente.

---

## ⚙️ Opções (CLI)

| Flag | Descrição | Padrão |
|------|-----------|--------|
| `target` | URL ou host alvo | — |
| `-m`, `--modules` | Módulos a rodar: `headers,files,listing,errors,comments,metadata` | `all` |
| `-t`, `--threads` | Número de threads (módulo de arquivos) | `15` |
| `--timeout` | Timeout por request (segundos) | `8` |
| `--delay` | Delay entre requests (segundos) | `0` |
| `-w`, `--wordlist` | Wordlist extra de caminhos (módulo `files`) | — |
| `--proxy` | Proxy, ex.: `http://127.0.0.1:8080` (Burp) | — |
| `-A`, `--user-agent` | User-Agent customizado | `Mozilla/5.0 (InfoHunterBR/1.0)` |
| `-k`, `--insecure` | Ignora erros de certificado SSL | `false` |
| `--max-js` | Máximo de arquivos JS a analisar (módulo `comments`) | `15` |
| `--meta-url` | URL de arquivo p/ extrair metadados (módulo `metadata`) | — |
| `-o`, `--output` | Nome base do relatório (sem extensão) | — |
| `--format` | Formato do relatório: `txt`, `json`, `csv`, `all` | `json` |
| `--no-color` | Desativa cores na saída | `false` |
| `--list-paths` | Lista a wordlist embutida e sai | — |

---

## 📊 Severidades

Os achados são classificados e ordenados por criticidade:

| Severidade | Significado |
|------------|-------------|
| 🔴 **CRITICAL** | Exposição grave e direta (ex.: `.env`, `.git/config`, chave privada, `actuator/heapdump`). |
| 🔴 **HIGH** | Risco alto (ex.: dump SQL, stack trace, CPF válido vazado, `phpinfo.php`). |
| 🟡 **MEDIUM** | Risco moderado (ex.: header `X-Powered-By`, comentário sensível, CNPJ vazado). |
| 🔵 **LOW** | Informativo com algum valor (ex.: header `Server`, metadados de PDF). |
| ⚪ **INFO** | Apenas informativo (ex.: cookie sem `HttpOnly`). |

---

## 📁 Saída & Relatórios

Durante a execução, os achados aparecem coloridos em tempo real no terminal, seguidos de um **resumo** com contagem por severidade.

Com `-o nome`, a ferramenta gera o(s) relatório(s):

- **JSON** (`nome.json`) — estruturado, com metadados (alvo, data, total) + lista de achados. Ideal para integração/automação.
- **CSV** (`nome.csv`) — `severidade, modulo, titulo, url, evidencia`. Ideal para planilha.
- **TXT** (`nome.txt`) — relatório legível para humanos.

Exemplo de saída no terminal:

```
┌─[ MÓDULO 2 · Arquivos & Caminhos Sensíveis ]──────────────
  [CRITICAL] EXPOSTO e confirmado: /.env
            https://alvo.com.br/.env
            ↳ HTTP 200 · 412 bytes · conteúdo validado
  [ HIGH   ] Acessível (verificar): /backup.sql
            https://alvo.com.br/backup.sql
            ↳ HTTP 200 · 1048576 bytes
```

---

## 🧠 Como funciona (resumo técnico)

1. **Normalização do alvo** → resolve o esquema (HTTPS→HTTP) e monta a sessão `requests`.
2. **Baseline / soft-404** → faz uma requisição a um caminho aleatório para aprender o comportamento de "não encontrado".
3. **Execução modular** → cada módulo roda de forma independente e isolada (erro em um não derruba os outros).
4. **Validação** → arquivos suspeitos passam por validadores de conteúdo; CPF/CNPJ passam por checagem de dígito verificador.
5. **Consolidação** → todos os achados são agregados, ordenados por severidade e exportados.

---

## 🛠️ Casos de uso

- 🎯 **Pentest / Bug Bounty** — reconhecimento rápido de superfície e *low-hanging fruit*.
- 🏴 **CTF** — descoberta de arquivos `.git`, backups e segredos expostos.
- 🎓 **Estudo / Laboratório** — entender, na prática, o que é *Information Disclosure*.
- 🛡️ **Defesa (Blue Team)** — auditar os próprios sistemas antes que um atacante o faça.

---

## 🗺️ Roadmap (ideias)

- [ ] Suporte a múltiplos alvos via arquivo (`-iL targets.txt`)
- [ ] Crawler para descobrir mais endpoints automaticamente
- [ ] Relatório em HTML
- [ ] Detecção de mais segredos (GitHub tokens, Stripe, etc.)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Abra uma *issue* ou um *pull request* com melhorias, novos validadores ou padrões de detecção.

---

## 📜 Licença

Distribuído para fins **educacionais e de teste autorizado**. Consulte o aviso legal acima antes de usar.

---

<p align="center">
  <strong>Cybersegurança na Prática</strong> · Feito para quem estuda segurança ofensiva e defensiva 🇧🇷
</p>
