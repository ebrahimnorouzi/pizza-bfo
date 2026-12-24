# Questions about the knowledge graph, answered

Each query in this folder run against `pizzabfo-kg.ttl` 1.2.0 together with the ontology it imports (Pizza BFO Ontology 1.2.0) and what HermiT concludes, with OntoBoard 1.160.0's *OntoBoard > Check and test > SPARQL...* (*Ask about*: what is asserted and what the reasoner concludes).

## CQ5: Who baked each pizza, in which oven, and over which period?

`cq5_who_baked_each_pizza.rq` - 5 row(s)

| pizza | baker | oven | from | to |
|---|---|---|---|---|
| order 1, a margherita | Luigi Rossi | wood-fired oven at Da Luigi | 2026-11-01T18:00:00 | 2026-11-01T18:02:00 |
| order 2, a diavola | Luigi Rossi | wood-fired oven at Da Luigi | 2026-11-01T18:05:00 | 2026-11-01T18:08:00 |
| order 3, a quattro formaggi | Maria Esposito | oven at Napoli Centrale | 2026-11-01T19:30:00 | 2026-11-01T19:33:00 |
| order 4, a funghi | Maria Esposito | oven at Napoli Centrale | 2026-11-02T18:00:00 | 2026-11-02T18:03:00 |
| order 5, a hawaiian | Luigi Rossi | wood-fired oven at Da Luigi | 2026-11-02T18:05:00 | 2026-11-02T18:08:00 |

## CQ7: Which pizzas did each pizzeria bake on a given day, and in which city?

`cq7_pizzas_per_pizzeria_on_a_day.rq` - 5 row(s)

| day | pizzeria | city | pizza | started |
|---|---|---|---|---|
| 2026-11-01 | Pizzeria Da Luigi | Karlsruhe | order 1, a margherita | 2026-11-01T18:00:00 |
| 2026-11-01 | Pizzeria Da Luigi | Karlsruhe | order 2, a diavola | 2026-11-01T18:05:00 |
| 2026-11-01 | Pizzeria Napoli Centrale | Naples | order 3, a quattro formaggi | 2026-11-01T19:30:00 |
| 2026-11-02 | Pizzeria Da Luigi | Karlsruhe | order 5, a hawaiian | 2026-11-02T18:05:00 |
| 2026-11-02 | Pizzeria Napoli Centrale | Naples | order 4, a funghi | 2026-11-02T18:00:00 |

## Which of the pizzas baked are spicy, and who baked them? (the reasoner's conclusion)

`cq8_spicy_pizzas_baked.rq` - 1 row(s)

| pizza | baker |
|---|---|
| order 2, a diavola | Luigi Rossi |
