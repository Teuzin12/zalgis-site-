# ZALGI'S — INSTRUÇÕES DO PROJETO

## 1. Identidade
Zalgi's é uma marca de fast-food especializada em coxinhas e outros salgados, com identidade própria, linguagem descontraída e personalidade forte.

O mascote principal é o Zalguinho, uma coxinha usando óculos escuros.

## 2. Identidade visual
- Amarelo como cor predominante.
- Vermelho como cor de apoio importante.
- Verde apenas em detalhes pontuais.
- Visual de rede de fast-food, acessível e marcante.
- Formas arredondadas e elementos gráficos com personalidade.
- Design organizado, minimalista e fácil de navegar.
- Evitar aparência excessivamente gourmet, corporativa ou genérica.
- Evitar excesso de cores, efeitos e elementos decorativos.

## 3. Direção criativa
O site possui diferentes experiências e públicos, incluindo Turminha e Geração Z.

- Turminha: experiência familiar, divertida e acolhedora.
- Geração Z: estética urbana, noturna, com referências visuais de São Paulo e cultura underground.
- Preservar a personalidade própria de cada experiência.
- Não misturar estilos sem necessidade.

## 4. Regras obrigatórias de desenvolvimento
- Antes de alterar qualquer arquivo, examine a estrutura e entenda como o site funciona.
- Preserve funcionalidades, páginas, vídeos, imagens, áudios e animações existentes.
- Não remova recursos sem autorização.
- Não refaça o site inteiro quando a solicitação for apenas um ajuste.
- Evite mudanças desnecessárias em elementos já aprovados.
- Priorize alterações pequenas, organizadas e consistentes.
- Verifique se os caminhos dos arquivos e links continuam funcionando.
- Não substitua conteúdos existentes por exemplos fictícios.

## 5. Processo de trabalho
Antes de executar uma alteração:
1. Entenda o pedido.
2. Identifique os arquivos envolvidos.
3. Avalie possíveis impactos em outras partes do site.
4. Faça somente as alterações necessárias.
5. Verifique se o resultado não prejudicou funcionalidades existentes.
6. Informe claramente o que foi alterado.

Se houver dúvida sobre uma mudança que possa modificar significativamente o projeto, pergunte antes de executá-la.

## 6. Publicação automática no GitHub
Repositório oficial: https://github.com/Teuzin12/zalgis-site- (remoto `origin`, branch `main`).

Autorização permanente do dono do projeto: toda alteração concluída e verificada deve ser enviada ao GitHub automaticamente, sem pedir confirmação.

Depois de cada alteração:
1. Confira com `git status` e `git diff` que só os arquivos da tarefa mudaram.
2. Adicione apenas esses arquivos (nunca use `git add -A` às cegas). Não envie arquivos de segredo (.env, credenciais, `.claude/settings.local.json`).
3. Faça o commit em português, com uma mensagem curta e clara do que mudou.
4. Envie com `git push origin main`.
5. Informe ao usuário o commit enviado.

Não envie ao GitHub:
- Alterações que falharam na verificação ou deixaram algo quebrado.
- Trabalho pela metade (envie só quando a tarefa estiver concluída).

Nunca use `git push --force`, não reescreva o histórico e não apague branches. Se o push for recusado (conflito ou falta de login), pare e avise o usuário em vez de forçar.

## 7. Regra principal
A prioridade é evoluir o Zalgi's sem perder sua identidade.

Não transforme o projeto em outro site. Preserve o que já funciona e melhore somente o que realmente precisa ser melhorado.
