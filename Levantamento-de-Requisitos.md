**GERENCIAMENTO DE INTERNOS NAS UNIDADES PRISIONAIS**

Versão |Responsável |Data |Alteração
-------|------------|-----|------------
1.0 | Leonir Reis & Wagner Abreu| 13/03/2017 |Criação do documento
2.0 | Leonir Reis & Wagner Abreu| 26/03/2017 |Atualização do mini mundo
3.0 | Leonir Reis               | 30/03/2017 |Atualização dos requisitos
4.0 | Leonir Reis & Wagner Abreu| 02/04/2017 |Atualização do mini mundo e requisitos
	
**1. Descrição do Propósito do Sistema**

A Penitenciaria Semi-Aberta de Vila Velha necessita de um sistema para controlar toda a movimentação dos presos internos. Este sistema precisa ser bem formulado, pois é de suma importância zelar para que todo procedimento ocorrido no local esteja altamente controlado para que não haja nenhum estresse nos acontecimentos ao longo do dia-a-dia. Tal sistema precisa controlar o cadastro de presos armazenando os seus dados na sua chegada, controlar a movimentação deste preso para outras lotações ou eventuais saídas do ambiente penitenciário, emitir relatórios para controle de celas e auxiliar também no controle de visitas.

**2-Descrição do Mini mundo**

O sistema consiste no gerenciamento e localização dos presos na Unidade Prisional. Efetuando as seguintes funções: cadastro, alteração de dados, relatórios de celas, visitas e baixa no sistema. <br />

Após a condenação do preso, é realizado uma triagem onde são dividos de acordo com o crime cometido, estudante ou trabalhador. Ao chegar na penitenciaria é realizado um cadastro, onde são considerados os dados como: dados pessoais (Nome, idade, Estado civil, filiação, doença, tipo sanguíneo, cpf, identidade, altura, endereço, altura, peso, cor), dados dos crimes cometidos, origem do preso, escolaridade, profissão anterior a prisão, e são coletadas também fotos para identificação do preso. <br />

Ele recebe também um kit de higiene e roupa de cama, e então é conduzido até uma triagem onde aguarda uma vaga disponível dentre as galerias (cela). Os presos são divididos entre tres galerias de presos comuns, cada uma com ate 8 celas além das galerias especificas de estudantes e "trabalhadores". Após o preso estar "instalado", qualquer mudança que ocorrer devera ser atualizada em seu cadastro prisional. Se o preso precisar se movimentar (sair da penitenciaria) para ir ao fórum ou qualquer atividade fora do penitenciaria, é realizada a baixa no sistema, onde é computado apenas como um número. <br />

O sistema deve controlar todos os atendimentos aos internos: médico hospitalar, psicológico, atendimento social, religioso e Jurídico. Este controle ocorre ate então acontecia através de um livro de “entradas e saídas”, onde eram registradas todas as atividades realizadas fora do sistema prisional. <br />

O sistema deve controlar também os presos que estudam, fazem cursos e trabalham fora da penitenciaria, estes presos são colocados em galerias especificas, oque facilita a sua movimentação e reintegração. 
Os horários de visitas também devem ser controladas pelo sistema, onde cada preso deve ter seu horário de visitas e pessoas que vão visitá-los. Este é um requisito muito importante do sistema, pois erros decorrentes com horários de visitas podem causar rebeliões e fomentar a violência dos presidiários. <br />

O sistema também emite relatórios de visitas, para facilitar o momento de controle de horário destas visitas. Este relatório tem as informações como nome do preso, nome do visitante, data e horário. O sistema emite também os relatórios de celas onde os agentes podem verificar onde os presos estão, quantidade de presos por celas, e assim facilitar o trabalho de manejamento e localização.

**3- Requisitos de Usuário**

**Requisitos Funcionais**

Ident.| Descrição | Prioridade | Dependente de
------|-----------|------------|-------------
RF 1 | Eu, como agente, quero realizar o registro de dados dos internos | Must | RN 3, RN 2
RF 2 | Eu, como agente, quero gerar relatórios de internos por celas | Should | RF 1
RF 3 | Eu, como agente, quero realizar o cadastro de horários de visitas | Must |
RF 4 | Eu, como agente, devo consultar no sistema os dados dos internos | Must | RF 1
RF 5 | Eu, como agente, quero realizar consulta de localização dos internos em suas galerias | Must | RF 1
RF 6 | Eu, como agente, devo registrar ocorrências (crimes e infrações) dos internos | Must | RF 1
RF 7 | Eu, como agente, quero realizar a inclusão de imagens na ficha dos internos | Could |  RF 1


**Regras de negócio**

Ident.| Descrição | Prioridade | Depende de
------|-----------|------------|-----------
RN 1 | A ficha do interno que estiver inativa por 90 dias, é apagada automaticamente | Should |  RF 1
RN 2 | Todo usuário do sistema deve efetuar login para que todo procedimento seja registrado em log | Must 
RN 3 | O interno só poderá receber um visitante por vez | Should | RF 3
RN 4 | Todo interno que era estudante ou trabalhava de carteia assinada, deve ser registrado em celas especiais | Should | RF 1




**Requisitos Não Funcionais**

Ident.| Descrição | Prioridade | Escopo | 
------|-----------|------------|--------|
RNF 1 | O sistema deve ser integrado a servidores onde ficara disponível e integrado a sistemas de outras penitenciárias | Should | Eficiência 
RNF 2 | O sistema deve ficar on line 24h do dia, todos os dias da semana | Must | Usabilidade 
RNF 3 | O sistema deve ter seu código escrito em JAVA | Must | Manutenabilidade 
RNF 4 | O sistema deve ser utilizado nos navegadores disponíveis (Internet Explorer, Google Chrome e Mozila Firefox) | Must | Usabilidade 
RNF 5 | O sistema deve manter um banco de dados, onde são armazenados as fichas criminais dos prisioneiros e demais dados do sistema | Must | Usabilidade 
RNF 6 | O sistema deve rodar na plataforma do Windows | Must | Usabilidade 
RNF 7 | Cada usuário deve ter e utilizar seu próprio login de permissão do sistema | Must  | Funcionalidade 