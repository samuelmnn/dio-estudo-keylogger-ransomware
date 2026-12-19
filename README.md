# Estudo de Keylogger em Python e Defesa (DIO)

Registo do desafio **Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger**. O objetivo foi observar como funciona a captura local de teclas com `pynput` num ambiente de teste e, sobretudo, perceber como detetar e travar este tipo de comportamento.

> Nota: teste feito localmente para fins académicos. O script foi interrompido após a validação e não inclui envio remoto nem uso em produção.

## O que foi feito

- **Script (`keylogger.pyw`):** escuta eventos do teclado com `pynput.keyboard.Listener`, ignora modificadores comuns (`Shift`, `Ctrl`, `Alt`, `Caps Lock`, `Cmd`) e regista teclas num ficheiro `log.txt` em UTF-8.
- **Tratamento de teclas especiais:** mapeamento de `Space`, `Enter`, `Tab`, `Backspace`, `Esc` e restantes teclas especiais no bloco `except AttributeError`.
- **Saída de teste (`log.txt`):** confirmação de que a captura local funcionou durante o ensaio.

## Falhas e ajustes detetados

- **Erro de digitação no código:** na linha do `Backspace` apareceu `f.writte(" ")` em vez de `f.write(" ")`, o que provoca `AttributeError` quando essa tecla é acionada.
- **Higiene antes de publicar:** o `log.txt` de teste contém texto digitado durante a execução (incluindo pesquisas e teclas como `[ESC]` e `[Key.print_screen]`), por isso deve ser limpo ou substituído por um exemplo fictício antes de ficar público.
- **Execução:** encerrar o processo no terminal após o teste evita capturas indesejadas na máquina.

## Defesa e mitigação

- **Endpoint / EDR:** monitorizar hooks globais de teclado, processos Python fora de fluxos esperados e escritas contínuas em ficheiros de log.
- **Isolamento:** executar experiências apenas em máquina virtual com *snapshot*, sem pastas partilhadas ativas nem sessões pessoais abertas.
- **Rede e contas:** bloquear exfiltração não autorizada (SMTP/HTTP externo a partir de scripts), aplicar MFA e limitar privilégios locais.
- **Consciencialização:** validar instaladores, extensões e ficheiros `.pyw`/executáveis antes de abrir.

## Ficheiros do repositório

- `README.md` — documentação do ensaio e medidas defensivas.
- `keylogger.pyw` — script de estudo (após correção do `write`).
- `images/` — capturas do VS Code e do `log.txt` (opcional, sem dados sensíveis).

# Simulação de Ransomware em Python e Defesa (DIO)

Registo prático do ensaio de ransomware simulado em ambiente local (`Malware/test_files`), cobrindo geração de chave, cifragem com `Fernet`, aviso de resgate e recuperação dos ficheiros[cite: 6, 7, 8, 9, 10, 11, 12, 13, 14, 15].

> Nota: teste exclusivamente académico em ficheiros fictícios. A chave local foi usada apenas para validar o restauro e não deve ser publicada em repositórios reais.

## O que foi executado

- **Cifragem (`ransomware.py`):** gera `chave.key` com `cryptography.fernet.Fernet`, percorre `test_files` via `os.walk` (ignorando o próprio script e ficheiros `.key`) e reescreve o conteúdo cifrado[cite: 6].
- **Aviso (`LEIA ISSO.txt`):** cria uma nota de resgate simulada no diretório do projeto[cite: 6, 12].
- **Ficheiros de teste (`test_files/`):** validação em `dados_confidenciais` e `senhas_txt`, confirmando a transição de texto limpo para *ciphertext* após `python .\ransommware.py`[cite: 7, 8, 10, 11].
- **Recuperação (`descriptografar.py`):** lê `chave.key` e reverte os ficheiros em `test_files`, validado com `python .\descriptografar.py` e conferência do conteúdo original de `dados_confidenciais`[cite: 13, 14, 15].


## Defesa e mitigação

- **Cópias de segurança:** backups offline/imutáveis testados com frequência para restaurar sem depender de chaves do atacante.
- **Controlo de execução:** *application allowlisting*, bloqueio de scripts não assinados e regras de EDR para picos de leitura/escrita em lote.
- **Permissões e segmentação:** contas sem privilégios administrativos no dia a dia e isolamento de pastas críticas.
- **Resposta a incidentes:** isolar a máquina da rede assim que houver indícios de cifragem ou notas inesperadas.

## Estrutura do projeto

- `ransomware.py` — rotina de teste de cifragem e geração de aviso[cite: 6].
- `descriptografar.py` — rotina de reversão com a chave de teste[cite: 13].
- `chave.key` — chave gerada no ensaio (não publicar em produção)[cite: 9].
- `LEIA ISSO.txt` — mensagem simulada[cite: 12].
- `test_files/` — ficheiros fictícios usados na validação[cite: 7, 8, 15].
