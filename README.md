
<br/><br/>

## Help Usuário Debian


Diagnóstico, recuperação e reinstalação do Debian após corrupção da assinatura ext4 - sem perder o /home

[![Licença MIT](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue.svg)](LICENSE)


# O que é o Problema 

### O Impacto Técnico do Problema

A assinatura ext4 (Magic Number `0xEF53`) é literalmente a chave que o sistema operacional usa para identificar você, seu usuário e sua estrutura de arquivos. Quando ela é corrompida, o sistema deixa de reconhecer a integridade da máquina. 

Se o usuário tentar forçar a recuperação utilizando ferramentas erradas ou interromper processos de partição em pânico, isso pode levar a danos colaterais muito maiores, tais como:

* **Perda de Partições Importantes:** Destruição acidental de tabelas de alocação de dados.
* **Corrupção de Arquivos Vizinhos:** Arquivos e blocos de dados que, por sua vez, podem ser sobrescritos ou corrompidos durante tentativas de reparo forçado.
* **Sobreposição e Mistura de Partições:** Erros graves onde o sistema confunde os limites físicos de onde começa e termina cada disco (como o bug que fez o sistema ler metadados do Windows).
* **Parada Total na Produção:** Perda de acesso imediato a softwares de aplicação, backups locais, planilhas, credenciais e contas de desenvolvimento configuradas no sistema.

O objetivo deste guia é justamente neutralizar esse efeito cascata, oferecendo um caminho seguro para reinstalar o sistema operacional corrigindo a assinatura, sem tocar ou danificar a partição dos seus dados pessoais.

# Objetivo

Este guia ajuda usuários Debian que quebraram o sistema ao expandir partições com gdisk e perderam a assinatura ext4. O foco é **recuperar o sistema sem perder os dados do /home. Pode ser você profissional, iniciante, intermediário no sistema operacional de código aberto (open-source).**


# Sintomas

    error: unknown filesystem no GRUB
    file -s /dev/sda5 retorna Windows Event Trace Log
    fsck não consegue ler o superblock


# 🧠 Glossário Técnico:  Entendendo a Infraestrutura de Boot

Para resolver um problema crítico de inicialização, é preciso entender os componentes de baixo nível que controlam o hardware e o carregamento do sistema operacional.

### 1. O que é o Debian Live?

O **Debian Live** é uma versão do sistema operacional que roda 100% diretamente da memória RAM do computador, sem a necessidade de estar instalado no disco rígido (SSD/HD). Ele serve como um ambiente de resgate isolado e seguro. A partir dele, você tem acesso a um terminal root completo e ferramentas gráficas (como o habitat natural do GNOME) para diagnosticar o hardware, acessar partições e fazer backup ou restauração de dados sem interferir nos arquivos corrompidos do disco principal.

🎯 # Principais Objetivos

* Testar o hardware e o sistema: Avaliar a compatibilidade do Debian com seu computador (placa de vídeo, Wi-Fi, som) antes de instalá-lo.

* Facilitar a instalação: Fornecer um sistema operacional completo que já vem com uma interface visual pronta, facilitando a transição para o disco rígido.

* Sistema de resgate: Funciona como um kit de emergência para recuperar dados ou corrigir falhas em computadores que não inicializam.

* Personalização (Debian Live Build): Permitir que desenvolvedores e usuários avançados criem suas próprias imagens ISO personalizadas com softwares e configurações pré-definidas.



⚙️ Funcionamento e Características

* Ambiente pronto para uso: Diferente da versão padrão do Debian (que é instalada em modo texto), a versão Live carrega com uma interface gráfica completa (sabores como GNOME, KDE Plasma, Xfce, LXQt, Cinnamon ou MATE).

* Modo de Instalação: Ao testar o sistema e decidir que deseja colocá-lo definitivamente na máquina, o usuário pode acionar o instalador amigável incluído no sistema (como o Calamares) diretamente da área de trabalho.

* Sem alterações: Como roda na memória RAM, ao remover o pen drive e reiniciar o computador, o sistema inicializa o sistema operacional original da máquina como se nada tivesse acontecido.


Resumindo: É praticamente a nuvem do Linux e também um parque de sabores para cada habitat de cada usuário Linux. 

Seja ele mais profissional ou não. Ou com uma máquina antiga e fraca ou uma máquina forte e profissional para o sistema Open Source.


## 2. O que é o GRUB?

O **GRUB** (*Grand Unified Bootloader*) é o primeiro software que o computador executa após sair da BIOS. A função dele é ler a tabela de partições, localizar onde o Kernel do Linux (`vmlinuz`) está guardado e carregá-lo na memória para iniciar o sistema operacional. Se o GRUB não conseguir ler o sistema de arquivos (por perda da assinatura ext4, por exemplo), o processo de boot é interrompido e você é jogado na CLI (interface de linha de comando) de emergência.


🎯 # Principais Objetivos

* Seleção de Múltiplos Sistemas (Multiboot): Permitir que o usuário escolha, através de um menu, qual sistema operacional deseja iniciar (por exemplo, escolher entre Linux e Windows instalados na mesma máquina).

* Carregamento do Kernel: Encontrar e carregar o kernel (o núcleo do sistema operacional) na memória do computador, passando o controle da máquina para o sistema.

* Parâmetros de Inicialização: Permitir que o usuário edite comandos ou adicione parâmetros ao kernel antes do sistema iniciar (muito útil para diagnósticos e recuperação).


⚙️ Como Funciona (O Processo de Boot)

O funcionamento do GRUB é dividido em etapas (ou stages) para contornar limitations de hardware durante a inicialização: 

* BIOS / UEFI: Quando você liga o PC, o hardware inicializa e busca o gerenciador de boot no disco rígido.

* Stage 1 (Primeiro estágio): Um pequeno código (instalado na área MBR do disco ou na partição EFI) é executado. O seu objetivo principal é apenas localizar e chamar o Stage 2.

* Stage 2 (Estágio principal): Esta é a parte "pesada" do GRUB. Ele consegue ler diversos sistemas de arquivos (como ext4, NTFS, FAT) e carrega o arquivo de configuração principal (geralmente grub.cfg).

* O Menu do GRUB: Com base na configuração, ele exibe um menu na tela com os sistemas operacionais e versões do kernel disponíveis.

* Transferência: Após a escolha do usuário (ou o fim do tempo limite), o GRUB entrega o controle da CPU e da memória para o kernel do sistema selecionado.


# Navegando e Batalhando no Terminal do GRUB (Modo de Emergência)

Quando o sistema exibe o erro `error: unknown filesystem` e entra na tela `grub rescue>`, você não está totalmente estancado. É possível usar comandos básicos para mapear os discos e tentar forçar o boot manual.

## Comandos Essenciais do GRUB Rescue:
* `ls`: Lista todos os discos e partições detectados pela placa-mãe (ex: `(hd0)`, `(hd0,gpt1)`, `(hd0,gpt5)`).
* `set`: Exibe as variáveis de ambiente atuais, mostrando onde o GRUB está procurando os arquivos de boot (`prefix`) e qual partição está definida como raiz (`root`).
* `insmod`: Carrega módulos extras do GRUB (como o módulo para ler sistemas ext4).



## A partir daí, você pode tentar redefinir os caminhos temporariamente para forçar a inicialização:

grub rescue> set root=(hd0,gpt5)
grub rescue> set prefix=(hd0,gpt5)/boot/grub
grub rescue> insmod normal
grub rescue> normal

### Sequência Tática para Mapeamento de Partições:
Dentro do terminal de emergência, você deve testar qual partição ainda possui o sistema de arquivos legível rodando o comando `ls` em cada uma delas: 

ash

grub rescue> ls (hd0,gpt5)/



## Comandos Essenciais de Recuperação (No Ambiente Live)

Após dar o boot pelo Debian Live usando o cabo OTG e o celular, abra o terminal do GNOME para diagnosticar e reestruturar os discos com os seguintes comandos fundamentais:

*Mapeamento de Blocos:

sudo lsblk -f

Exibe a árvore de discos, mostrando os pontos de montagem e o tipo de sistema de arquivos (FSTYPE). Essencial para checar se a partição voltou a exibir a assinatura ext4 ou se a /home está isolada no setor correto.

* Checagem de Integridade Física (Sistema de Arquivos):

sudo fsck -y /dev/sda5


* Analisa e repara inconsistências nos blocos do disco de forma automática (-y). Nota: nunca execute este comando com a partição montada.

sudo mke2fs -n /dev/sda5

O parâmetro -n faz uma simulação de formatação sem apagar nada. Ele serve exclusivamente para exibir a lista de setores onde o Linux guardou cópias de segurança (backups) do Superblock. Se o primário corromper, você usa esses números para restaurar o cabeçalho ext4.

* Varredura por Superblocks Alternativos:
    
sudo mke2fs -n /dev/sda5

O parâmetro -n faz uma simulação de formatação sem apagar nada. Ele serve exclusivamente para exibir a lista de setores onde o Linux guardou cópias de segurança (backups) do Superblock. Se o primário corromper, você usa esses números para restaurar o cabeçalho ext4.



   ## 🧰 Especificações do Kit de Resgate (Hardware e Software)

   # Para executar o plano de recuperação sem falhas, a infraestrutura utilizada foi dividida entre os seguintes componentes essenciais:
   

 # Cabo Adaptador OTG Tipo C  Hardware      Ponte física para transmissão de dados de alta velocidade entre o smartphone e a placa-mãe.


# Pendrive USB (Mínimo 8GB)  Hardware      Mídia física de armazenamento que receberá a imagem de blocos brutos do sistema operacional.


 # Debian Live ISO (XFCE/GNOME) Software  Imagem oficial do sistema operando direto na memória RAM para servir de ambiente de diagnóstico e partição manual.


 # EtchDroid  Aplicativo   Utilitário mobile para realizar o raw flashing (gravação bit a bit) da ISO no pendrive sem precisar de Root.


 
<img width="897" height="1200" alt="image" src="https://github.com/user-attachments/assets/dfc0a722-a93a-4c7a-a45a-f31263630991" />

<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/42a348a0-0f87-4e33-bba8-150356726ddf" />

https://www.google.com/imgres?q=ETCHDROID&imgurl=https%3A%2F%2Fplay-lh.googleusercontent.com%2FXtAFDMQhcVPd7v3j4vb5HiUA7PTzHNAiCT6ae6gJPT7UuSximSk6iMxlFvhX71Zq-DTd&imgrefurl=https%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Deu.depau.etchdroid%26hl%3Dpt&docid=TBa-iihmKYHyeM&tbnid=UWKpBXFGFSGdAM&vet=12ahUKEwj1scL_z8uUAxWQDbkGHUUoDzwQnPAOegQIGxAB..i&w=512&h=512&hcb=2&ved=2ahUKEwj1scL_z8uUAxWQDbkGHUUoDzwQnPAOegQIGxAB


## 📱 Aplicativos e Compatibilidade por Dispositivo Móvel

Como a máquina principal estará inacessível, o processo de gravação da ISO do Debian Live dependerá exclusivamente de um smartphone e do cabo adaptador OTG. Abaixo estão as ferramentas recomendadas dependendo do sistema do seu celular:

# 🤖 Para Usuários de Android (Motorola, Samsung, Xiaomi, Realme, etc.)

O ecossistema Android possui acesso livre ao hardware via OTG, tornando o processo direto.

   # Aplicativo Recomendado: EtchDroid (Disponível gratuitamente na Play Store ou F-Droid).

    Como funciona: Ele realiza o raw flashing (gravação bit a bit), injetando a ISO do Debian diretamente nos blocos do pendrive sem precisar de acesso Root no celular.

    Alternativa: ISO 2 USB (Caso o EtchDroid apresente incompatibilidade com o chipset do seu aparelho).

# 🍏 Para Usuários de iPhone (iOS)

O sistema operacional da Apple (iOS) possui restrições severas de cibersegurança que bloqueiam a escrita de partições brutas (raw partition writing) em mídias externas. Portanto, não existem aplicativos na App Store capazes de criar um pendrive bootável diretamente pelo iPhone.

Se o seu único dispositivo de emergência for um iPhone, as rotas táticas de bypass são:

   # Ponte de Terceiros (A rota mais rápida): Utilizar o iPhone apenas para baixar a ISO do Debian Live e os arquivos deste guia. Em seguida, transferir os arquivos para o computador de um amigo, vizinho ou laboratório do SENAC via Wi-Fi (usando serviços como Snapdrop ou Proton Drive) para realizar a gravação usando o Rufus ou Ventoy no Windows/Linux deles.

    Uso de Adaptadores com Armazenamento Nativo: Caso possua um iPhone com entrada Tipo C (iPhone 15 ou superior) e um pendrive dual-drive nativo, você consegue ao menos isolar e salvar os seus backups de arquivos de texto e códigos usando o aplicativo nativo Arquivos (Files) do iOS enquanto planeja o boot de resgate.

📸 Imagens do Problema


<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/1f209b6b-4515-4777-99e3-8174e8c5758b" />


<img width="236" height="512" alt="image" src="https://github.com/user-attachments/assets/8ae00fe4-fbe7-484d-8776-8fb2043806be" />




 # Essas imagens são necessárias para você perceber a importância de você estar sabendo o que está fazendo.

 # Se não souber o que está fazendo, pesquise mais e depois volte mais preparado e atualizado dos problemas que irá enfrentar.
 Licença



 

MIT — Use, compartilhe e ajude quem precisa

--

#HelpUsuarioDebian
#DebianRecovery
#PE-CD

