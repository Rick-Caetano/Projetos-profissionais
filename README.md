# Projetos profissionais

Automação industrial, sistemas internos e dashboards projetados, programados e colocados em produção dentro da fábrica. O código-fonte não pode ser mostrado (informação da empresa), mas o problema, a solução e o resultado real de cada projeto podem, com números, fotos e vídeos de campo.

## Resumo de impacto

| Projeto | Resultado |
|---|---|
| Troca de tecnologia de impressão (ribbon → inkjet + QR) | R$ 112.320/ano de economia |
| Célula robotizada | R$ 850 mil de saving vs. fornecedor externo + R$ 180 mil/ano, payback em 11 meses |
| Robô colaborativo de teste | Payback em 8 meses, -1 posto de trabalho manual, fim do risco de choque elétrico |
| Dashboard de manutenção | Abertura de chamado em tempo real, direto na TV da sala de manutenção |
| Gabaritos em impressão 3D | ~R$ 200 mil/ano de economia frente à usinagem externa |
| Treinamento de Python | 2 turmas, 15 colaboradores formados em 6 meses |

## Projetos

### Automação de máquina de embalagem (flowpack)

<img src="uploads/automação - sensores.jpg" width="32%"> <img src="uploads/automação em máquina.jpg" width="32%"> <img src="uploads/automação.jpg" width="32%">

A impressora de ribbon travava a máquina com frequência e o operador digitava o código do produto manualmente, com risco de erro. O sistema foi trocado por uma impressora inkjet controlada por um software feito internamente em Python: o operador só lê o QR Code da caixa e o sistema busca os dados do produto direto no MES, sem digitação.

- Mais de 2 horas de operação ininterrupta ganhas por dia, ou seja, 576 horas a mais de produção ao ano
- Aumento de produção
- **R$ 112.320/ano** de economia só com a troca de tecnologia (sem contar o ganho de produção)

### Dashboard de manutenção industrial

<img src="uploads/dasboard.jpg" width="70%">

A abertura de chamado de manutenção era feita em papel, e em máquinas de alta prioridade o manutentor perdia tempo até entender o que estava acontecendo. Foi criado um sistema onde o líder/operador abre a Ordem de Serviço e ela aparece na hora, ao mesmo tempo, na TV da sala de manutenção e no sistema do manutentor.

- Tempo de reação da manutenção agora era em tempo real
- Todos os equipamentos da fábrica mapeados e centralizados em um único sistema
- Base de dados que passou a permitir parametrização, levantamentos e gráficos para melhoria contínua

### Dashboards de produção em tempo real

<img src="uploads/dashboard2.jpg" width="70%">

Cada linha de produção passou a ter seu próprio dashboard, mostrando o resultado em tempo real para líderes e gestores.

- Melhor acompanhamento e definição de estratégia
- Substituiu um processo até então manual
- Melhoria direta na tomada de decisão

### Célula robotizada

<img src="uploads/celula-robotizada.jpg" width="70%">

[![Ver vídeo da célula robotizada](https://img.youtube.com/vi/iGrfPx6WMnE/hqdefault.jpg)](https://youtu.be/iGrfPx6WMnE)

Automação de um processo manual da fábrica com teste de robôs colaborativos. A célula insere um componente específico usando uma mesa indexada rotativa (construída majoritariamente em impressão 3D), faz o teste elétrico da peça e a serigrafia da especificação técnica do produto.

- Orçado em mais de R$ 1 milhão por fornecedores externos; feito internamente por menos de R$ 150 mil (peças reaproveitadas e impressas em 3D)
- **Saving de R$ 850 mil** só por ter sido feito internamente, sem contar a mão de obra
- Economia de **3 colaboradores**
- Payback em **11 meses**, economia aproximada de **R$ 180 mil/ano**

### Robô colaborativo de teste de produto

[![Ver vídeo do robô colaborativo de teste](https://img.youtube.com/vi/Ca6CL_neqq0/hqdefault.jpg)](https://youtu.be/Ca6CL_neqq0)

Automação de teste de um produto específico, integrando aparelhos de medição (Keithley 2400) e jiga de teste. O sistema de controle do robô foi feito internamente em Python e virou base para outros projetos e para a integração com o MES da fábrica.

- Antes o teste era manual e o operador corria risco de choque elétrico na jiga
- Aumento de produtividade e redução de 1 posto de trabalho
- Payback em **8 meses**

### Sistema de gestão de projetos da equipe de processos

<img src="uploads/sistema de chamados.jpg" width="70%">

Sistema interno para a equipe de processos industriais trabalhar no mesmo plano: datar e cadastrar projetos futuros, acompanhar os atuais, dividir tarefas, levantar dados e medir satisfação de entrega.

- Reduziu atrito entre equipe e liderança
- Criou histórico de entregas e oportunidades de melhoria
- Base de informações (acertos, erros etc.) reaproveitada nos próximos projetos

### Treinamento de Python e lógica de programação

<img src="uploads/treinamento.png" width="70%">

Conhecimento deve ser compartilhado: foi ministrado um curso de 6 meses de lógica de programação e Python para colaboradores de diferentes setores da empresa.

- 2 turmas, **15 colaboradores** formados
- Abriu caminho para automação e melhoria de processos do dia a dia em áreas onde ninguém tinha olhado para isso antes
- Oportunidades de crescimento pessoal e de cargo para quem participou

## Outros projetos

Projetos que também fizeram parte do dia a dia, mas sem registro fotográfico.

**Sistema para a sala de impressão** · controle das máquinas industriais Mimaki e Epson. Antes a produção "andava à deriva", sem saber o que realmente precisava ser produzido. Com o sistema de paradas de máquina e abertura de ordem de serviço/produção, toda a equipe passou a saber o que cada máquina estava produzindo, permitindo maior controle entre líderes e alta gestão, controle de demanda e uma produção mais organizada, com menos perda de tempo e retrabalho no processo produtivo.

**Sistema de controle de etiquetas** · versionamento de etiquetas de produto nos moldes de Git/GitHub. Antes as etiquetas eram copiadas manualmente e o backup era feito em pendrive, com risco real de perder variações e ter que refazer tudo do zero. Passou a existir um histórico versionado por código de produto, com etiquetas específicas e variáveis, economizando tempo e reduzindo retrabalho.

**OP Digital** · sistema para tirar o papel da fábrica e digitalizar a ordem de produção. Ficou em fase de teste, mas o objetivo era eliminar a duplicidade de papel (que muitas vezes estava no lugar errado na hora em que o setor precisava dele), com verificações e notificações mais rápidas.

**Gabaritos em impressão 3D** · troca da usinagem de gabaritos (processo de meses até aprovação) por impressão 3D interna. Um protótipo que levava meses passou a ficar pronto em cerca de um dia, com custo 10 a 20 vezes menor que o gabarito usinado, gerando uma economia média de **R$ 200 mil por ano**.

**Atualização de firmware via script próprio** · a empresa não queria repassar o firmware original (vindo da China) para os fabricantes por questão de confidencialidade. Foi desenvolvida, junto com as equipes de teste, P&D e automação, uma jiga com Arduino e um script em Python que atualizava o firmware internamente puxando o arquivo de um endpoint na Azure. Mais de dois produtos passaram a usar esse processo em produção.

**Controle do almoxarifado de ferramentas (tool crib)** · trocou uma planilha que perdia informação por um sistema de controle rigoroso de estoque e inventário (mais de R$ 1 milhão/ano em insumos), com backup automático e registro de quem retirou cada item. Passou a ser possível identificar de fato o que saiu e o que não saiu, com o inventário totalmente organizado e todos os relatórios entregues para a diretoria. Depois evoluiu para entrada e saída via QR Code de gabaritos, equipamentos e insumos.

---

**Stack usada nos projetos acima:** Python, javascript, LUA, C++, low-code, integração com sistemas MES, bancos de dados mysql e Microsoft SQL server, dashboards web, sistema de visão computacional e automação industrial (robôs colaborativos, sensores, elétrica, eletronica) e muito mais.
