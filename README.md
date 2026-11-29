# Bolhia: como as máquinas aprendem

Atividade interativa de introdução à Inteligência Artificial, em uma única página HTML. O aluno acompanha o **Bolhia**, um robô curioso que ainda não sabe nada, passa por seis mini-atividades e, no final, emite o seu **Cartão do Inventor de IA**.

## Objetivo da aula

> Sua missão de hoje é descobrir como as máquinas aprendem, de forma lúdica e divertida. Ao longo da aula, você vai conhecer o Bolhia, um robô curioso que ainda não sabe nada e precisa da sua ajuda para aprender. No final, você vai ter ensinado o Bolhia e conquistado o seu cartão de inventor.

Nesta aula, o aluno vai:

- Descobrir como uma máquina lê pistas nas palavras para entender um texto;
- Ensinar o Bolhia com exemplos e perceber como a qualidade do que ensinamos muda o que ele aprende;
- Entender como uma rede neural dá palpites, erra e vai melhorando com o treino;
- Ver como uma imagem pode nascer aos poucos, a partir do ruído;
- Perceber que, para o computador, uma imagem é uma tabela de números;
- Conhecer os agentes de IA, que cumprem missões, e entender por que precisam de limites e da nossa permissão;
- Conquistar um selo por atividade e emitir o cartão de inventor.

## As atividades

As atividades aparecem como abas, nesta ordem:

| # | Aba | O que o aluno faz | Ideia central |
|---|-----|-------------------|---------------|
| 1 | 💬 Robô leitor (PLN) | Lê uma frase e ensina o robô a responder | Computadores buscam pistas nas palavras, e podem errar |
| 2 | 🤖 Ensine o robô (ML) | Dá uma aula com exemplos e faz a prova | Máquinas aprendem com os exemplos que recebem |
| 3 | 🧠 Rede neural | Treina uma rede em 3D e acompanha a nota | Uma rede neural aprende ajustando suas ligações |
| 4 | 🎨 Robô artista | Gera uma imagem a partir do ruído e joga "o que está surgindo?" | Uma imagem pode surgir do ruído, passo a passo |
| 5 | 👁️ Robô observador | Pinta uma grade de 8×8 pixels e vê a tabela de números que o Bolhia recebe | Para o computador, uma imagem é uma tabela de números |
| 6 | 🧭 Robô agente | Dá uma missão ao robô, coloca obstáculos e autoriza a entrega | Agentes planejam e agem, com pessoas no controle |

O Bolhia aparece no topo da página. Ele se apresenta na primeira atividade, dá uma dica curta na primeira visita a cada aba, responde com uma dica quando o aluno clica nele e comemora quando um selo é conquistado.

## Selos e cartão do inventor

- Cada atividade vale **um selo**, conquistado ao cumprir a missão da aba (a lista de selos fica no fim da página).
- Com os **seis selos**, o cartão é liberado. O aluno escreve o próprio nome e, se quiser, o nome do(a) professor(a).
- O cartão é gerado como imagem e pode ser baixado. Se o download não funcionar (comum em alguns celulares), a página mostra um plano B: segurar o dedo sobre a imagem, ou clicar com o botão direito, e salvar.
- **Começar outro aluno** apaga os selos (pede uma segunda confirmação), para a mesma máquina ser usada por vários alunos.
- Os selos ficam salvos no navegador (`localStorage`), então sobrevivem a recarregar a página, mas não são compartilhados entre aparelhos.

## Como usar

1. Abra o arquivo `robo-das-frutas.html` em um navegador moderno (Chrome, Edge, Firefox ou Safari). Não precisa instalar nada.
2. Conecte-se à internet na primeira abertura: a página carrega o Three.js e as fontes pela internet (veja abaixo).
3. Para ir direto a uma atividade, use o endereço com `#`: `#pln`, `#robo`, `#rede`, `#imagem`, `#visao` ou `#agente`.

### Sugestão de roteiro (cerca de 50 minutos)

1. **Abertura (5 min):** leia a missão do dia e apresente o Bolhia.
2. **Atividades (6 × 5 a 7 min):** os alunos percorrem as abas na ordem, em duplas ou sozinhos.
3. **Fechamento (5 min):** cada aluno emite o cartão, e a turma conversa sobre o que mais surpreendeu.

Perguntas para a conversa final:

- Em que momento o Bolhia errou? Por quê?
- O que mudou quando vocês deram exemplos melhores?
- Por que o agente precisa da nossa permissão antes de entregar a missão?

## Personalização

- **Nome do mascote:** no código, procure por `const BOLHIA='Bolhia'` e troque o texto. O nome muda nas falas, no título do cartão e na frase "Com a ajuda de…". O título da página e o texto do topo ("Bolhia: como as máquinas aprendem") estão escritos direto no HTML e também precisam ser trocados.
- **Textos do cartão:** a lista `ROBOTS` define, para cada atividade, o ícone, o nome, a missão do selo e a frase que aparece no cartão.
- **Ordem das atividades:** é definida por `TABS`, pela lista `ROBOTS` e pela ordem dos botões em `<nav class="tabs">`. Mantenha as três iguais.

## Requisitos e limitações

- **Recursos externos:** o **Three.js** (r128, via cdnjs) desenha o Bolhia e a rede neural em 3D, e o **Google Fonts** fornece as fontes Baloo 2 e Nunito. Sem internet, a página continua funcionando, mas o Bolhia some e as fontes caem para as do sistema. Para uso totalmente offline, salve esses dois arquivos localmente e ajuste os endereços no HTML.
- **Simulações:** as atividades são simplificações didáticas. O Robô artista já "conhece" a imagem final e só a revela aos poucos, e o Robô observador usa uma grade de 8×8 em vez de milhões de pixels. Cada aba explica isso na própria página.
- **Navegador:** o 3D precisa de WebGL. Quem prefere menos movimento tem o Bolhia quase parado, porque a página respeita a configuração "reduzir movimento" do sistema.
- **Privacidade:** nada sai do aparelho. Não há contas, servidor nem câmera, e o nome digitado só aparece no cartão.

## Acessibilidade

- Navegação por teclado nas abas e na grade do Robô observador (setas para mover, Enter para pintar).
- Rótulos para leitores de tela nos botões, na grade e na tabela de números.
- Respeito à preferência de reduzir animações.

## Estrutura do projeto

Tudo está em um único arquivo, `robo-das-frutas.html`, com três partes: estilos (`<style>`), a estrutura das abas (HTML) e um único `<script>` com a lógica de cada atividade, o sistema de selos, o cartão e o mascote.
