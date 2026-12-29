[← Voltar ao perfil de Pedro Oliveira](https://github.com/pedroinfra)

# Rota Local · Dois PCs e um switch

**Laboratório em planejamento** · Cisco Packet Tracer

Quero descobrir o que muda quando dois computadores continuam ligados ao mesmo switch, mas um deles passa para outra sub-rede. O teste vai usar apenas a rede local simulada.

![Caminho previsto para o ping entre PC A e PC B na mesma sub-rede](./rede.svg)

## Montagem

Vou ligar a interface FastEthernet0 de cada PC a um switch 2960 com cabos de cobre diretos. Os dois computadores ficarão na mesma VLAN, com máscara `255.255.255.0` e os campos de gateway e DNS em branco.

| Equipamento | Endereço inicial | Porta no switch |
| --- | --- | --- |
| PC A | `192.168.10.10/24` | Fa0/1 |
| PC B | `192.168.10.11/24` | Fa0/2 |

## Hipótese

Na configuração inicial, espero que o PC A consiga enviar um pedido de eco ao PC B pelo switch. Se o destino passar para outra sub-rede, o PC A precisará de uma rota até ela. Esta topologia só tem um switch de camada 2 e os dois PCs.

## Como reproduzir

1. Em **Desktop → IP Configuration**, selecione **Static** nos dois PCs e use os endereços da tabela.
2. Aguarde a ativação das portas. Em **Desktop → Command Prompt** no PC A, execute `ipconfig`, `ping 192.168.10.11` e `arp -a`. Se a primeira tentativa expirar durante a resolução ARP, repita o teste.
3. Altere apenas o IP do PC B para `192.168.20.11`. No PC A, execute `ping 192.168.20.11`. Usar o novo endereço permite testar o efeito da mudança de sub-rede.
4. Restaure o endereço original do PC B e repita `ping 192.168.10.11`. No PC B, teste o caminho inverso com `ping 192.168.10.10`.

## O que vou comparar

| Cenário | Destino testado pelo PC A | Previsão | Resultado observado |
| --- | --- | --- | --- |
| Rede inicial | `192.168.10.11` | Resposta do PC B | A testar |
| Outra sub-rede | `192.168.20.11` | Sem resposta do PC B | A testar |
| Configuração restaurada | `192.168.10.11` | Resposta do PC B | A testar |

Em **Simulation**, vou filtrar ARP e ICMP para acompanhar os quadros no switch. O `ping` testa a comunicação por ICMP. Para confirmar uma transferência de arquivos, seria preciso testar também o serviço de compartilhamento.

## Próximos laboratórios

| Projeto | Teste que pretendo documentar |
| --- | --- |
| Rede empresarial | Comparar a comunicação entre duas VLANs antes e depois de configurar o roteamento. |
| Servidor Linux | Parar o Apache em uma máquina virtual, consultar os logs e verificar a volta do serviço. |
| Domínio Windows | Comparar o acesso de dois grupos a uma pasta e verificar a aplicação de uma GPO. |
| Backup e recuperação | Restaurar três arquivos em outra pasta e validar o conteúdo de cada um. |
| Monitoramento | Distinguir um bloqueio de firewall de uma interrupção do servidor web. |
| Infraestrutura integrada | Recriar um serviço em Docker, restaurar a página e automatizar a verificação de disponibilidade. |
