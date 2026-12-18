# Projeto 2 — Sistema de Gestão de Equipamentos com OOP

| Campo | Valor |
|---|---|
| **Disciplina** | Técnicas de Programação (PE2) |
| **Etapa** | 2 de 3 |
| **Professor** | Claudio Fernandes |
| **Formato** | Individual |
| **Peso** | 7,0 dos 10,0 pontos da 2ª avaliação (os outros 3,0 são a prova da Cisco) |

## Instruções

Complete o módulo `equipamentos.py`: um sistema de gestão de equipamentos com classes,
herança e métodos especiais. `main.py` já está pronto e mostra como o sistema deve se
comportar quando implementado corretamente.

## O que implementar (em `equipamentos.py`)

- `Equipamento` — classe base (código, nome, histórico de leituras, contador de classe)
- `SensorTemperatura(Equipamento)` — sobrescreve `registrar_leitura` validando um limite máximo
- `GestorEquipamentos` — gerencia uma coleção de equipamentos (composição)
- Métodos especiais: `__str__`, `__repr__`, `__eq__`, `__len__`

## Como testar

```bash
python main.py
```

O comportamento esperado está descrito nas docstrings de cada método — compare sua
saída com o que `main.py` imprime.

> ⚠️ **Restrições desta atividade:**
> - Use o que foi visto na Etapa 2: classes, herança, super(), métodos especiais
> - NÃO altere as assinaturas de métodos/classes já fornecidas
> - Documente no diário de bordo qualquer uso de IA nesta atividade

## Entrega

Suba este projeto para um repositório no GitHub e entregue o link na atividade do
Classroom até **13/12/2026 (domingo), às 23h59**.

---
IFMA — Monte Castelo · Técnicas de Programação · Prof. Claudio Fernandes


---

## 📓 Registro de uso de IA (diário de bordo)

**Data:** 18/12/2026
**Ferramenta:** Claude (Anthropic)

**Para que usei:**
- Gerar uma base de implementação das classes `Equipamento`, `SensorTemperatura` e `GestorEquipamentos`, preenchendo os métodos do esqueleto fornecido.
- Entender as decisões de projeto: `__eq__` comparando pelo código, uso de `Equipamento.total_criados` (atributo de classe) em vez de `self.`, e a validação antes de chamar `super().registrar_leitura()`.
- Receber orientação sobre como rodar o projeto e publicar no GitHub.

**O que eu fiz por conta própria:**
- Copiei o código para o `equipamentos.py`, mantendo o docstring e as assinaturas originais, e rodei o `main.py` conferindo a saída esperada.
- Testei casos extras no terminal: código duplicado (gera `ValueError`), busca de equipamento e `repr()`.
- Percebi que o `repr` do sensor aparecia como `Equipamento(...)` e alterei o `__repr__` para usar `type(self).__name__`, passando a mostrar `SensorTemperatura(...)`.
- Criei o repositório e publiquei o projeto no GitHub.
