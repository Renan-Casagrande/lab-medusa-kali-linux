# Auditoria de senhas em ambiente controlado com Kali Linux e Medusa

> **Projeto de estudo — documentação e planejamento de laboratório.**  
> Este repositório registra os conceitos, o procedimento proposto e as medidas de mitigação para estudar tentativas de autenticação em SMB. Os testes práticos descritos como etapas futuras **não foram executados nem validados** neste documento.

## 1. Objetivo

Estudar como senhas fracas e configurações inadequadas podem expor serviços de rede, compreendendo o uso do Kali Linux, Nmap, Medusa e `smbclient` em um laboratório autorizado e isolado.

O foco é reconhecer o risco, documentar um processo de auditoria controlada e propor medidas defensivas — não acessar sistemas de terceiros.

## 2. Escopo e autorização

O cenário proposto utiliza duas máquinas virtuais:

- **Kali Linux:** estação de auditoria.
- **Metasploitable 2:** máquina deliberadamente vulnerável para laboratório.
- **VirtualBox:** plataforma de virtualização.
- **Rede Host-Only:** comunicação isolada entre as VMs.

Qualquer teste deve ocorrer somente em máquinas próprias ou com autorização expressa. Não execute tentativas de senha contra serviços públicos, redes corporativas ou contas de terceiros.

## 3. Conceitos estudados

- **Força bruta:** tentativa sistemática de combinações de credenciais.
- **Password spraying:** teste de uma senha comum contra vários usuários, evitando muitas tentativas seguidas em uma única conta.
- **Enumeração:** coleta de informações sobre usuários, grupos, serviços e recursos expostos.
- **SMB:** protocolo usado para compartilhamento de arquivos e recursos em redes.
- **Nmap:** ferramenta de descoberta de hosts, portas e serviços.
- **Medusa:** ferramenta de auditoria de autenticação que suporta diferentes serviços.
- **smbclient:** cliente de linha de comando para interagir com compartilhamentos SMB.

## 4. Arquitetura do laboratório

```text
Computador hospedeiro
└── VirtualBox
    ├── Kali Linux (auditoria)
    └── Metasploitable 2 (alvo de laboratório)
         └── Rede Host-Only isolada
```

Os endereços IP devem ser identificados no próprio laboratório. Não presuma que o endereço de um exemplo seja o endereço real da VM.

## 5. Procedimento proposto

### Etapa 1 — Preparar o ambiente

1. Criar as VMs do Kali Linux e Metasploitable 2.
2. Configurar ambas na mesma rede Host-Only.
3. Confirmar que as VMs conseguem se comunicar.
4. Registrar os endereços IP e a configuração de rede.

### Etapa 2 — Identificar o serviço SMB

No Kali, identificar o endereço do alvo e verificar somente as portas SMB no laboratório autorizado:

```bash
nmap -sV -p 139,445 <IP_DO_ALVO>
```

O resultado deve ser registrado com data, endereço do laboratório, portas encontradas e identificação de serviços. A execução deste comando não está declarada como realizada neste projeto.

### Etapa 3 — Preparar dados de teste

Criar wordlists pequenas, fictícias e exclusivas para o laboratório. Não utilizar senhas reais, vazadas ou pertencentes a outras pessoas.

Exemplo de conteúdo ilustrativo para `usuarios-lab.txt`:

```text
usuario_teste
aluno_lab
```

Exemplo de conteúdo ilustrativo para `senhas-lab.txt`:

```text
SenhaFraca123
LabTeste2026
```

Esses valores são exemplos didáticos, não credenciais reais.

### Etapa 4 — Estudar a auditoria com Medusa

A ferramenta Medusa permite testar a resistência da autenticação em serviços suportados. Antes de qualquer execução, confirmar a sintaxe e a disponibilidade do módulo SMB na versão instalada:

```bash
medusa -h
medusa -d
```

Em um laboratório autorizado, a estrutura geral de uma execução é:

```bash
medusa -h <IP_DO_ALVO> -U usuarios-lab.txt -P senhas-lab.txt -M <MODULO_SMB>
```

O nome exato do módulo deve ser confirmado na lista da versão instalada. Limitar as tentativas, usar listas pequenas e interromper o teste se houver instabilidade. Este repositório não afirma que uma autenticação tenha sido obtida.

### Etapa 5 — Validar e registrar

Se um teste autorizado identificar uma credencial de laboratório válida, a validação deve ser feita apenas no próprio Metasploitable 2, por meio de um cliente SMB, sem acessar ou copiar dados pessoais.

Registrar:
- Serviço e porta avaliados.
- Ferramenta e versão.
- Parâmetros utilizados (sem publicar senhas).
- Resultado observado, inclusive resultados negativos.
- Evidência sem dados sensíveis.

## 6. Riscos e medidas de mitigação

| Risco observado | Medida recomendada |
|---|---|
| Senhas fracas ou reutilizadas | Política de senhas fortes e exclusivas; gerenciador de senhas |
| Muitas tentativas de autenticação | Limitação de tentativas, atrasos progressivos e monitoramento |
| Contas desnecessárias ou antigas | Revisão periódica e desativação de contas sem uso |
| SMB exposto sem necessidade | Restringir portas 139/445 por firewall e segmentação |
| Privilégios excessivos | Aplicar o princípio do menor privilégio |
| Falta de visibilidade | Centralizar logs e alertar sobre padrões anormais |
| Acesso sem camada adicional | Usar MFA quando disponível e adequado |

## 7. Conclusão

A atividade demonstra por que serviços de compartilhamento e mecanismos de autenticação precisam ser configurados com cuidado. Ferramentas de auditoria ajudam a identificar riscos, mas devem ser utilizadas com autorização, escopo definido e registro dos resultados.

A principal lição defensiva é combinar senhas fortes e exclusivas, controle de acesso, restrição de exposição de serviços, monitoramento e MFA.

## 8. Situação da atividade

- [x] Conteúdo conceitual e objetivo documentados.
- [x] Arquitetura proposta para laboratório descrita.
- [x] Exemplos didáticos de comandos incluídos.
- [x] Recomendações de mitigação registradas.
- [ ] VMs configuradas e conectividade validada.
- [ ] Varredura SMB executada e evidência registrada.
- [ ] Teste autorizado com Medusa executado e resultado documentado.
- [ ] Validação SMB realizada.

> As etapas não marcadas permanecem pendentes. Atualize esta seção somente depois de realizar e registrar cada atividade.
