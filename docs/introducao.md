# MiniMundo

A plataforma visa conectar prestadores de serviços a clientes finais, oferecendo a possibilidade de alugar ferramentas e peças específicas necessárias para a execução do serviço dentro do mesmo ambiente. A plataforma terá usuários, como o **técnico**, o **cliente** e o **administrador**. Cada um tendo acessos a ferramentas diferentes. Terá também a

possibilidade de tanto o cliente quanto o técnico alugarem ferramentas para serviços na plataforma.

Para utilizar os serviços da plataforma, o **cliente** deve realizar um cadastro obrigatório contendo: nome completo (ou razão social), endereço, CPF ou CNPJ, e-mail e data de nascimento. Caso o usuário opte pelo cadastro corporativo (CNPJ), deverá informar obrigatoriamente o nome da empresa.

O **técnico**, para poder oferecer seus serviços, deverá preencher um cadastro obrigatório contendo: nome completo (ou razão social), CPF ou CNPJ, endereço, e-mail, telefone e data de nascimento. Para ser **técnico**, é obrigatório ser maior de 16 anos. No cadastro, o **técnico** deverá informar uma conta para recebimento pelos serviços. O cadastro deve conter: nome do banco, número da agência, tipo da conta, número da conta, titular e CPF ou CNPJ do titular. O **técnico** deve anexar foto ou PDF de sua identidade ou CNH, para comprovação de veracidade.

O **administrador** é o perfil responsável por garantir a confiabilidade da plataforma, mediando as relações comerciais e zelando pela segurança dos dados e equipamentos. Ao contrário dos outros usuários, suas ferramentas são voltadas para a auditoria e gestão estratégica do sistema. Ele só pode ser cadastrado internamente pela empresa detentora da plataforma.

O sistema permite a gestão de múltiplos endereços por perfis, compostos por rua, número, bairro, CEP, cidade, estado e país. O usuário poderá atribuir apelidos a esses endereços para facilitar a seleção no momento da contratação de serviços ou aluguel de ferramentas. Embora o e-mail seja a chave principal de comunicação, o número de telefone é coletado de forma opcional para agilizar o contato direto entre as partes durante a execução dos serviços.

A plataforma funciona como um catálogo dinâmico onde a prestação de serviço é o eixo central, integrada diretamente ao inventário de equipamentos.

O **técnico** pode realizar o cadastro de suas habilidades para disponibilizar seus serviços, o técnico deve criar anúncios detalhados contendo:

1.  **Título e Categoria:** Definição clara do serviço (ex: "Instalação Elétrica Residencial") e sua classificação (ex: Elétrica, Hidráulica, Mecânica).
2.  **Descrição e Portfólio:** Detalhamento técnico do que está incluso no serviço e, opcionalmente, fotos de trabalhos anteriores para conferir credibilidade.
3.  **Precificação:** Definição de valores, que podem ser por hora técnica, por visita ou por projeto fechado.

O sistema gerencia as interações para garantir que não haja conflitos de agenda:

1.  **Busca e Filtros:** O cliente pode filtrar profissionais por localização (usando um de seus endereços cadastrados), avaliação ou preço.
2.  **Reserva de Horário:** O cliente seleciona a data e o horário desejados, e o sistema verifica a disponibilidade do técnico em tempo real.
3.  **Confirmação e Notificações:** Após a solicitação, o técnico recebe uma notificação para aceitar ou recusar o serviço, e o sistema dispara alertas automáticos de confirmação para ambas as partes.

A plataforma opera como um ecossistema integrado de compartilhamento de ativos e prestação de serviços, onde o aluguel de insumos é um pilar central para viabilizar as atividades técnicas. Tanto **clientes** quanto **técnicos** possuem a prerrogativa de alugar ferramentas e equipamentos específicos para a execução de um projeto dentro do mesmo ambiente digital, garantindo que a falta de material não seja um impedimento para o trabalho. O processo de locação é regido por uma verificação automatizada de agenda; ao selecionar o insumo e o período desejado, o sistema consulta instantaneamente o banco de dados e retorna uma resposta de confirmação baseada na disponibilidade em tempo real, evitando conflitos de reserva. Uma vez que o pagamento é validado, a logística de entrega é acionada por meio de um serviço de mototáxi parceiro, assegurando agilidade no transporte entre o locador e o endereço de destino.

O catálogo de equipamentos é composto por um modelo híbrido, integrando tanto o estoque próprio da empresa detentora da plataforma quanto ferramentas de outros clientes que optam por ofertar seus próprios bens para gerar renda extra. Para disponibilizar um item, o usuário deve preencher um cadastro obrigatório detalhando o nome do equipamento, modelo, descrição técnica, data de compra para fins de controle de depreciação e o preço pretendido para o aluguel. Além disso, é indispensável que ele aceite os termos de adesão para atuar como um "corretor de equipamentos", onde o proprietário assume a responsabilidade pela manutenção e veracidade das informações prestadas.

Esse controle rigoroso de status e cadastro permite que a **administração** gere relatórios detalhados sobre o uso dos ativos e a participação dos usuários, mantendo a transparência e a eficiência na gestão de todo o inventário disponível na plataforma.

A plataforma **Iservice** atua como garantidora das transações financeiras, assegurando que o prestador receba pelo trabalho e o cliente obtenha o serviço contratado. O checkout é integrado ao fluxo de agendamento de serviços ou reserva de equipamentos, oferecendo duas modalidades principais de pagamento:

- **PIX:** Voltado para transações de confirmação imediata. Ao selecionar esta opção, o sistema gera um _QR Code_ e um código "Copia e Cola" com validade de 30 minutos. A confirmação é processada em tempo real, liberando instantaneamente a reserva do técnico e a logística de entrega das ferramentas.
- **Boleto Bancário:** Ideal para usuários corporativos ou serviços planejados com antecedência. O boleto possui data de vencimento para 3 dias úteis. A confirmação do serviço e a reserva dos equipamentos ficam em status "Pendente" até a compensação bancária (que pode levar de 24h a 48h úteis). Caso o pagamento não seja identificado até o vencimento, a reserva é cancelada automaticamente pelo sistema.

O valor pago pelo cliente fica retido na conta digital da plataforma e só é liberado para o técnico ou locador de ferramentas após a confirmação da conclusão do serviço ou devolução do equipamento. O sistema desconta automaticamente uma taxa de intermediação administrativa antes de realizar o repasse para a conta bancária cadastrada pelo profissional. Em caso de cancelamento, as regras de estorno variam conforme a antecedência da solicitação, garantindo uma compensação mínima ao prestador pelo horário reservado.
