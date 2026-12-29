<h1 align="center">Olá, eu sou o Pedro! 👋</h1>
<h3 align="center">Estudante de Engenharia de Software · Infraestrutura e Redes</h3>

<p align="center">
  <img src="./rede.svg" width="100%" alt="Simulação de um ping na rede local. Do PC A, a solicitação passa pelo switch até o PC B. A resposta percorre o caminho inverso.">
</p>

## 🧭 O que estou estudando

**Se a internet cair, dois computadores do mesmo escritório ainda conseguem trocar arquivos?** Foi com essa pergunta que comecei a estudar redes.

Agora estou aprendendo a seguir o caminho dos dados em uma rede local e a distinguir o papel do **switch** e do **roteador**. Meu objetivo é trabalhar com suporte e infraestrutura de TI.

## 🛠️ Tecnologias da minha trilha

<p align="center">
  <img alt="Cisco Packet Tracer" src="https://img.shields.io/badge/Packet_Tracer-006C91?logo=cisco&amp;style=for-the-badge&amp;logoColor=white">
  <img alt="VirtualBox" src="https://img.shields.io/badge/VirtualBox-244B75?logo=virtualbox&amp;style=for-the-badge&amp;logoColor=white">
  <img alt="Ubuntu Server" src="https://img.shields.io/badge/Ubuntu_Server-BC481B?logo=ubuntu&amp;style=for-the-badge&amp;logoColor=white">
  <img alt="Windows Server" src="https://img.shields.io/badge/Windows_Server-1664BD?style=for-the-badge">
  <img alt="Bash" src="https://img.shields.io/badge/Bash-116553?logo=gnubash&amp;style=for-the-badge&amp;logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0967C0?logo=docker&amp;style=for-the-badge&amp;logoColor=white">
</p>

| Área | O que pretendo praticar nos laboratórios |
| :--- | :--- |
| 🌐 **Redes** | Planejar sub-redes, configurar VLANs e testar rotas, DHCP e DNS. |
| 🐧 **Linux** | Administrar usuários e permissões, acessar o servidor por SSH e colocar o Apache no ar. |
| 🪟 **Windows Server** | Criar um domínio no Active Directory e testar políticas de grupo e acesso a arquivos. |
| 💾 **Recuperação** | Restaurar um backup, conferir os arquivos e medir o tempo de recuperação. |
| 📡 **Monitoramento** | Investigar se um site saiu do ar por uma falha no serviço ou por uma regra de firewall. |
| ⚙️ **Automação** | Rodar um serviço em Docker e acompanhar sua disponibilidade com Bash ou PowerShell. |

## ⭐ Projeto em destaque

<h3 align="center">Rota Local · Minha primeira rede</h3>
<p align="center">Dois computadores, um switch e uma falha de configuração para investigar.</p>
<p align="center">
  <a href="./rota-local.md"><img alt="Abrir roteiro do laboratório Rota Local" src="https://img.shields.io/badge/Abrir_roteiro-Rota_Local-46E6C2?style=for-the-badge&amp;logo=github&amp;logoColor=white&amp;labelColor=123449"></a>
</p>

Estou planejando o primeiro de **sete laboratórios**. No Packet Tracer, vou alterar apenas o endereço IP do PC B e comparar a comunicação antes da falha, durante o teste e depois da correção.

### 💻 No terminal do PC A

```bat
ipconfig
ping 192.168.10.11
arp -a
```

Com esses três comandos, vou conferir a configuração do PC A, testar se o PC B responde e procurar na tabela ARP o endereço físico associado ao IP de destino.
