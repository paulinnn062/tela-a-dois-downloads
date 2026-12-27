# Tela a Dois

Aplicativo para duas pessoas mostrarem a tela uma para a outra, com som. A imagem vai de um PC ao outro
por uma rede privada criada pelo **Tailscale**, um programa gratuito para uso pessoal.

## [⬇ Baixar o Tela a Dois](https://github.com/paulinnn062/tela-a-dois-downloads/releases/latest)

Na página que abrir, baixe o arquivo **`Tela-a-Dois-Instalador-….exe`**. Os outros arquivos não são necessários.

**Vocês precisam de:** dois PCs com Windows 10 (versão 2004 ou mais recente) ou Windows 11, de 64 bits.

A configuração é feita uma vez só. Façam juntos, conversando por mensagem ou ligação.

## Antes de começar: quem é quem

Escolham quem será cada um. Isso só vale para a configuração: **depois, os dois podem transmitir e assistir.**

- **Pessoa A**: compartilha o próprio PC no Tailscale e espera a conexão.
- **Pessoa B**: aceita o convite e conecta no PC da Pessoa A.

## Passo 1: instalar o Tailscale (os dois)

1. Baixe em [tailscale.com/download/windows](https://tailscale.com/download/windows) e instale.
2. Clique com o botão direito no ícone do Tailscale, perto do relógio, e escolha **Log in**. Se o ícone não
   aparecer, clique na setinha **^**.
3. O navegador vai abrir. Entre com uma conta Google, Microsoft, Apple ou GitHub.

Cada pessoa usa a **própria conta**. Ninguém precisa passar a senha da conta para o outro.

## Passo 2: ligar os dois PCs

**Pessoa A:**

1. Abra a [lista de máquinas do Tailscale](https://login.tailscale.com/admin/machines) e encontre o seu PC.
2. Clique nos três pontinhos **⋯** ao lado dele e depois em **Share**.
3. Na aba **Copy invite link**, clique em **Copy share link**.
4. Mande o link **só para a Pessoa B**, em conversa privada.

**Pessoa B:** abra o link, entre na sua conta do Tailscale e aceite o convite.

## Passo 3: instalar o Tela a Dois (os dois)

1. [Baixe o instalador](https://github.com/paulinnn062/tela-a-dois-downloads/releases/latest) e abra.
2. O Windows pode mostrar **"O Windows protegeu o computador"**. Isso acontece porque o instalador não tem
   assinatura digital, que é paga. Se você baixou desta página, clique em **Mais informações** e em
   **Executar assim mesmo**.
3. O app abre com um **assistente**, que mostra um passo por vez.
4. Se o Windows perguntar sobre o **firewall**, permita o acesso.

## Passo 4: conectar com o assistente (os dois)

O assistente repete as instruções do passo 2. Como vocês já fizeram, é só confirmar.

1. **Pessoa A:** escolha **Eu crio o convite** e clique em **Já mandei o link**. Copie o código que começa com
   `TELA1` e mande para a Pessoa B, em conversa privada. Ele contém a senha de vocês.
2. **Pessoa B:** escolha **Meu amigo cria** e clique em **Já aceitei**. Cole o código e clique em **Continuar**.
   Depois copie o seu IP e mande para a Pessoa A.
3. **Pessoa A:** cole o IP da Pessoa B e clique em **Conectar**.

<details>
<summary>Prefere configurar manualmente?</summary>

No assistente, clique em **Prefiro configurar manualmente**. Combinem uma senha com 12 caracteres ou mais, criada
só para o app, e preencham assim:

| Campo | Pessoa A | Pessoa B |
|---|---|---|
| Neste computador | **Espero a conexão** | **Conecto no PC do meu amigo** |
| IP do Tailscale do seu amigo | IP da Pessoa B | IP da Pessoa A |
| Senha combinada | a mesma senha | a mesma senha |

O seu IP aparece no alto da mesma tela.

</details>

Quando aparecer **Pronto, vocês estão conectados!**, acabou.

## Como usar

Nas próximas vezes, basta os dois abrirem o app com o Tailscale ligado. Ele conecta sozinho.

| Para | Faça |
|---|---|
| Mostrar sua tela | **Compartilhar tela** e escolha um monitor ou uma janela |
| Mostrar mais uma | **+ Outra tela** (aparece durante a transmissão) |
| Escolher o som enviado | Botão **Som**: tudo, só um programa ou sem som. O Discord nunca é enviado |
| Mudar a qualidade | **Qualidade**. Comece com *1080p, 30 fps* |
| Assistir em tela cheia | **Tela cheia** ou dois cliques na imagem |
| Parar | **Parar de compartilhar** |

O app não transmite voz. Para conversar, usem o Discord ao mesmo tempo.

**Atualizações:** o app baixa sozinho. Quando aparecer **Atualizar para a versão…**, clique, ou só feche o app
para instalar.

## Se algo der errado

| O que aparece | O que fazer |
|---|---|
| **O Tailscale está desligado** | Abra o Tailscale e confira se está conectado à sua conta |
| **Procurando o PC do seu amigo…** e não sai disso | A Pessoa A precisa estar com o app aberto e o Tailscale ligado. Confiram também o convite (passo 2), o IP digitado e o firewall no PC dela |
| **Esperando seu amigo entrar…** e não sai disso | A Pessoa B precisa estar com o app aberto. Confiram se cada um escolheu uma opção diferente nas Configurações |
| **O PC do seu amigo não reconhece o seu IP** | A Pessoa A deve conferir o IP da Pessoa B nas Configurações |
| **Código inválido ou incompleto** | Copie de novo a mensagem inteira que a Pessoa A mandou |
| **Senha diferente** | Digitem a senha de novo nos dois PCs. Maiúsculas e minúsculas contam |
| **Muitas senhas erradas** | Corrijam a senha e esperem 5 minutos |
| **via servidor do Tailscale (mais lento)** | Funciona, mas pode travar. Use *1080p, 30 fps* |
| Imagem travando | Diminua a qualidade e, se possível, use cabo de rede no lugar do Wi-Fi |
| Parou de conectar depois de uns meses | O Tailscale pede novo login de tempos em tempos (180 dias, por padrão). Entre de novo na sua conta |

**O IP da Pessoa A não funciona?** Em casos raros, ele aparece diferente para a Pessoa B. Ela deve clicar no
ícone do Tailscale, procurar o PC da Pessoa A e colocar o IP que aparece ali nas Configurações.

## Segurança

- O app só aceita conexão do IP do seu amigo e com a senha certa.
- A senha não é enviada pela rede e fica criptografada no seu PC.
- Para cortar o acesso, a Pessoa A abre a lista de máquinas do Tailscale e remove o compartilhamento em **Share**.
- Cada instalação conecta **uma dupla** por vez. Para trocar de amigo, mude o IP e a senha nas Configurações.
