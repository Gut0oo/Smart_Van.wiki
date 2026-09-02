# _Requisitos Funcionais_

- O sistema deve permitir que o usuário realize o cadastro de suas informações.
- O responsável deve conseguir realizar o cadastro de filhos, buscar motoristas, contratar motoristas e consultar a mensalidade.
- Ambos os usuários (responsável e motorista) devem conseguir solicitar o cancelamento.
- O sistema deve permitir que os usuários editem seus perfis.
- O sistema deve permitir que os usuários autorizados visualizem a rota otimizada em tempo real.
- O sistema deve permitir que os motoristas gerenciem a rota realizada, podendo buscar o caminho com menor tempo de deslocamento ou escolher rotas personalizadas, além de emitir cobranças aos responsáveis.

---

# _Requisitos Não Funcionais_

- O sistema deve armazenar os dados sensíveis dos usuários de forma segura.
- As informações de localização do transporte devem ser visualizadas somente pelo responsável e pelo motorista.
- O sistema deve possuir escalabilidade por meio de um cluster Kubernetes.
- O sistema deve garantir a disponibilidade das informações durante o tempo de funcionamento do serviço.
- O sistema deve apresentar as informações de localização em tempo adequado para permitir o acompanhamento do transporte.