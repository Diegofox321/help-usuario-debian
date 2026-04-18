


          # 🐧 Help Usuário Debian


  **Diagnóstico, recuperação e reinstalação do Debian após corrupção da assinatura ext4- sem perde o /home**


   [![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue.svg)](LICENSE)


    ## 🎯 Objetivo


   Este guia ajuda usuários Debian que quebraram o sistema ao expandir partições com `gdisk` e perderam a assinatura ext4. O foco é **recuperar o sistema sem perder os dados do `/home`.
   Pode ser você profissional, iniciante, intermediario no sistema operacional de código aberto (open-source) **'

  ## 🚨 Sintomas

- `error: unknown filesystem` no GRUB
- `file -s /dev/sda5` retorna `Windows Event Trace Log`
- `fsck` não consegue ler o superblock

## 🛠️ Ferramentas necessárias

- Pendrive 8GB+ - **(Minímo)**
- Debian Live ISO
- EtchDroid (Android) ou Rufus (Windows)

## 📌 Passos rápidos

1. Cabo Adaptador Tipo C OTG Para Pendrive USB **(Gasta menos tempo)**
2. Criar pendrive bootável com EtchDroid
3. Boot pelo pendrive
4. Reinstalar Debian preservando `/home`
5. Corrigir GRUB
6. Recuperar arquivos


## 📖 Licença

MIT — Use, compartilhe e ajude quem precisa

--

**#HelpUsuarioDebian**  
**#DebianRecovery**  
**#NuncaMaisPerderHome*
