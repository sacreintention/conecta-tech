# Questões de Git e GitHub

Respostas de referência preparadas com apoio do ChatGPT. Use-as para conferir os conceitos e escreva a versão final com suas palavras.

## 1. Por que usar Git em vez de cópias com nomes diferentes?

Com cópias como `site_final2.html` e `site_final3.html`, fica fácil confundir qual arquivo está valendo e difícil saber o que mudou. Acabam aparecendo várias cópias do mesmo conteúdo. Com o Git posso **comparar versões** e ver exatamente o que mudou, **recuperar uma versão anterior** se aparecer um erro e **colaborar** usando branches para integrar mudanças de forma organizada.

## 2. Qual é a diferença entre Git e GitHub?

Git é a ferramenta que registra as alterações e mantém o histórico em um repositório. GitHub é uma plataforma online que hospeda repositórios e oferece recursos de colaboração, como Pull Requests. Posso usar Git sem GitHub porque a ferramenta consegue criar commits, branches e mostrar o histórico mesmo sem conexão à internet.

## 3. Como melhorar as mensagens de commit? O que é a staging area?

- `update` → **Adiciona cards de Programação, Redes e Dados**.
- `mudanças` → **Adiciona roteiro de atividades e rodapé**.

A *staging area* é como a bandeja de uma entrega. Durante o trabalho, faço várias alterações. Com `git add`, escolho quais alterações vão para a bandeja. O `git commit` registra o que está nela naquele momento. Se eu editar um arquivo depois do `git add`, preciso adicionar suas mudanças mais recentes para incluí-las nesse commit.

## 4. Como resolver um conflito na mesma linha do CSS?

Quando duas branches dão conteúdos diferentes à mesma linha, o Git pode abrir um conflito no merge e marcar as duas versões no arquivo. Eu compararia as intenções das mudanças e decidiria qual manter ou como combinar as duas. Depois, removeria os marcadores, testaria a página no navegador, adicionaria o CSS resolvido com `git add style.css` e concluiria o merge com um commit.

## 5. Basta apagar do repositório um arquivo que tinha uma senha?

Apagar o arquivo cria uma nova versão. A senha ainda pode estar em versões anteriores e alguém já pode ter copiado o valor. A primeira ação é **revogar ou trocar a senha imediatamente** e avisar quem administra o serviço para revisar acessos. O responsável pelo repositório também pode coordenar a limpeza do histórico e de cópias que controla. Para evitar novos vazamentos, a aplicação deve ler segredos de uma variável de ambiente ou de um gerenciador de segredos.

## 6. Como uma equipe lançaria uma funcionalidade com segurança?

A equipe criaria uma branch para fazer as mudanças e manteria a `main` estável. Quando a funcionalidade estivesse pronta, abriria um Pull Request. Outras pessoas revisariam o código e os testes automáticos verificariam se os fluxos que já existem continuam funcionando. Com a revisão aprovada e os testes passando, a equipe integraria a branch e acompanharia o lançamento para agir se aparecesse algum problema.
