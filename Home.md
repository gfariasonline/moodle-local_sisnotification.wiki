# SIS Notification — Tutorial de uso

O **SIS Notification** (`local_sisnotification`) adiciona a opção **Notificações** a cada curso do Moodle. Com ela, o professor cria **regras** que enviam uma mensagem automática aos alunos quando uma condição é atendida, por exemplo: *"aluno que não acessa o curso há 7 dias"*.

Este tutorial mostra, passo a passo, como criar, testar e acompanhar uma regra. As imagens foram feitas no Moodle 4.5, em português do Brasil, com um curso de demonstração.

**Índice**

1. [Antes de começar](#1-antes-de-começar)
2. [Abrir as notificações do curso](#2-abrir-as-notificações-do-curso)
3. [Criar uma regra](#3-criar-uma-regra)
4. [Escolher a condição](#4-escolher-a-condição)
5. [Escrever a mensagem e usar variáveis](#5-escrever-a-mensagem-e-usar-variáveis)
6. [Repetição e habilitação](#6-repetição-e-habilitação)
7. [Pausar, habilitar, editar e excluir](#7-pausar-habilitar-editar-e-excluir)
8. [Ver a prévia da mensagem](#8-ver-a-prévia-da-mensagem)
9. [Acompanhar o histórico de envios](#9-acompanhar-o-histórico-de-envios)
10. [O que o aluno recebe](#10-o-que-o-aluno-recebe)
11. [Dúvidas frequentes](#11-dúvidas-frequentes)

---

## 1. Antes de começar

- Você precisa da permissão **Gerenciar regras de notificação do curso** (`local/sisnotification:manage`). Por padrão, ela fica com professores com permissão de edição e gerentes. Em cursos com **grupos separados**, também é preciso a permissão `moodle/site:accessallgroups`, porque as regras valem para o curso inteiro.
- O **cron** do Moodle precisa estar funcionando: a verificação das regras roda a cada 5 minutos e o envio usa tarefas do próprio Moodle.
- Para regras de **conclusão** (do curso ou de uma atividade), ative o *rastreamento de conclusão* no curso.
- As mensagens usam o sistema de mensagens do Moodle. Se o administrador habilitou o e-mail como forma de envio, o aluno recebe também por e-mail.

## 2. Abrir as notificações do curso

Dentro do curso, abra o menu **Mais** e clique em **Notificações**.

![Menu Mais do curso com a opção Notificações em destaque](images/01-menu-curso.png)

A tela mostra as regras do curso. Quando ainda não há nenhuma, aparece a lista vazia, com os botões **Adicionar regra** e **Ver histórico**.

![Lista de regras vazia](images/02-lista-vazia.png)

## 3. Criar uma regra

Clique em **Adicionar regra**. O formulário já abre com **todas as seções expandidas** (Regra, Condição, Mensagem e Envio) e com uma **mensagem de exemplo** preenchida, que você pode usar como está ou alterar.

![Formulário de nova regra, com todas as seções abertas e mensagem de exemplo](images/03-nova-regra.png)

Preencha o **Nome da regra**. Ele aparece só para os professores e serve para identificar a regra na lista e no histórico.

![Formulário com o nome da regra preenchido](images/04-formulario-preenchido.png)

## 4. Escolher a condição

Em **Notificar alunos**, escolha quando a mensagem deve ser enviada:

| Condição | Quando a mensagem é enviada |
|---|---|
| **Que estão sem acessar o curso pelo período informado** | Inclui quem nunca entrou e quem deixou de voltar. Um novo acesso reinicia a contagem de inatividade. |
| **Que nunca acessaram o curso** | Somente quem não tem acesso registrado nem conclusão do curso. Entrar na plataforma não é entrar no curso. O primeiro acesso interrompe os convites. |
| **Que não concluíram o curso** | O curso continua incompleto depois do número de dias informado. |
| **Que não concluíram uma atividade** | Uma atividade escolhida continua incompleta. Aparece o campo **Atividade**, com as atividades do curso que têm conclusão habilitada. |
| **Que foram reprovados e ainda possuem tentativas disponíveis** | Selecione um **Questionário** do curso. O aluno precisa ter nota final abaixo da mínima e poder tentar de novo, mesmo se já concluiu o curso. Não exige rastreamento de conclusão. |

Em **Dias**, informe de 1 a 3650. Cada dia conta como um período de 24 horas.

![Exemplo do formulário anterior à versão 0.3.0, sem as duas novas opções](images/06-condicoes.png)

> **Importante:** vale a data mais recente entre início efetivo da inscrição, início do curso e ativação da regra. Para atividade incompleta, também se aguarda a primeira observação de disponibilidade. Pausar e retomar não zera o prazo nem o contador.

### Convite para o primeiro acesso

Escolha **Que nunca acessaram o curso**, informe **3** em **Dias** e revise o convite sugerido. Quem entrou uma única vez, mesmo há 90 dias, fica de fora. O Moodle pode apagar o último acesso ao cancelar a última inscrição. Se a pessoa for reinscrita e não restar registro de acesso nem de conclusão, ela poderá receber um novo convite. Os logs não são usados para reconstruir esse histórico.

### Nova tentativa de questionário

1. Confira a **Nota para aprovação** do item principal no livro de notas. Sem uma nota válida, não é possível ativar a regra. O plugin não altera a avaliação.
2. Selecione a condição de reprovação e escolha o **Questionário**. Outras atividades não aparecem nesse campo.
3. Defina os dias e o limite total. O prazo considera também o fim da tentativa, a disponibilização da nota e a liberação da próxima tentativa. Correção pendente, tentativa em andamento ou espera obrigatória impedem o envio. Valem as exceções individuais e de grupo.
4. Revise o modelo e a prévia. Aprovação ou esgotamento interrompem os lembretes. Se novas tentativas forem concedidas após o esgotamento observado, o prazo recomeça quando o sistema detectar a liberação. Uma nova reprovação também reinicia o prazo, sem zerar as mensagens já enviadas.

**Se não houver envio:** verifique se a nota está visível antes do encerramento. O cron não confirma senha, rede do aluno, Safe Exam Browser nem regras de acesso desconhecidas. Enquanto houver uma dessas exigências, o plugin não envia. Se uma restrição observada for retirada sem data de liberação registrada, o prazo começa quando a verificação detectar a disponibilidade. A contagem da prévia do questionário examina apenas quem tem tentativa real finalizada.

**Exemplo:** dois módulos têm seis vídeos e uma avaliação cada, com certificados independentes. Só o Módulo I conta para concluir o curso. Use o convite de 3 dias, a regra de curso incompleto de 7 dias e a de atividade incompleta para um vídeo. Na avaliação do Módulo II, com duas tentativas, maior nota e mínima 7/10, quem tirar 5 na primeira pode receber um lembrete mesmo após concluir o curso. Com 7 ou mais, ou após a segunda reprovação, não recebe. Não é necessário mudar os certificados.

**Evite duplicidade:** se o questionário exige aprovação para conclusão, uma reprovação pode atender também à regra de atividade incompleta. Prefira uma única regra para esse questionário. Inatividade também pode alcançar quem nunca entrou. As regras são independentes: espaçar prazos não elimina a sobreposição.

## 5. Escrever a mensagem e usar variáveis

Preencha o **Assunto** e a **Mensagem**. Nos dois campos você pode usar variáveis, que são trocadas pelos dados de cada aluno:

| Variável | O que mostra |
|---|---|
| `{firstname}` | Primeiro nome do aluno |
| `{fullname}` | Nome completo do aluno |
| `{coursename}` | Nome do curso |
| `{courseurl}` | Endereço do curso |
| `{days}` | Número de dias da regra |
| `{activityname}` | Nome da atividade (só em regras de atividade) |
| `{activityurl}` | Endereço da atividade (só em regras de atividade) |

Exemplo de mensagem:

```
Assunto: Sentimos sua falta, {firstname}

Olá, {fullname},
Percebemos que você não acessa {coursename} há {days} dias.
Volte e continue de onde parou: {courseurl}
```

Variáveis desconhecidas, como `{username}`, são recusadas ao salvar. Imagens e anexos não são aceitos na mensagem.

## 6. Repetição e habilitação

Na seção **Envio**:

- **Repetir a cada (dias):** use `0` para enviar **uma única vez**. Com um número maior, a mensagem é enviada de novo após esse período, enquanto o aluno continuar atendendo à condição.
- **Máximo de mensagens por aluno:** aparece quando há repetição. Define quantas mensagens um aluno pode receber no total (de 1 a 10), contando a primeira.
- **Habilitar a regra:** vem **marcada por padrão**. Com ela marcada, a regra começa a valer assim que você salvar. Desmarque para salvar a regra **pausada** e habilitá-la depois.

Clique em **Salvar mudanças**. A regra aparece na lista, com a situação **Habilitada**.

![Regra criada e habilitada na lista de regras](images/05-regra-criada.png)

## 7. Pausar, habilitar, editar e excluir

Na coluna **Ações** da lista:

![Lista de regras com as ações Pausar, Editar, Prévia e Excluir](images/10-lista-regras.png)

- **Pausar / Habilitar:** pausar cancela as mensagens que ainda aguardavam envio. Ao habilitar de novo, a regra continua de onde estava.
- **Editar:** o texto da mensagem e as opções de envio podem ser alterados a qualquer momento, sem perder a contagem. A **condição, os dias e a atividade** só podem ser alterados com a regra **pausada**, e marcando a opção **Reiniciar o ciclo**: isso zera os contadores e cancela as mensagens pendentes.
- **Prévia:** mostra como a mensagem ficará (próxima seção).
- **Excluir:** pede confirmação e apaga também o histórico de envios da regra.

## 8. Ver a prévia da mensagem

Clique em **Prévia**. A página mostra o assunto e a mensagem **com as variáveis preenchidas com os seus próprios dados**, e informa qual curso e qual usuário foram usados. **Nada é enviado.**

![Prévia da mensagem com o curso e o usuário usados](images/07-previa.png)

Use **Contar alunos elegíveis** para estimar o público. Nas duas novas condições, a prévia verifica também o primeiro acesso ou a situação do questionário, sem descontar prazos e mensagens já enviadas. Nas três anteriores, mantém a contagem geral de participantes aptos. A contagem pode ser parcial em cursos grandes e não agenda mensagens.

![Resultado da contagem de alunos elegíveis](images/08-previa-contagem.png)

## 9. Acompanhar o histórico de envios

Em **Ver histórico** você vê os envios feitos aos alunos do curso (o conteúdo das mensagens não é exibido). É possível filtrar por regra e por situação. Para ver o histórico é preciso a permissão `local/sisnotification:viewhistory`; em cursos com grupos separados, cada professor vê apenas os alunos dos seus grupos.

![Histórico de notificações](images/09-historico.png)

Situações possíveis:

| Situação | Significado |
|---|---|
| **Aguardando** | Agendada, ainda não enviada. |
| **Em processamento** | Está sendo enviada agora. |
| **Aceita** | O sistema de mensagens do Moodle aceitou a mensagem. **Não confirma** que o aluno recebeu ou leu. |
| **Cancelada** | Não foi enviada. A coluna **Motivo** explica o porquê (regra pausada, aluno voltou a acessar, atividade concluída, inscrição suspensa etc.). |
| **Incerta** | O Moodle não confirmou se a mensagem foi aceita. Ela **não é reenviada automaticamente**; verifique o caso antes de tomar outra ação. Se o Moodle lançar um erro ao enviar, o sistema tenta de novo até 3 vezes, com intervalo crescente, antes de marcar a mensagem como incerta. |

Os envios **aceitos e cancelados** são mantidos por 180 dias por padrão; o administrador pode mudar esse prazo nas configurações do plugin. Os envios **incertos**, **aguardando** e **em processamento** não são apagados por esse prazo.

## 10. O que o aluno recebe

O aluno recebe a mensagem no sino de notificações do Moodle e, se o e-mail estiver habilitado nas preferências dele e no site, também por e-mail:

![E-mail recebido pelo aluno](images/11-email-recebido.png)

Só recebem a mensagem alunos com **conta ativa** e **inscrição ativa** no curso, dentro do período de validade. Cursos ocultos, ainda não iniciados ou encerrados não enviam lembretes.

## 11. Dúvidas frequentes

**A regra está habilitada, mas ninguém recebeu.**
Confira se o cron está rodando, se há alunos que realmente atendem à condição *depois* da habilitação (a contagem começa quando a regra é habilitada) e o motivo na coluna **Motivo** do histórico. Use **Contar alunos elegíveis** na prévia.

**O aluno voltou ao curso antes do envio. A mensagem sai mesmo assim?**
Não. A condição é conferida de novo antes do envio, e a mensagem é cancelada com o motivo "O aluno retornou antes do envio da notificação".

**Posso enviar a mesma regra várias vezes ao mesmo aluno?**
Sim: use **Repetir a cada (dias)** e **Máximo de mensagens**. Um aluno nunca recebe a mesma mensagem em duplicidade.

**Pausei uma regra. Perco a contagem?**
Não. Pausar mantém a data de ativação e os contadores; só as mensagens que ainda aguardavam envio são canceladas.

**Quero mudar os dias de uma regra já habilitada.**
Pause a regra, edite, marque **Reiniciar o ciclo** e habilite de novo.

**Excluí a atividade usada por uma regra. O que acontece?**
A regra é pausada automaticamente e o ciclo é reiniciado. As mensagens que aguardavam envio ficam como **Canceladas**, com o motivo "Atividade alvo excluída". Para voltar a usar a regra, edite-a, escolha outra atividade, marque **Reiniciar o ciclo** e habilite de novo.

**Desativei o rastreamento de conclusão do curso. Perco os ciclos dos alunos?**
Não. Enquanto a conclusão estiver desligada, as regras de conclusão (do curso ou de uma atividade) ficam em espera e nenhuma mensagem é enviada. Quando o rastreamento for religado, elas retomam sozinhas; as mensagens canceladas por esse motivo voltam a ser agendadas.

**O que acontece no backup e na restauração do curso?**
O backup guarda apenas a configuração. Na restauração, as regras voltam **desabilitadas** e as atividades são remapeadas. Ao reiniciar um curso, as regras são pausadas e os ciclos dos alunos são limpos.

---

Dúvidas e problemas: abra uma *issue* no repositório. Plugin licenciado sob GPL v3 ou posterior.
