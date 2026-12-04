# Manual do usuário do Synthesis

O Synthesis reúne relatos de atividades em um relatório executivo semanal, chamado de **Mosaico**. O gestor registra as atividades, a gerente organiza a coleta e publica o relatório, e o administrador técnico mantém os cadastros e acessos.

## Entrar na plataforma

1. Abra o endereço do Synthesis fornecido pela sua equipe. Em uma instalação local, acesse `http://localhost:3000`.
2. Informe o e-mail e a senha da sua conta e clique em **Entrar**. O menu lateral mostra as opções do seu perfil. No celular, use **Abrir menu**.
3. Clique no seu nome na parte inferior do menu para abrir **Meu perfil** e atualizar seu nome ou sua foto. Use o sino no topo da tela para consultar notificações e **Sair** para encerrar a sessão.

## Gestor

### Registrar uma atividade

1. No menu, abra **Nova atividade** e escolha **Ação ou evento realizado**, **Entrega ou marco concluído** ou **Atendimento ou articulação**. Uma visita técnica a produtores, por exemplo, pode ser registrada em **Ação ou evento realizado**.
2. Responda às perguntas obrigatórias. Em **Quando e onde?**, informe o local e uma data dentro do período de coleta.
3. Em **Revise o texto gerado**, confira o título, o público beneficiado, a descrição e o resultado. Ajuste o texto conforme necessário e confira a prévia. Se mudar as respostas do formulário e quiser gerar o texto novamente, use **Atualizar texto a partir das respostas**.
4. Anexe a **Foto principal**. Use JPG, PNG ou WebP, com até 5 MB por arquivo. É possível incluir fotos adicionais na seção opcional, até 10 fotos e 25 MB no total.
5. Se necessário, abra **Adicionar evidência, próximo passo ou informações de apoio (opcional)**. Use **Notas para consulta** para informações que devem ficar no relato original. Essas notas ficam fora do relatório publicado.
6. Clique em **Salvar atividade**. Para confirmar o registro, localize o título em **Relatos**.

### Corrigir um relato

Em **Relatos**, abra a atividade, clique em **Editar meu relato**, faça as correções e clique em **Salvar alterações**. A opção aparece nos seus próprios relatos enquanto o ciclo estiver aberto ou reaberto. Se a coleta estiver encerrada, solicite à gerente a reabertura do ciclo.

## Gerente

### Organizar a coleta semanal

1. Abra **Mosaico → Ciclos semanais** e clique em **Abrir novo ciclo**.
2. Preencha **Nome do ciclo**, **Início**, **Fim** e **Prazo para envio**. Informe um prazo futuro dentro do período e confirme em **Abrir ciclo**.
3. Use **Ajustar prazo** para corrigir a data ou hora limite. Ao final da coleta, clique em **Encerrar coleta** e confirme. A seleção editorial continua disponível após o encerramento.
4. Para retomar a coleta de um ciclo encerrado, clique em **Reabrir**, informe a justificativa e o novo prazo e clique em **Reabrir ciclo**. Só pode haver um ciclo ativo por vez.

### Montar e publicar o relatório

1. Abra **Mosaico → Seleção editorial**, selecione o ciclo, marque os relatos que devem entrar no relatório e clique em **Gerar rascunho com … atividades**.
2. No editor, preencha a **Leitura executiva da semana**. Revise os cards de cada área e ajuste os textos, as fotos e a ordem de apresentação. As edições dos cards preservam os relatos originais.
3. Revise as pendências no topo do editor. Registre a evidência de cada destaque, o pedido de cada decisão e o responsável e prazo de cada próximo passo, quando aplicável.
4. Abra **Pré-visualização** e confira o briefing e as seções por área. Volte ao editor, aguarde o salvamento e clique em **Gerar nova versão**. Cada PDF gerado fica guardado com seu próprio número de versão.

Se precisar mudar a seleção antes do primeiro PDF, abra **Mosaico → Visão geral**, clique em **Reabrir seleção**, ajuste os relatos e use **Atualizar rascunho com … atividades**.

### Baixar e entregar o PDF

1. Abra **Mosaico → Histórico e PDFs** e encontre o relatório pelo ciclo.
2. Clique em **Baixar PDF** para obter a versão mais recente. Para baixar uma versão anterior, abra **Visualizar**, localize a versão em **Versões de PDF** e clique em **Baixar**.
3. Para enviar a versão mais recente, abra **Visualizar** e use **Baixar PDF para entrega** e **Copiar mensagem**. Cole a mensagem e anexe o arquivo no canal institucional autorizado.

## Administrador técnico

1. Abra **Administração → Áreas**. Use **Novo cadastro** para cadastrar uma área ou edite a existente. Confira se ela está ativa antes de vinculá-la a um gestor.
2. Em **Administração → Usuários**, clique em **Novo cadastro**. Preencha **Nome**, **E-mail**, **Perfil** e **Senha**. Para o perfil **Gestor**, selecione também a **Área**. Mantenha **Ativo** marcado para liberar o acesso e clique em **Salvar**.
3. Para redefinir uma senha ou desativar uma conta, localize a pessoa, abra a edição e salve a alteração. Ao editar outros campos, deixe **Senha** em branco para preservar a senha atual.
4. Use **Ciclos e prazos** para administrar os períodos de coleta e **Auditoria** para consultar eventos administrativos. Grupos e permissões técnicas ficam em **Ferramentas avançadas** e exigem acesso de superusuário para alteração.

## Se algo impedir o uso

- **O menu esperado não aparece.** Confira o perfil exibido abaixo do seu nome. Se precisar de outro acesso, fale com o administrador.
- **Não consigo salvar a atividade.** Confira o ciclo ativo, a data da atividade e os campos sinalizados. Se o erro indicar a foto, verifique o formato e os limites de tamanho.
- **Gerar nova versão está desabilitado.** Confira se há pelo menos um card ativo, conclua a seleção se estiver em revisão e resolva as pendências exibidas no editor.

Para instalar e executar a interface localmente, consulte o [README do frontend](README.md).
