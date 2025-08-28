# Microsoft Azure - Localizando Serviços por Categoria

## Primeiras Impressões

Ao fazer a conta, segui o passo a passo dito pela instrutora mas infelizmente não fui aprovado para usufruir da "gratuidade" da ferramente Microsoft Azure. Assim entrei pelo plano pré-pago.

Uma das coisa a se observar é a facilidade para encontras os serviços disponibilizados pela plataforma, na tela inicial apresenta os serviços recentes que foram utilizados, os serviços favoritos e um menu acima com a opção de cria um recurso apresentando os serviços mais utilizados pelos usuários, sendo eles:
- Banco de dados SQL
- Centro de Inicio Rápido
- Azure AI Foundry
- Serviços do Kubernetes
- Máquinas virtuais
- Serviços de Aplicativos
- Contas de armazenamento
- Azure Cosmos DB e
- Uma seta escrito "Mais serviços"

Logo abaixo temos a seção de Navegar, em que leva o usuário para suas assinaturas, grupo de recursos, todos os recurso e o painel, cada um deles tendo suas próprias descrições, excete pelo painel, que te envia para o dashborad do usuário aonde pode se ter o controle dos recursos que estão sendo utilizados.

## Todos os serviços

Acessando a seta "Mais serviços" temos a apresentação de todos os serviços disponibilizados pela Microsoft Azure. De modo que ambos um estudante de Engenharia de Software quanto uma empresa pode montar serviços e usufruir das ferramentas disponibilizadas pelas plataformas. Os serviços estão separados em categorias, as quais são:
- Análises
- Armazenamento
- Banco de Dados
- Computação
- Contêineres
- DevOps
- Híbrido + multinuvem
- IA + Machine Learnig
- Geral
- Identidade
- Integração
- Internet das Coisas
- Management and governence
- Migração
- Monitor
- Realidade misturada
- Rede
- Segurança
- Web & Mobile
Cada categoria trás diversas ferramentas planejadas para aplicar soluções que trazem valor de negócio para seus clientes.

## Sobre o laboratório

A instrutora apresentou a diferença entre uma conta feita pessoal e feita para empresa, em que a única diferente e alguns recursos podem não estar disponíveis para a conta pessoal gratuita, apenas isso. Apresentou também as configurações do Azure, em que tenho acesso as configurações do portal, tendo os tópicos:
- Diretórios + assinaturas
- Aparência
- Idioma e região
- Minhas informações
- Saída e notificações

Na continuidade, a instrutora focou nos serviços de computação, em que foi focando as aulas do curso de Nuvem da Microsoft Azure. Também apresentou os serviços de rede, em que falou um pouco sobre o "Bastião", que serve para configurar acesso Web based na minha vnet vm. Em seguida apresentou sobre serviços de armazenamento. Abrindo uma observação em relação aos serviços com a flag de "versão prévia" e são nesses serviços que tem o SLA, a "garantia" da funcionalidade deste serviço. Ou seja se o serviço não tem uma garantia real de que vai funcionar e o se o usuário que está utilizando deste serviço ver seu serviço fora do ar, não tem como reclamar para a Microsoft pois o uso do serviço é de responsabilidade do usuário o risco enfrentado.

## SLA

O tal do SLA (Service Level Agreement), que nada mais é do que o “nível de acordo de serviço”, basicamente mostra quanto tempo o provedor de nuvem garante que o serviço vai ficar no ar. Tipo assim: se o SLA é de 99%, quer dizer que em média pode rolar umas 1h40 fora do ar por semana ou 7 horas no mês. Já se for 99,9%, a parada já cai bem: só uns 10 minutinhos por semana ou 40 e poucos minutos no mês.

Quando a gente cria uma máquina virtual, dá pra configurar redundância, ou seja, colocar cópias dela em outros servidores ou até em outros lugares do mundo. Isso é bom porque:

- se der ruim em um datacenter, o sistema continua rodando em outro;

- melhora o tempo de resposta, já que o acesso pode vir do servidor mais próximo de você.

Mas tem um detalhe: quando for pensar na arquitetura do sistema, é bom ficar ligado na infraestrutura que vai usar, porque esses recursos extras (redundância, mais regiões, etc.) podem pesar no bolso rapidinho.

## Conclusão

No fim das contas, dá pra ver que o Azure tem um monte de recurso útil, bem organizado e fácil de achar, seja pra quem tá começando agora ou pra empresa que já tá pesada na nuvem. O legal é que você consegue montar praticamente qualquer coisa lá dentro, desde um banco de dados até uma infra gigante com várias máquinas virtuais espalhadas pelo mundo.

Mas também rola aquele alerta: entender o SLA e pensar em redundância é chave pra não ficar na mão quando algum serviço cair. Só que, claro, tudo isso vem com um custo, então tem que usar com consciência pra não estourar o orçamento.

No geral, a experiência mostra que mexer com Azure não é só sair clicando nos serviços — é planejar direitinho, aproveitar os recursos certos e saber equilibrar entre desempenho, disponibilidade e grana no final do mês.
