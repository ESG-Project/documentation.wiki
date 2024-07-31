# Padrão de Relatório de Bug

Este documento define a estrutura e as informações necessárias para relatar um bug de forma clara e eficaz. Seguir esse padrão ajuda a garantir que todos os detalhes necessários sejam fornecidos, facilitando a reprodução e a correção do problema.

## Estrutura do Relatório de Bug

```
Título: [Breve descrição do problema]

## Descrição
[Descrição detalhada do bug, incluindo o comportamento esperado e o comportamento observado]

## Passos para Reproduzir
[Instruções passo a passo para reproduzir o bug]

1. [Primeiro passo]
2. [Segundo passo]
3. [Terceiro passo]
...

## Ambiente
[Informações sobre o ambiente onde o bug foi encontrado]

- Sistema Operacional: [ex: Windows 10, macOS Catalina]
- Navegador (se aplicável): [ex: Chrome 91, Firefox 89]
- Versão do Software: [ex: 1.0.0]
- Outros detalhes relevantes: [ex: Resolução de tela, Configurações específicas]

## Evidências
[Anexar screenshots, vídeos ou logs que ajudem a entender o problema]

- Screenshot: [Link ou imagem]
- Vídeo: [Link para vídeo]
- Logs: [Anexar ou incluir trecho de log relevante]

## Prioridade
[Classificar a prioridade do bug]

- [ ] Alta
- [ ] Média
- [ ] Baixa

## Informações Adicionais
[Qualquer outra informação que possa ser útil para entender e resolver o bug]

---

## Exemplo de Relatório de Bug

### Título: Formulário de Registro não valida campo de e-mail corretamente

## Descrição
Ao tentar registrar um novo usuário, o campo de e-mail não está validando endereços de e-mail com o formato correto. Espera-se que o sistema não permita e-mails com formatação incorreta, mas está aceitando e-mails sem "@" e domínio.

## Passos para Reproduzir

1. Acessar a página de registro.
2. Inserir um e-mail inválido, por exemplo, "usuariosemarroba".
3. Clicar no botão de registro.

## Ambiente

- Sistema Operacional: Windows 10
- Navegador: Chrome 91
- Versão do Software: 1.0.0
- Outros detalhes relevantes: Resolução de tela 1920x1080

## Evidências

- Screenshot: [![Erro de Validação](link-para-screenshot)]
- Vídeo: [Link para vídeo]

## Prioridade

- [X] Alta
- [ ] Média
- [ ] Baixa

## Informações Adicionais
O problema foi observado após a última atualização do sistema. Antes, a validação funcionava corretamente.

---

Seguindo essas diretrizes, você garante que os bugs sejam relatados de forma clara e completa, facilitando a vida dos desenvolvedores e melhorando a qualidade do software.