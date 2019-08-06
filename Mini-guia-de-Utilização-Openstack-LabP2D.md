# Mini-guia de Utilização Openstack

Este é um guia prático de utilização do Openstack, com base na instalação do LabP2D, versão 2019/2.

![LabP2D Logo](https://i.ibb.co/RYSNybK/logo-splash.png "Logo LabP2D Splash")

## Acessando a interface web

### Como acessar

Para acessar a interface web, é necessário estar dentro da rede da UDESC Joinville, seja via computadores no campus ou via VPN. Para acessar basta acessar a URL [http://10.20.218.182](http://10.20.218.182/auth/login/?next=/). Você verá a nossa página de login:

![Login Page](https://i.ibb.co/kX2s8Hj/Login.png)

Faça o login com o usuário e senha fornecidos pela administração do LabP2D.

### Visão Geral

Ao entrar, você verá a página de visão geral, nela você pode conferir os limites alocados para o seu projeto, e o quanto desses limites você está utilizando no momento.

![Visão Geral](https://i.ibb.co/B3vXbL5/Vis-o-Geral.png)

### Menu Lateral

No menu lateral estão vários menus e submenus que podem ser expandidos ou recolhidos. Este guia fará a cobertura do uso básico do Openstack, para isto utilizaremos os menus **Computação, Rede e Volumes**.

## Criação e configuração da rede

Ao utilizarmos uma nuvem computacional, estamos utilizando recursos em um DataCenter que está distante de nós, e todo o acesso aos recursos será feito via rede. Portanto é comum a infraestrutura de rede ser criada antes da definição das máquinas virtuais. Aqui veremos uma configuração básica de rede para utilizar a nuvem LabP2D.

### Criação da Rede

A página de cadastro de redes pode ser acessada a partir do menu **Rede**, tanto na opção de **Topologia de Rede** quanto na opção **Redes**. Ao clicar no botão **Criar Rede**, a seguinte tela será aberta:

![Criar Rede](https://i.ibb.co/FwXrNTd/Criar-Rede.png)

Apesar do nome, o que é chamado de rede nesta tela é apenas uma unidade origanizadora. Isto é, posso criar dentro desta rede várias subredes que compartilhem certas características, e então criar outra rede posteriormente para subrede de outras características. Resumindo a rede é só um local para eu criar as minhas subredes. As informações solicitadas nesta tela são:

**Nome da Rede:** O nome que você quiser dar para a sua rede, o preenchimento é opcional (caso não preenchido será gerado um código aleatório). Chamarei a minha de "rede-guia-utilização".
**Ativar Estado Administrativo:** Apesar do nome, essa opção só especifica se a rede estará ativa ou não, pode-se deixar ativa.
**Criar sub-rede:** Habilita os campos para criarmos a primeira sub-rede desta rede. Deixe ativa.
**Dicas de Zona de Disponibilidade:** Em algumas nuvens Openstack podem estar disponíveis diversas opções de rede, aqui no LabP2D no momento só temos "nova".

### Criação da sub-rede

Ao clicar em avançar, podemos especificar os detalhes para a primeira sub-rede da rede que estamos criando. As sub-redes são redes virtuais, nelas podemos alocar as nossas máquinas virtuais para que haja comunicação de rede!. Os campos a serem preenchidos aqui são:

**Nome da sub-rede:** O nome que você desejar para a sua sub-rede, o preenchimento é opcional (caso não preenchido será gerado um código aleatório). Chamarei a minha de "subrede-treinamento".
**Endereço de rede:** Um endereço de rede em formato CIDR para ser utilizado para a rede virtual, campo obrigatório. Pode ser de sua escolha, caso tenha dúvidas ao escolher sugiro a utilização do **10.20.30.0/24**.
**Versão IP:** Se a rede deve utilizar IPV4 ou IPV6, sugiro a utilização de IPV4.
**IP do Gateway:** Qual será o IP do gateway (roteador) para esta rede. O preenchimento é opcional. Recomendo deixar em branco, caso seja preenchido, você deve colocar o mesmo número quando criarmos o nosso roteador.
**Desabilitar Gateway:** Desativa o uso de um gateway nesta subrede, neste guia deixaremos desmarcado.

![Criação da subrede](https://i.ibb.co/MhdYwJ1/subrede.png)

Clique em avançar

### Detalhes da subrede

Nesta tela é permitido alterar detalhes como ativar ou desativar o DHCP, especificar pools de alocação e rotas de host. Bem como definir quais serão os servidores de nome de DNS a serem usados. A configuração padrão é o suficiente para seguirmos em frente. Clique em **Criar**

Temos agora, além da rede pré-existente "public1", a nossa rede recém criada. A rede public1 é a rede externa, ou seja, através dela podemos nos conectar à internet. Porém não é permitido criar máquinas virtuais nela (por isso criamos a nossa rede e sub-rede virtuais). É possível conectar a nossa rede virtual à rede public1 e assim conseguir acesso à internet, para isso precisaremos de um roteador.

## Roteador

No menu **Roteadores **ou **Topologia de Rede**, clique em Criar roteador. Na página que abrirá teremos os campos:

**Nome do Roteador:** O nome a ser dado para o roteador, opcional (caso não preenchido será gerado um código aleatório). Chamarei o meu de treinamento-roteador.
**Ativar Estado Administrativo:** Especifica se o roteador estará ativo ou não.
**Rede Externa:** Aqui devemos selecionar a rede externa, no caso do LabP2D só temos a "public1".
**Dicas de Zona de Disponibilidade:** Semelhante ao campo de mesmo nome em redes.,

![Roteador 1](https://i.ibb.co/7JDymBM/roteador-1.png)

Podemos ver agora na **topologia de rede** que o roteador está ligado à rede externa, mas não à nossa rede.
Para ligá-lo à nossa rede, passe o mouse por cima do roteador e clique em **Adicionar Interface**.

![Adicionar Interface](https://i.ibb.co/FX3mLRM/Add-interface.png)

Será aberta uma tela para o preenchimento de 2 campos

**Sub-rede:** A qual sub-rede você deseja ligar este roteador
**Endereço IP (opcional)**: Caso você tenha colocado endereço IP para o gateway na criação da sub-rede, coloque o mesmo endereço neste campo, caso contrário deixe-o em branco.

Ao clicar em enviar, você será levado para a página do roteador. Retorne para **Topologia de Rede**, e agora poderemos ver que o nosso roteador está interligando com sucesso as duas redes.

![2 redes ligadas](https://i.ibb.co/sJqNP2s/2-redes-ligadas.png)

Isso finaliza a configuração de rede.

## Acesso e Segurança

Dois fatores principais controlam a segurança da sua máquina virtual e sua acessibilidade. Eles são o firewall(conhecido como grupo de segurança) e a keypair (pode ser gerada no openstack ou importada).

### Grupos de segurança

Os grupos de segurança equivalem ao firewall do openstack, é possível definir regras de permissão ou restrição de acesso através deles. Por padrão todo o acesso vindo de fora para a VM é bloqueado, e a VM não tem bloqueios para sair.

### Keypair

A Keypair é um arquivo id_rsa. Eles nada mais são que arquivos de texto que contém uma sequência aleatória. Eles são normalmente utilizados no lugar da senha quando estamos utilizando computação em nuvem. Se você já configurou uma chave SSH no GitHub, a keypair segue o mesmo princípio.

## Criação da máquina virtual

## Acessando a máquina virtual

## Utilizando um volume

> Written with [StackEdit](https://stackedit.io/).
