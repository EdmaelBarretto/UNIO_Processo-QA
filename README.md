# UNIO – QA

Repositório de qualidade (QA) do **UNIO**, plataforma web que conecta startups do Porto Digital a investidores anjo e mentores por meio de um score de compatibilidade explicável, de 0 a 100.

- Código do projeto: [github.com/jrcarlos99/unio](https://github.com/jrcarlos99/unio)
- Produção: [unio-pi.vercel.app](https://unio-pi.vercel.app/)

## Sobre o projeto

Hoje, a conexão entre startups e investidores depende de eventos presenciais, indicações pessoais e mensagens frias em redes sociais. O UNIO transforma esse networking informal em um processo de descoberta orientado por dados.

- **Startup:** cria o perfil por onboarding, descobre investidores compatíveis com score e explicação, demonstra interesse e, no match mútuo, troca mensagens e agenda reuniões.
- **Investidor anjo / mentor:** cria o perfil de interesse, descobre startups ordenadas pelo score, registra feedback e, no match mútuo, conversa e agenda reuniões.
- **Administrador:** acompanha métricas do ecossistema, consulta o log de auditoria e configura as políticas do matchmaking.

O score considera segmento, estágio, capital, região e modelo de negócio, com pesos configuráveis. Além da nota, a plataforma mostra os fatores positivos e os pontos de atenção de cada par. O projeto também tem uma recomendação por IA, independente do score por regras.

## Arquitetura

| Camada | Tecnologia | Hospedagem |
|---|---|---|
| Front-end | React 19 + TypeScript | Vercel |
| API | Java 21 + Spring Boot (stateless, JWT de 60 min) | Azure App Service |
| Banco | PostgreSQL | Azure Database for PostgreSQL |
| Agente de IA | Python + FastAPI, que consulta a OpenAI | Serviço próprio |

## Escopo de QA

Este repositório reúne as atividades de qualidade do projeto. Por enquanto, o foco são os **testes de desempenho** (carga e stress) com Apache JMeter, que avaliam os requisitos transversais de desempenho, disponibilidade e escalabilidade.

| Teste | Tipo | Usuários virtuais |
|---|---|---|
| 1 | Carga | 100 |
| 2 | Carga | 1.000 |
| 3 | Stress | 5.000 |

Os testes foram executados contra o ambiente de produção, [unio-pi.vercel.app](https://unio-pi.vercel.app/) (front-end), com uma requisição `GET /` por iteração.

## Resultado em resumo

O sistema respondeu sem erros com 100 e 1.000 usuários simultâneos. Com 5.000 usuários, todas as requisições falharam, o que indica que o limite está entre 1.000 e 5.000. A causa ainda precisa ser confirmada. Os testes não cobriram a API, o banco nem o agente de IA, que são o próximo passo.

## Equipe
 
| Integrante | Papel |
|---|---|
| João Carlos | Backend e Tech Lead |
| Robson Barreto | Back-end Developer |
| Ana Carolina | Front-end e UI |
| Ana Beatriz | Front-end e UI |
| Muriel Bezerra | Dados e IA |
| Jhonata Teles | QA |
| Edmael Barreto | QA e Processos |
| Gabriel Santos | Gestão de Documentação e Produto |
