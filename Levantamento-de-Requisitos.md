**GERENCIAMENTO DE INTERNOS NAS UNIDADES PRISIONAIS**

Versão |Responsável |Data |Alteração
-------|------------|-----|------------
1.0 | Leonir Reis & Wagner Abreu| 13/03/2017 |Criação do documento
2.0 | Leonir Reis & Wagner Abreu| 26/03/2017 |Atualização do mini mundo
	
**1. Descrição do Propósito do Sistema**

A Penitenciaria Semi-Aberta de Vila Velha necessita de um sistema para controlar toda a movimentação dos presos internos. Este sistema precisa ser bem formulado, pois é de suma importância zelar para que todo procedimento ocorrido no local esteja altamente controlado para que não haja nenhum estresse nos acontecimentos ao longo do dia-a-dia. Tal sistema precisa controlar o cadastro de presos armazenando os seus dados na sua chegada, controlar a movimentação deste preso para outras lotações ou eventuais saídas do ambiente penitenciário, emitir relatórios para controle de celas e auxiliar também no controle de visitas.

**2-Descrição do Mini mundo**

O sistema consiste no gerenciamento e localização dos presos na Unidade Prisional. Efetuando as seguintes funções: cadastro, atualização, alteração de dados, relatórios, visitas e baixa no sistema. <br />
Após a condenação do preso, é realizado uma triagem onde são dividos de acordo com o crime cometido, se estudante ou trabalhador, ao chegar na penitenciaria é realizado um cadastro, onde são considerados os dados como: dados pessoais, dados dos crimes cometidos, origem do preso, e são coletadas também fotos para identificação do preso, ele recebe também um kit higiene e roupa de cama, e então é conduzido até uma triagem onde aguarda uma vaga disponível dentre as galerias (cela). <br />
Após o preso estar "instalado", qualquer mudança que ocorrer devera ser atualizada em seu cadastro prisional. Se o preso precisar se movimentar (sair da penitenciaria) para ir ao fórum ou qualquer atividade fora do penitenciaria, é realizada a baixa no sistema, onde é computado apenas como um número. <br />
O sistema deve controlar todos os atendimentos aos internos: médico hospitalar, psicológico, atendimento social, religioso e Jurídico. Este controle ocorre através de um livro de “entradas e saídas”, onde são registradas todas as atividades realizadas fora do sistema prisional. <br />
O sistema deve controlar também os presos que estudam, fazem cursos e trabalham fora da penitenciaria, estes presos são colocados em galerias especificas, oque facilita a sua movimentação e reintegração. 
Os horários de visitas também devem ser controladas pelo sistema, onde cada preso deve ter seu horário de visitas e pessoas que vão visitá-los. Este é um requisito muito importante do sistema, pois erros decorrentes com horários de visitas podem causar rebeliões e fomentar a violência dos presidiários. <br />
O sistema também emite relatórios de visitas, para facilitar o momento de controle de horário destas visitas. Emite também o relatórios de de celas onde os agentes podem verificar onde os presos estão, quantidade de presos por celas, e assim facilitar o trabalho de manejamento e localização.

**3- Requisitos de Usuário**

**Requisitos Funcionais**

Identificador | Descrição | Prioridade | Dependente de
--------------|-----------|------------|-------------
O sistema deve permitir o cadastro de dados dos internos | Must 
O sistema deve permitir a atualização e exclusão de dados dos internos | Must 
O sistema deve gerar relatórios e permitir sua impressão | Should 
O sistema deve permitir o cadastro de horários de visitas | Must
Eu como agente penitenciário devo consultar no sistema os dados dos internos | Must
O sistema deve permitir a consulta de localização dos internos em suas galerias | Must
Eu como agente penitenciário devo registrar ocorrencias (crimes e infrações) dos internos | Must
O sistema deve permitir a inclusão de imagens na ficha dos internos | Could 
RF 1	      | O sistema deve permitir o cadastro de internos
RF 2	      | EXCLUI INTERNO
RF 3          | ALTERA CADASTRO
RF 4          | CONSULTA INTERNO
RF 5          | GERAR RELATÓRIO DE LOCALIZAÇÃO DE INTERNO
RF 6          | SEPARAR INTERNOS POR GALERIA 
RF 7          | SEPARAR INTERNOS POR CRIMES


**Regras de negócio**

Identificador | Descrição | Prioridade | Depende de
--------------|-----------|------------|-----------
O sistema deve manter inativo a ficha do interno que for encaminhado para o hospital ou fórum | Should 
O sistema deve excluir uma ficha se ela se manter inativa por 90 dias | Should 
O sistema deve requisitar login para poder acessar as suas funcionalidades | Must

**Requisitos Não Funcionais**

Identificador | Descrição | Prioridade | Escopo | Depende de
--------------|-----------|------------|--------|-----------
RN01| O sistema deve ser integrado a servidores onde ficara disponível e integrado a sistemas de outras penitenciárias | Should 
RN02| O sistema deve ficar on line 24h do dia, todos os dias da semana | Must 
RN03| O sistema deve ter seu código escrito em JAVA | Must 
O sistema deve ser utilizado nos navegadores disponiveis (Internet Explorer, Google Chrome e Mozila Firefox) | Must 
O sistema deve manter um banco de dados, onde são armazenados as fichas criminais dos prisioneiros e demais dados do sistema | Must 


RNF01 | O sistema deve controlar o acesso às funcionalidades.| Segurança
RNF 1 / SEG   | O usuário deve efetuar login no sistema para realizar operações de manutenção, alteração, cadastro, exclusão, atualização e backup.
RNF 2 / SEG   | Cada usuário deve ter um tipo de permissão de acesso (consulta e manutenção).
RNF 1 / FACE  | O sistema deve ser de fácil utilização, amigável e autoexplicativo.
RNF 2 / FACE  | Cada usuário deve ter um tipo de permissão de acesso (consulta e manutenção).
RNF 1 / OP    | O sistema deve rodar na plataforma do Windows 
RNF 2 / OP    | O sistema deve ser desenvolvido na linguagem JAVA. 
RNF 1 / CONF  | O sistema deve rodar 24 horas por dia, durante 7 dias na semana
RNF 2 / CONF  | O sistema deve ser desenvolvido na linguagem JAVA. 
