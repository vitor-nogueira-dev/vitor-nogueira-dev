<p><img src="./images/capa.svg" width="100%" alt="Primeiro entendo o problema. Depois escrevo o código. Vitor Nogueira, desenvolvedor full stack."></p>

Já fui confeiteiro e tive delivery de doces, então conheço também o lado de quem usa o sistema. Hoje sou desenvolvedor full stack, com **Node.js, TypeScript e React**, e gosto do trabalho inteiro: conversar com quem usa, entender o problema, construir, testar e publicar.

Procuro vaga remota ou em Juiz de Fora/MG. **[LinkedIn](https://www.linkedin.com/in/vitor-nogueira-dev/)** · **[E-mail](mailto:vleonel96@gmail.com)**

## Vitrine

Plataforma para pequenos negócios de alimentação venderem por um cardápio com a marca da própria loja. São três partes: o cardápio que o cliente abre, o painel de quem vende e a API que atende várias lojas.

<p><img src="./images/vitrine.png" width="100%" alt="Cardápio de uma confeitaria de demonstração feito na Vitrine, no computador e no celular"></p>

### O caminho de um pedido

<picture>
  <source media="(max-width: 600px)" srcset="./images/pedido-celular.svg">
  <img src="./images/pedido.svg" width="100%" alt="O pedido sai do cardápio. A API refaz a conta do preço, confere o estoque e barra pedido repetido. Depois grava no banco, avisa o painel e coloca a mensagem de WhatsApp na fila.">
</picture>

### E quando algo dá errado?

**O cliente toca duas vezes em "Enviar".** Cada tentativa leva uma chave única na loja. O segundo envio devolve o mesmo pedido, mesmo se os dois chegarem juntos.

**Duas pessoas querem a última fatia.** O estoque só baixa se ainda houver saldo, na mesma transação que grava o pedido. Uma compra, a outra é avisada.

**O preço muda com a sacola aberta.** O servidor refaz a conta e nunca confia no valor que veio da tela. O cliente vê a diferença e decide se continua.

**O WhatsApp está instável.** A mensagem espera em uma fila e tenta de novo. O pedido já está salvo.

**A loja escolhe cores que não combinam.** O tema ajusta os textos para manter contraste mínimo de 4,5:1.

<sub>Node.js · TypeScript · Express · MongoDB · Redis · RabbitMQ · Socket.io · React · Vite · Tailwind CSS · Docker</sub>

Projeto próprio, em desenvolvimento e com código privado. A loja da imagem é uma demonstração. Mostro o sistema funcionando e explico as decisões em uma conversa.

## Atol

<p><img src="./images/atol.png" width="100%" alt="Atol aberto no macOS: agenda do dia e conversa com o Claude Code"></p>

Uma ilha no topo da tela do Mac. Fechada, é uma pílula discreta. Aberta, reúne conversa com IA, tarefas, agenda com Google Meet, timer com valor por hora e financeiro por cliente. A pessoa também cria as próprias ferramentas e automações, e comanda o Claude Code dali.

**Não rouba o foco.** A janela aparece sem tirar o cursor do programa em uso. Essa parte é nativa, em Rust.

**A IA age com limites.** Cada ação é validada, as delicadas pedem confirmação e o que ela muda pode ser desfeito.

**Dinheiro não se perde em arredondamento.** Os valores ficam em centavos inteiros, e mudar o preço da hora não altera o que já foi trabalhado.

<sub>Tauri · Rust · TypeScript · React · Zustand · SQLite · Vitest</sub>

Projeto próprio, que uso no dia a dia. Código privado.

## API Flow

<p><img src="./images/api-flow.png" width="100%" alt="API Flow com rotas, controller, service, model e banco de dados ligados em um desenho"></p>

Gerador visual de APIs. Você liga rotas, regras e banco em um desenho e baixa um zip com o projeto em Node.js e TypeScript, já separado em camadas e com documentação Swagger. Funciona com MongoDB e MySQL.

<sub>Next.js · TypeScript · React Flow · Express · MongoDB</sub>

Projeto próprio, com código privado.

## IA dentro do produto

**DinDinZap**, assistente de finanças pessoais no WhatsApp. A pessoa conta o gasto por texto, áudio ou foto do recibo. O áudio é transcrito, a imagem é lida e o modelo escolhe qual função da API executar. Também envia lembretes e gera relatórios em PDF.

<sub>Node.js · TypeScript · MongoDB · RabbitMQ · OpenAI · Evolution API · Asaas · Next.js</sub>

**MatchAI**, comparador de currículo e vaga. Primeiro a IA transforma o PDF em dados. Depois compara com a vaga, dá uma nota e mostra as palavras encontradas e as que faltam. Por fim, monta uma nova versão do currículo. Cada etapa responde em um formato fixo, que o sistema consegue ler.

<sub>Node.js · TypeScript · MongoDB · OpenAI · React · React PDF</sub>

Os dois são projetos próprios, com código privado.

## Código aberto

**[rtk-translate](https://github.com/vitor-nogueira-dev/rtk-translate)**, tradução para aplicações React. Mais de 6 mil downloads no [npm](https://www.npmjs.com/package/rtk-translate) desde 2023.

**[persist-pro](https://github.com/vitor-nogueira-dev/persist-pro)**, dados guardados no navegador com um hook de React. Mais de 6 mil downloads no [npm](https://www.npmjs.com/package/persist-pro) desde 2023.

**[dashboard-template](https://github.com/vitor-nogueira-dev/dashboard-template)**, modelo de painel com Next.js e shadcn/ui. [Ver demonstração](https://dashboard-template-onogueiradev.vercel.app)

## Onde trabalhei

**ChatLabel**, 2023 a 2024. Criei mais de 25 integrações para uma plataforma de atendimento. Cada uma era um aplicativo que abria dentro do sistema: o atendente consultava uma cobrança do Asaas, por exemplo, sem sair da conversa. Eu mesmo falava com os clientes para levantar o que precisavam.

**Grupo NFA**, 2024. Agentes de IA com LLMs e RAG em uma plataforma de atendimento, com Node.js, React e LangFlow.

**Trybe**, 2023 a 2024. Instrutor de back-end, em uma das 2 vagas disputadas por mais de 300 alunos. Monitorias ao vivo de Node.js, APIs REST e bancos de dados.

Curso Engenharia de Software, com conclusão prevista para dezembro de 2027.

## Como trabalho com IA

Uso agentes, principalmente o Claude Code, para planejar, escrever e revisar código. As regras, as prioridades e a decisão do que entra são minhas, e nada é aceito sem revisão e testes.
