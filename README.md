# Automação de documentos e contratos de cessão de crédito

**Estudo de caso** · Google Apps Script · Google Docs, Drive, Sheets e Gmail · código privado

Sou responsável pela área de tecnologia de uma empresa de crédito judicial, onde atuo como PO e criei as regras de negócio da operação desde o início. Além de definir o produto, construo soluções de ponta a ponta sozinha, com desenvolvimento assistido por IA e ferramentas nativas do Google Workspace. Esta ferramenta é um exemplo: com ela, a equipe comercial cria formulários padronizados para solicitar dados e documentos dos clientes (cedentes) e gera automaticamente os termos e contratos de cessão. Depois de validado no uso diário, o fluxo virou a referência que o time de desenvolvimento usou para reimplementá-lo na plataforma da empresa.

## O problema

Para comprar um crédito judicial, a empresa precisa de um contrato de cessão assinado pelos **cedentes** (partes e advogados do processo). Antes, isso era feito de forma manual:

- o negociador pedia dados e documentos por e-mail ou aplicativo de mensagem;
- os arquivos chegavam espalhados, incompletos ou fora do padrão;
- os dados eram preenchidos em um modelo do contrato e declaração de cessão, campo por campo;
- dados pessoais e documentos dos clientes circulavam por canais sem controle, o que era um risco à segurança das informações.

## O fluxo

```mermaid
flowchart LR
    A[Negociador busca o processo] --> B[Monta a lista de cedentes]
    B --> C[Sistema envia um link exclusivo por e-mail]
    C --> D[Cliente preenche dados e envia documentos no portal]
    D --> E[PDF-resumo gerado e jurídico avisado]
    E --> F[Negociador gera contrato e declaração]
    F --> G[Documentos prontos no Drive]
```

1. **Buscar o processo:** o negociador digita o número do processo. A ferramenta consulta o sistema de gestão da empresa e traz os dados do processo e das partes.
2. **Montar os cedentes:** ele escolhe quem vai assinar, puxando as partes e advogados direto do processo, também sendo possível inserir outras partes manualmente, como interveniente anuente, por exemplo, que não é parte do processo, mas precisa assinar os documentos de cessão. A regra de negócio já classifica cada cedente como parte, advogado ou interveniente anuente e esta já traz a lista padronizada de documentos necessários daquele tipo de cedente. O negociador só ajusta o que for exceção: torna um documento opcional ou pede um extra para um caso específico.
3. **Enviar o link:** cada coleta ganha um link exclusivo, enviado por e-mail ao cliente.
4. **Portal do cliente:** o cliente abre o link, preenche os dados de qualificação, os dados bancários e faz upload dos documentos necessários, tudo numa página só.
5. **Resumo e aviso:** ao enviar, um PDF-resumo é gerado automaticamente, os arquivos vão para o Drive e a equipe jurídica recebe um e-mail avisando que um novo processo está em vias de aquisição.
6. **Gerar os documentos:** o time jurídico localiza o cadastro concluído, confere os documentos recebidos e gera, num clique, o contrato e a declaração de cessão, a partir de modelos no formato Google Docs.
7. **Gestão:** um painel permite localizar cadastros, corrigir dados preenchidos e gerar de novo o PDF-resumo, sem refazer o fluxo.

## Como a ferramenta consulta o sistema de gestão (API)

A etapa 1 é a que mais economiza trabalho: em vez de o negociador copiar os dados do processo, a ferramenta busca tudo no sistema de gestão da empresa por uma API autenticada.

```mermaid
sequenceDiagram
    participant N as Painel do negociador
    participant A as Apps Script
    participant C as Cache do script
    participant S as API do sistema de gestão

    N->>A: número do processo
    A->>A: tira a pontuação do número
    A->>C: já existe um token válido?
    alt não existe
        A->>S: login (usuário + senha guardada nas propriedades do script)
        S-->>A: token de acesso
        A->>C: guarda o token por 50 minutos
    end
    A->>S: 1. análise do processo (só se estiver concluída)
    A->>S: 2. parte devedora
    A->>S: 3. cedentes e valor de cada um
    S-->>A: dados
    A-->>N: processo, vara, tribunal, devedor e lista sugerida de cedentes
```

**O que acontece em cada passo:**

1. **Login com token em cache.** A ferramenta faz login na API uma vez e guarda o token de acesso por 50 minutos. Nesse intervalo, as buscas seguintes não precisam autenticar de novo. A senha nunca aparece no código: fica nas propriedades do script, um cofre do próprio Google Apps Script.
2. **Trava de processo.** A primeira consulta só aceita processos cuja análise interna já foi concluída. Se não houver, o negociador recebe uma mensagem clara ("nenhuma análise concluída para este processo") em vez de começar uma coleta que não deveria existir.
3. **Três consultas, um resultado.** Os dados do processo, a parte devedora e a lista de cedentes vêm de consultas separadas. A ferramenta junta tudo num único pacote que preenche o painel.
4. **Sugestão, não imposição.** Os cedentes encontrados aparecem como uma lista sugerida. O negociador confirma, remove ou adiciona alguém à mão, porque o cadastro do sistema nem sempre está completo.
5. **Erros que dizem o que fazer.** Se o login falhar ou a senha não estiver configurada, a mensagem diz exatamente o que falta, em vez de um erro genérico.

## Telas

> Telas do sistema em uso. Nomes de pessoas e números de processo foram cobertos.

**Lado do negociador**

| | |
|---|---|
| ![Menu principal do negociador](docs/telas/01-menu.png) | ![Seleção de cedentes vindos do processo](docs/telas/02-selecionar-cedentes.png) |
| **Menu:** iniciar coleta, gerar documento ou acessar a gestão | **Cedentes sugeridos:** partes e advogados que vieram do sistema de gestão |
| ![Resumo da operação e documentos por cedente](docs/telas/03-configurar-cedentes.png) | ![Coleta enviada](docs/telas/04-envio-concluido.png) |
| **Resumo e documentos:** dados do processo preenchidos sozinhos; a lista de documentos vem padronizada pelo tipo de cedente, e o negociador só ajusta as exceções | **Envio:** formulário configurado e e-mail disparado ao cliente |

**Lado do cliente**

| | |
|---|---|
| ![E-mail recebido pelo cliente](docs/telas/05-email-cliente.png) | ![Portal do cliente](docs/telas/06-portal.png) |
| **E-mail:** resumo da cessão e link exclusivo para o portal | **Portal:** dados de qualificação e só os documentos pedidos para aquele cedente, numa página |
| ![Envio em andamento](docs/telas/07-salvando.png) | ![Envio concluído no portal](docs/telas/08-portal-concluido.png) |
| **Envio:** aviso para não fechar a aba enquanto os arquivos sobem | **Confirmação:** a equipe jurídica já foi avisada |

**De volta ao negociador**

| |
|---|
| ![Geração do documento de cessão](docs/telas/09-gerar-documento.png) |
| **Gerar documento:** localiza o cadastro já conferido e gera o termo de cessão num clique |

## Decisões de projeto

- **O processo interno virou regra da ferramenta.** Mapeei como as equipes comercial e jurídica já conduziam cada cessão e automatizei esse processo, sem inventar um fluxo novo. Por isso o formulário tem regras próprias e os documentos pedidos são padronizados por tipo de cedente (parte, advogado ou interveniente anuente): o negociador não precisa lembrar o que pedir a cada um.
- **Ferramentas que a equipe já usava e que estavam disponíveis no Google Workspace.** Google Apps Script, Docs, Drive, Sheets e Gmail: nada para instalar, nenhum servidor para manter, e os documentos gerados ficam onde a equipe já trabalha.
- **Link de uso único.** Cada coleta tem um identificador aleatório. Depois do envio, o link deixa de funcionar e quem tentar abrir de novo vê um aviso de acesso negado.
- **Contrato a partir de modelo, não de código.** O texto jurídico fica em modelos do Google Docs com marcações entre colchetes (por exemplo, `[NOME_CEDENTE]`). O jurídico ajusta a redação, caso necessário, e a ferramenta preenche todos os campos dos documentos de cessão de crédito.
- **Segredos fora do código.** A senha do sistema de gestão fica guardada nas propriedades do script. IDs de produção e dados da equipe ficam num arquivo de configuração que nunca entra no controle de versão.
- **Menos consultas ao sistema de gestão.** O login fica guardado por 50 minutos, para a ferramenta não autenticar a cada busca.
- **Histórico em planilha.** Cada coleta registra o início e a conclusão numa planilha, que serve de histórico de atendimentos e de base para a gestão.

## Resultado

- O negociador deixou de copiar dados à mão: os dados que o cliente preenche são os mesmos que vão para o contrato.
- O cliente envia tudo de uma vez de forma padronizada.
- Os documentos ficam salvos e nomeados em formato padrão no Google Drive.
- O jurídico é avisado no momento em que a documentação chega.
- **O fluxo virou produto:** depois de validado no uso diário, ele serviu de referência para o time de desenvolvimento, que o reimplementou na plataforma da empresa.

## Sobre o código

O código é da empresa e não está publicado. Este repositório documenta o problema, o fluxo, as decisões e o resultado.
