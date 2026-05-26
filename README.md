# Kingdom Manager — Gerenciador de Reino

API REST que simula a administração de um reino medieval por turnos, com eventos aleatórios e gestão de recursos.

## O que o sistema faz

Você funda um reino e a cada turno rola um evento aleatório: ataque de dragão, praga, safra boa, mercador... Você toma decisões que afetam ouro, soldados e população. O objetivo é manter o reino vivo o maior tempo possível.

**Exemplo de uso:**

```
POST /kingdoms              → Funda o reino "Avalon"
POST /kingdoms/1/turn       → Avança um turno (evento: "Seca — perdeu 20 de ouro")
POST /kingdoms/1/turn       → Avança outro turno (evento: "Colheita boa — ganhou 15 de ouro")
GET  /kingdoms/1            → Estado atual do reino (ouro, soldados, população)
GET  /kingdoms/1/history    → Histórico completo de todos os turnos
```

## Tecnologias

- Java 17
- Spring Boot
- Spring Data JPA
- MySQL

## Entidades

### Kingdom
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| name | String | @NotBlank |
| gold | Integer | Começa em 100 |
| soldiers | Integer | Começa em 50 |
| population | Integer | Começa em 200 |
| alive | Boolean | true (false quando qualquer recurso zera) |
| turnCount | Integer | Começa em 0 |
| createdAt | LocalDateTime | Auto gerado |

### Event
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| name | String | @NotBlank (ex: "Ataque de Dragão") |
| description | String | O que acontece |
| goldModifier | Integer | Quanto afeta o ouro (+/-) |
| soldiersModifier | Integer | Quanto afeta soldados (+/-) |
| populationModifier | Integer | Quanto afeta população (+/-) |

### Turn
| Campo | Tipo | Regra |
|-------|------|-------|
| id | Long | Auto gerado |
| kingdom | Kingdom | @ManyToOne |
| event | Event | @ManyToOne |
| turnNumber | Integer | Número do turno |
| goldAfter | Integer | Ouro após o evento |
| soldiersAfter | Integer | Soldados após o evento |
| populationAfter | Integer | População após o evento |
| playedAt | LocalDateTime | Auto gerado |

## Endpoints

| Método | Rota | O que faz |
|--------|------|-----------|
| POST | `/kingdoms` | Funda um novo reino |
| GET | `/kingdoms/{id}` | Estado atual do reino |
| POST | `/kingdoms/{id}/turn` | Avança um turno (sorteia evento e aplica) |
| GET | `/kingdoms/{id}/history` | Histórico de todos os turnos |
| GET | `/kingdoms` | Lista todos os reinos (ativos e mortos) |
| GET | `/events` | Lista todos os eventos possíveis |

## Fluxo de um turno

1. Recebe POST `/kingdoms/{id}/turn`
2. Verifica se o reino tá vivo
3. Sorteia um evento aleatório do banco
4. Aplica os modificadores nos recursos
5. Se qualquer recurso ficar <= 0, o reino morre
6. Salva o turno com o estado final
7. Atualiza o reino
8. Retorna o evento que rolou + estado atual

Tudo dentro de `@Transactional` pra garantir consistência.

## Estrutura do projeto

```
src/main/java/com/marcus/kingdommanager/
├── controller/
│   └── KingdomController.java
├── model/
│   ├── Kingdom.java
│   ├── Event.java
│   └── Turn.java
├── repository/
│   ├── KingdomRepository.java
│   ├── EventRepository.java
│   └── TurnRepository.java
├── service/
│   └── KingdomService.java
└── KingdomManagerApplication.java
```

## O que eu aprendo com esse projeto

- Lógica de negócio no service (sortear evento, aplicar modificadores, verificar game over)
- @Transactional pra manter consistência entre múltiplas operações
- Relacionamento @ManyToOne e @OneToMany
- Seed de dados iniciais (eventos pré-cadastrados)
- Random do Java pra sortear eventos
- Estado mutável de uma entidade (recursos do reino mudam a cada turno)

## Como rodar

```bash
# Clone o repo
git clone https://github.com/marcus655/kingdom-manager.git
cd kingdom-manager

# Configure o banco no application.properties
# spring.datasource.url=jdbc:mysql://localhost:3306/kingdom_manager
# spring.datasource.username=root
# spring.datasource.password=sua_senha

# Rode
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`. Os eventos são cadastrados automaticamente no primeiro boot.

## Status

🔵 Planejado
