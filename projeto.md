# Simulação de Malware em Python e Medidas de Defesa

Projeto prático voltado ao estudo do funcionamento de ransomware e keylogger em ambiente isolado usando Python, com foco em análise de comportamento, mitigação e resposta defensiva.

> **Aviso de uso ético:** todos os testes devem ser executados exclusivamente em máquina virtual isolada e em diretórios de teste dedicados, sem acesso a dados reais ou ambientes de produção.

## Estrutura do repositório

```text
.
├── README.md
├── requirements.txt
├── ransomware_sim/
│   ├── generate_files.py
│   ├── encrypt_demo.py
│   └── decrypt_demo.py
├── keylogger_sim/
│   └── keylogger_demo.py
└── images/
```

## Pré-requisitos e instalação

Ambiente testado com Python 3.x em máquina virtual. Instale as dependências:

```bash
pip install -r requirements.txt
```

Conteúdo do `requirements.txt`:

```text
cryptography==43.0.3
pynput==1.7.7
```

## Módulos implementados

### 1. Ransomware simulado (`ransomware_sim/`)

Os scripts operam apenas sobre os arquivos criados dentro da pasta `test_vault/`, evitando qualquer varredura ampla no sistema de arquivos.

- `generate_files.py`: cria arquivos fictícios (`relatorio_01.txt`, `notas.md` e `dados.csv`) dentro de `test_vault/`.
- `encrypt_demo.py`: gera uma chave simétrica com Fernet (`lab_fernet.key`), criptografa os arquivos alvo da pasta e gera o aviso `LEIA_ME_RESGATE.txt`.
- `decrypt_demo.py`: lê a chave gerada no laboratório, restaura o conteúdo original dos arquivos e remove o arquivo de aviso.

Execução do ciclo de teste:

```bash
python ransomware_sim/generate_files.py
python ransomware_sim/encrypt_demo.py
python ransomware_sim/decrypt_demo.py
```

### 2. Keylogger simulado (`keylogger_sim/`)

- `keylogger_demo.py`: utiliza `pynput` para capturar eventos de teclado em buffer, gravar registros periódicos em `keystrokes_lab.log` e, quando as variáveis de ambiente de e-mail estão configuradas, enviar o log via `smtplib` sobre TLS.

Exemplo de configuração de variáveis no ambiente de teste antes de rodar:

```bash
export SMTP_HOST="smtp.gmail.com"
export SMTP_PORT="587"
export SMTP_USER="conta_teste@exemplo.com"
export SMTP_PASS="senha_ou_app_password"
export SMTP_TO="destino_teste@exemplo.com"
python keylogger_sim/keylogger_demo.py
```

Pressione `ESC` para encerrar o listener e descarregar o buffer pendente no arquivo de log.

## Reflexão sobre defesa e mitigação

- **Antivírus e EDR:** soluções modernas monitoram alterações em massa de arquivos, criação de notas de resgate, uso de APIs de hook de teclado e processos não assinados ou incomuns tentando abrir conexões externas.
- **Firewall e controle de saída:** restringir tráfego de saída (`egress`) de estações de trabalho para portas SMTP (`587`/`465`) ou destinos desconhecidos dificulta a exfiltração de dados capturados.
- **Sandboxing e isolamento:** executar anexos, scripts baixados e análises iniciais em ambientes isolados impede que um comportamento malicioso afete o host principal ou a rede local.
- **Backups e princípio do menor privilégio:** manter cópias de backup fora da rede ou imutáveis reduz o impacto de ransomware, enquanto contas sem privilégio administrativo contínuo limitam alterações no sistema.
- **Conscientização do usuário:** boa parte das infecções começa com execução de arquivos suspeitos, links maliciosos ou engenharia social; atenção à origem dos arquivos continua sendo uma camada crítica.

## Evidências e observações

Adicione na pasta `images/` capturas de tela dos testes na VM (arquivos antes/depois da criptografia, recuperação via `decrypt_demo.py` e saída/logs do keylogger) caso queira ilustrar o passo a passo no repositório.