# _Requisitos Funcionais_

- O sistema deve permitir que responsáveis e motoristas realizem o cadastro de suas informações e entrem com e-mail e senha. O cadastro público não cria administradores.
- O responsável deve conseguir cadastrar filhos, buscar motoristas, enviar propostas de contratação, registrar faltas e consultar as mensalidades.
- O motorista deve conseguir cadastrar veículo, endereço de partida e os horários que atende em cada escola, com o preço de cada horário.
- O motorista deve conseguir aceitar ou recusar as propostas recebidas.
- Ambos os usuários (responsável e motorista) devem conseguir solicitar o cancelamento do contrato.
- O sistema deve gerar automaticamente as mensalidades dos contratos ativos, e o motorista deve conseguir registrar o pagamento recebido.
- O sistema deve permitir que o motorista gere a rota do dia (ida ou volta) otimizada por um serviço de mapas e a abra no Google Maps.
- O sistema deve permitir que o administrador cadastre escolas e valide o cadastro dos motoristas.
- O sistema deve notificar os usuários sobre propostas, faltas, rotas, mensalidades e cancelamentos.

---

# _Requisitos Não Funcionais_

- O sistema deve armazenar os dados sensíveis dos usuários de forma segura (senhas com hash BCrypt e segredos fora do código, em variáveis de ambiente).
- O endereço do aluno deve ser visto somente pelo responsável e pelo motorista que recebeu a proposta ou atende o contrato.
- O sistema deve impedir que dois contratos ocupem a mesma vaga ao mesmo tempo.
- O sistema deve ser executado em contêineres Docker e hospedado na AWS.
- O sistema deve garantir a disponibilidade das informações durante o tempo de funcionamento do serviço.
