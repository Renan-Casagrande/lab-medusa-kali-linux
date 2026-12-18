# Referência de comandos — laboratório SMB

Este arquivo é uma referência de estudo. Os comandos abaixo são exemplos e não comprovam execução.

## Descoberta e identificação

```bash
ip addr
ip route
nmap -sV -p 139,445 <IP_DO_ALVO>
```

## Ajuda do Medusa e módulos disponíveis

```bash
medusa -h
medusa -d
```

## Estrutura ilustrativa de auditoria

```bash
medusa -h <IP_DO_ALVO> -U usuarios-lab.txt -P senhas-lab.txt -M <MODULO_SMB>
```

Confirme o nome do módulo SMB na documentação/listagem da versão instalada. Use apenas listas fictícias pequenas, alvo próprio e rede isolada.

## Cliente SMB

```bash
smbclient -L //<IP_DO_ALVO> -U <USUARIO_DO_LAB>
```

Não inclua senhas em capturas de tela, commits ou documentação pública.
