# Laboratório de auditoria de autenticação com Kali Linux e Medusa

## 1. Objetivo

Documentar um laboratório **isolado e autorizado** para estudar auditoria de autenticação em FTP e SMB, além de compreender a exposição de formulários web com DVWA. O projeto usa Kali Linux como máquina de testes e máquinas vulneráveis intencionalmente configuradas como alvos.

> **Segurança:** execute os testes somente nas VMs próprias, em rede Host-only/Interna. Não use os comandos contra redes, servidores ou contas de terceiros.

## 2. Topologia do laboratório

| VM | Função | Rede |
|---|---|---|
| Kali Linux | Máquina de auditoria | Host-only |
| Metasploitable 2 | Alvo de laboratório (FTP/SMB) | Host-only |
| DVWA | Aplicação web vulnerável (pode estar em VM separada) | Host-only |

Use endereços IP reservados ao seu laboratório. Descubra o IP de cada VM com `ip a` no Linux ou `ipconfig` no Windows. Confirme a conectividade entre as VMs com `ping -c 3 IP_DO_ALVO`.

## 3. Preparação no Kali

Atualize os índices e instale as ferramentas:

```bash
sudo apt update
sudo apt install -y medusa smbclient enum4linux nmap
```

Confira a instalação:

```bash
medusa -h
smbclient --version
enum4linux -h
```

Crie listas pequenas para demonstração:

```bash
mkdir -p ~/kali-medusa-lab/wordlists
cd ~/kali-medusa-lab/wordlists
printf 'msfadmin\\nuser\\nservice\\n' > users.txt
printf '123456\\npassword\\nmsfadmin\\n' > passwords.txt
```

As listas acima são apenas exemplos didáticos. Não use senhas reais ou reutilizadas.

## 4. Reconhecimento do alvo

Substitua `IP_DO_ALVO` pelo IP da VM Metasploitable 2:

```bash
ping -c 3 IP_DO_ALVO
nmap -sV -p 21,139,445 IP_DO_ALVO
```

O Nmap verifica a disponibilidade das portas indicadas e tenta identificar os serviços e versões. A presença de uma porta aberta não comprova, por si só, que uma autenticação será possível.

## 5. Auditoria simulada de FTP com Medusa

Confirme primeiro que o serviço FTP está ativo no alvo do laboratório. Depois, em ambiente autorizado:

```bash
medusa -h IP_DO_ALVO -U users.txt -P passwords.txt -M ftp -t 2
```

- `-h`: host de laboratório.
- `-U`: arquivo com nomes de usuário.
- `-P`: arquivo com senhas de teste.
- `-M ftp`: módulo FTP.
- `-t 2`: até duas tarefas paralelas por host.

Registre se o serviço aceitou ou recusou as credenciais de teste. Não publique credenciais válidas nem dados pessoais nos prints.

## 6. Enumeração SMB

Verifique informações SMB expostas:

```bash
enum4linux -a IP_DO_ALVO | tee enum4_output.txt
```

Liste compartilhamentos, usando uma conta de laboratório:

```bash
smbclient -L //IP_DO_ALVO -U msfadmin
```

A listagem depende das permissões e da configuração do servidor. Uma resposta negada também é um resultado válido para documentar.

### Password spraying SMB (somente laboratório)

O password spraying testa uma senha de laboratório por vez contra contas de teste, evitando misturar grandes listas de senhas. Para manter o exercício controlado, use uma lista curta e uma conta criada exclusivamente para o laboratório. O módulo SMBNT da Medusa costuma ser identificado como `smbnt`:

```bash
medusa -h IP_DO_ALVO -U users.txt -p 'SENHA_DE_TESTE' -M smbnt -t 1
```

Confirme a disponibilidade e os parâmetros do módulo na versão instalada com `medusa -M smbnt -q`. Não use `-T` presumindo que seja um tempo: na Medusa, `-T` define o limite global de tarefas paralelas; `-t` define tarefas por host. Mantenha concorrência baixa no laboratório.

## 7. DVWA: exercício de formulário web

Configure o DVWA em uma VM isolada e acesse-o somente pelo navegador do Kali. Use contas e senhas fictícias criadas para o exercício. Ajuste o nível de segurança do DVWA conforme a aula e registre o nível utilizado.

A automação de formulários web depende dos campos, tokens, cookies e do módulo HTTP disponível na versão da Medusa. Antes de executar qualquer teste, consulte:

```bash
medusa -M http -q
medusa -d
```

Documente o endpoint, método HTTP, nomes dos campos e requisitos de sessão observados no próprio DVWA. Não copie comandos genéricos de formulário sem validar esses parâmetros: um comando incorreto pode não testar o formulário pretendido. Se o módulo instalado não oferecer suporte adequado ao fluxo do DVWA, faça a validação manual no laboratório e registre essa limitação.

## 8. Análise dos resultados

Para cada teste, registre:
- Data e horário;
- VM de origem e VM de destino;
- Serviço/porta testado;
- Ferramenta e comando utilizado;
- Resultado observado (sucesso, falha, bloqueio ou serviço indisponível);
- Evidência sem credenciais expostas;
- Interpretação e recomendação.

Não confunda serviço acessível com autenticação vulnerável. Um teste sem sucesso pode ocorrer por credenciais incorretas, serviço desativado, filtragem de rede, limitação de tentativas ou parâmetros errados.

## 9. Recomendações de mitigação

- Remover contas padrão e alterar credenciais iniciais.
- Usar senhas longas, únicas e armazenadas com hash forte.
- Aplicar MFA onde disponível.
- Limitar tentativas e implementar atrasos progressivos/bloqueio com cuidado.
- Monitorar falhas repetidas de autenticação e alertar sobre padrões de password spraying.
- Restringir FTP; preferir SFTP/SSH ou FTPS conforme a necessidade.
- Desabilitar SMBv1 e restringir SMB a redes e hosts autorizados.
- Aplicar permissões mínimas aos compartilhamentos.
- Manter sistemas e serviços atualizados.
- Segmentar a rede e filtrar portas desnecessárias.

## 10. Estrutura do repositório

```text
kali-medusa-lab/
├── README.md
├── wordlists/
│   ├── users.txt
│   └── passwords.txt
└── evidence/
    └── evidence-template.md
```

## 11. Evidências e conclusão

Preencha `evidence/evidence-template.md` com os resultados reais do seu laboratório. Adicione capturas de tela em `evidence/images/` somente depois de remover IPs públicos, nomes pessoais, tokens e credenciais.

**Conclusão modelo:** O laboratório permitiu compreender como a enumeração de serviços e os testes controlados de autenticação podem revelar configurações frágeis. Os resultados devem ser interpretados no contexto do ambiente, e as medidas de mitigação priorizam credenciais fortes, limitação de tentativas, monitoramento e redução da exposição dos serviços.
