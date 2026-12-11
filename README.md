# FisioHUB: andamento até o piloto (dados)

Este repositório é **público** e guarda só o `status.json`, lido pela página de acompanhamento.

## Como atualizar
Edite `status.json`:
- `atualizado`: data e hora da posição, no formato AAAA-MM-DDTHH:MM (horário de Brasília), por exemplo `2026-12-11T19:57`. Aparece na página como "Última atualização".
- `done`: cada etapa concluída vira `true`. Os nomes são os `id` das etapas na página.
- `blocked`: etapas bloqueadas, por exemplo `{"f2r": true}`. Deixe `{}` se não houver.

Faça o commit na branch `main`. A página mostra o novo valor em até alguns minutos (cache do GitHub).

## Ids das etapas
e9, e10, e11, e11b, flag, train, tempo, s2a, d12, d4, k4, f1, f4, s2b, s2bfecha, f2r, f3r, limpeza, ensaio, go.

## Cuidados
Nada de nome de paciente, matrícula, senha, chave ou detalhe técnico interno aqui. Tudo neste repositório é visível a qualquer pessoa.
