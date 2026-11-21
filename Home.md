#  **Smart Van**
---

## _🔹Sobre o Projeto_

O **Smart Van** é uma plataforma que conecta pais de alunos a motoristas de transporte escolar, facilitando a contratação, o gerenciamento e a comunicação no dia a dia.

Para os **motoristas**, o aplicativo funciona como uma ferramenta de gestão: eles cadastram o veículo, o endereço de partida e os horários que atendem em cada escola, com o preço de cada horário. Recebem e respondem propostas de contratação, acompanham as mensalidades dos alunos e geram a rota do dia otimizada, que abre direto no Google Maps.

Para os **pais**, a plataforma facilita a busca por um transporte escolar confiável. É possível cadastrar as crianças, seus endereços e escolas, encontrar motoristas validados que atendem a escola no horário da aula, propor o valor da mensalidade, acompanhar as mensalidades, avisar quando o filho não irá à aula e pedir o cancelamento do contrato.

Um **administrador** cadastra as escolas e valida o cadastro dos motoristas antes que eles apareçam na busca. A conta de administrador não pode ser criada pelo cadastro público.

## _🔹Objetivos_

- Facilitar o acesso a um transporte escolar seguro, confiável e organizado.
- Facilitar a organização e o gerenciamento dos alunos no transporte.
- Trazer para os motoristas rotas otimizadas para levar os alunos.

## _🔹Funcionalidades_

- Cadastro de pais, crianças, motoristas, veículos, escolas e endereços
- Busca de motoristas validados por escola, horário da aula, cidade ou nome, com preço e vagas de cada horário
- Contratação por proposta: o motorista define o preço de cada horário, o responsável pode negociar o valor, e o motorista aceita ou recusa
- Geração automática das mensalidades no dia do vencimento, com registro do pagamento pelo motorista
- Registro de faltas, com aviso imediato ao motorista
- Rota do dia (ida e volta) otimizada pela API do Google Maps, com navegação pelo Google Maps saindo do endereço de partida do motorista
- Cancelamento do contrato por qualquer uma das partes, com encerramento no próximo vencimento da mensalidade
- Validação do cadastro dos motoristas pelo administrador
- Notificações dentro do aplicativo para propostas, faltas, rotas, mensalidades e cancelamentos

## _🔹Tecnologias_

- Java 21
- Spring Boot
- PostgreSQL
- React Native com Expo (TypeScript)
- Google Maps Platform (Routes API e Geocoding API)
- Docker
- AWS
- Jenkins

## _🔹Implantação_

- A API, o aplicativo web (servido pelo Nginx) e o banco PostgreSQL rodam em contêineres Docker, orquestrados pelo Docker Compose.
- As imagens da API e do aplicativo são geradas com a mesma tag de versão e enviadas para uma instância EC2 da AWS, onde o projeto completo é executado.
- Senhas e a chave do Google Maps ficam em variáveis de ambiente (arquivo `.env` no servidor), fora do código.


# _🔹Documentação_
https://www.overleaf.com/project/6a98c25c37ecdc4a1ec3c13c
