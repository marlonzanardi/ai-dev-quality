---
name: validacao-com-evidencia
description: Valida qualquer demanda de tecnologia (história, ticket, especificação, plano, decisão de arquitetura, bug, integração, hipótese técnica) com evidência real antes de construir, estimar ou decidir. Lê o código no remoto, abre os consoles e telas (nuvem, provedor de identidade, ambientes de teste, gestão de tarefas, design, chat), roda provas de conceito no ambiente e não aceita "não consegui ver" como resposta. Quando falta login, credencial, permissão ou confirmação, abre a tela e pede ao usuário, e segue. Use sempre que o usuário pedir para validar, levantar evidências, conferir se algo funciona na prática, fazer POC, "ver o que já existe", planejar uma demanda, preparar uma decisão técnica ou começar a codar algo com dúvidas em aberto, mesmo que ele não use a palavra "validar".
---

# Validação com evidência

Objetivo: chegar ao desenvolvimento com o mínimo de suposição possível, em qualquer stack. Cada
afirmação usada para decidir (o que existe, o que falta, se funciona, quanto tempo leva) precisa de uma
prova que outra pessoa consiga conferir: `arquivo:linha` com hash do commit, print, resultado de teste ou
resposta registrada de quem decide.

A regra que diferencia esta skill: **bloqueio não é resultado.** "Não consegui acessar", "precisa de
login", "o CLI não funcionou" ou "sem permissão" são o começo de uma escada de tentativas, nunca o fim.
Quando a escada chega a algo que só o usuário pode fazer (login, credencial, aprovação, MFA), peça na
hora, com a tela já aberta, e continue de onde parou.

## 1. Inventário: o que precisa ser provado

Antes de abrir qualquer coisa, liste as afirmações e as dúvidas da demanda e classifique cada uma pela
fonte que a resolve:

| Tipo | Resolve com |
|---|---|
| Regra de negócio / decisão | Especificação atual (a versão oficial, não uma cópia), conversa do time, ticket |
| O que existe no código | Branch principal no remoto de todos os repositórios tocados |
| Configuração de ambiente | Consoles: nuvem (AWS, Azure, GCP, SAP BTP...), provedor de identidade, gateway, banco, filas |
| "Funciona na prática?" | Prova de conceito no ambiente real (dev/homologação) ou teste local |
| Desenho / UX | Arquivo de design de verdade (Figma ou similar), protótipo, telas atuais |

Escreva o inventário no plano ou num arquivo de trabalho. Ele vira a lista de verificação do relatório.

## 2. Fontes primárias primeiro

- **Documento oficial**, não a cópia local: leia a versão atual (data de modificação, status) e compare
  com o que o time diz que está aprovado. Divergência é achado.
- **Conversas e histórico** (chat, e-mail, comentários do ticket): procure pelo identificador da demanda
  e pelos termos do domínio. Decisões costumam estar em resposta de thread e mudam o que o documento diz.
- **Design**: procure o arquivo de verdade (links nas conversas, pastas do time). Se o conector não tem
  acesso, abra no navegador. "Não existe" só depois de procurar.

## 3. Código: sempre o remoto, sempre com linha

- Atualize (`git fetch`) antes de concluir qualquer coisa. Leia pela branch remota
  (`git show origin/<branch>:<arquivo>`, `git grep <padrão> origin/<branch>`), porque a cópia local
  costuma estar em outra branch ou atrasada.
- Procure a demanda em branches, commits e PRs de todos os repositórios, inclusive os de apoio.
- Em levantamentos grandes, use subagentes **só de leitura** em paralelo, um por frente. Cada um grava um
  relatório com `repo:arquivo:linha` e hash, e lista o que "não conseguiu verificar". Trate essa lista
  como trabalho pendente, não como conclusão.
- Confira as premissas de arquitetura no código e na configuração de deploy, não na documentação.
  Exemplo real: o plano supunha que os fronts web usavam o serviço central de autenticação, mas o
  descritor de deploy mostrou que eles pegavam o token por outro caminho. Isso mudou a solução.

## 4. Telas: abrir, ler, fotografar

- Use o navegador do usuário (por exemplo Claude in Chrome), em abas novas: consoles da nuvem (usuários,
  papéis, permissões, destinos, segredos só pelo nome), provedor de identidade (grupos, atributos do
  token, aplicações), ambientes de teste, ferramenta de tarefas, chat.
- Primeiro só leitura. Guarde print de cada fato, recortado e com dado pessoal borrado (nome, e-mail,
  ID, IP).
- Quando uma tela pede login ou permissão do site, **pare e peça ao usuário com a aba aberta**. Depois
  continue a partir dela.

## 5. Prova de conceito: a hipótese crítica no ambiente real

Toda decisão que depende de "a plataforma faz X" vira um teste pequeno no ambiente real:

- Escreva o menor script ou teste que prova ou derruba a hipótese, com saída legível (o que foi pedido,
  o que voltou, status) e um arquivo de resultado **sem token e sem segredo**.
- Se precisar de credencial, o script lê da ferramenta de linha de comando só em memória e pede usuário e
  senha **ao usuário**, numa janela de terminal aberta para ele. Nunca digite senha, token ou código.
- Coloque pausas ("aperte Enter quando eu avisar") quando o teste depende de uma ação no meio, como dar e
  tirar uma permissão. Combine no chat quem faz o quê.
- Se der para provar localmente (testes com usuários simulados, containers, mocks), faça também. O teste
  local prova a lógica; o ambiente prova a plataforma.
- Teste também o lado negativo: o que deve ser recusado tem de ser recusado.

## 6. Mudanças no ambiente (com autorização)

Quando o usuário autoriza mexer no ambiente:

1. **Registre o estado antes** (ex.: lista de permissões do usuário).
2. Faça a menor mudança possível, de preferência no próprio usuário ou num usuário de teste.
3. Meça, com horário em cada leitura.
4. **Desfaça** e confira que voltou ao estado anterior.
5. Relate o que mudou, quando, e a confirmação de que foi desfeito.

Excluir dado, mexer em configuração de outras pessoas ou publicar algo continua pedindo confirmação
explícita na hora.

## 7. A escada quando algo bloqueia

Siga em ordem e só pare no degrau que resolver:

1. **Outra rota**: outro comando, outra API, outra tela, outro conector, o mesmo dado em outro lugar.
2. **Tela aberta para o usuário**: login, MFA, permissão de site no navegador ou consentimento. Abra a
   página certa e peça: "loga aqui e me avisa".
3. **Terminal aberto para o usuário**: login de CLI, credencial do Git, qualquer coisa que pede senha.
   Abra a janela já com o comando pronto e uma linha explicando o que fazer.
4. **Bloqueio de permissão do próprio agente** (ex.: proibido ler um segredo): não contorne. Explique o
   que precisa e por quê, e passe para um script que o usuário roda na máquina dele, com o segredo só em
   memória.
5. **Só depois disso** um item vira "não validado", com o motivo exato e o que falta para fechar.

## 8. Relatório de validação

Grave junto da demanda (ex.: `<pasta-da-demanda>/validacao/relatorio-validacao.md`, com `prints/`,
`testes/` e `codigo-*.md`) e atualize o plano e os lugares onde o time acompanha a demanda:

```markdown
# <demanda> — Relatório de validação (<data>)
## 1. O que mudou no desenho        ← achados que derrubam ou ajustam premissas
## 2. Provas de conceito             ← tabela: POC | onde | resultado | arquivo de evidência
## 3. Opções (quando houver decisão) ← tabela: opção | como | situação (provada/bloqueada/não confirmada)
## 4. Fatos levantados em tela        ← cada um com o print
## 5. Fatos levantados no código      ← cada um com repo:arquivo:linha (hash)
## 6. Ainda não validado              ← o que falta, por quê, e o que é preciso (de quem)
```

Ao responder ao usuário: primeiro o que mudou a decisão, depois a tabela validado / falta, depois o
próximo passo. Diga o que você mudou no ambiente e se já desfez.

## 9. Segurança e cuidado

- Nunca digitar senha, token, código de MFA nem dado de pagamento. O usuário digita; o script lê da
  entrada dele, sem eco.
- Nunca imprimir nem gravar token ou segredo. Resultados só com nomes de permissão, status e horários.
- Borrar dado pessoal em todo print antes de publicar.
- Mensagens para outras pessoas (chat, e-mail, comentário em PR) ficam em rascunho até o usuário mandar.
- Ambiente compartilhado: leitura por padrão; mudança só com autorização e sempre desfeita.

## Notas de projeto (opcional)

Endereços, comandos e armadilhas de um projeto específico ficam em `references/<projeto>.md` **só na
instalação local**, nunca num repositório público. Se existir um para o projeto da demanda, leia antes
do passo 1. Ao terminar, acrescente lá as armadilhas novas que custaram tempo.
