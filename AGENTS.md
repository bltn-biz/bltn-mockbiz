# bltn-mockbiz — regras para agentes

Mockups de features da Bolten, publicados pelo GitHub Pages em https://bltn-biz.github.io/bltn-mockbiz/. Cada mockup é um arquivo HTML único e interativo, na raiz. O produto, as decisões e o prework de cada feature ficam na base do time, em [projetos/bolten](https://github.com/bltn-biz/bolten-kb/tree/main/projetos/bolten): o [Feature Requests](https://github.com/bltn-biz/bolten-kb/blob/main/projetos/bolten/feature-requests.md), a nota de cada feature em `features/` e a de [Fricção de UX e redesenho](https://github.com/bltn-biz/bolten-kb/blob/main/projetos/bolten/friccao-de-ux-e-redesenho.md).

Antes de mexer:

1. Leia o prework da feature na base. Mockup sem prework fechado não começa; o que está em "Decidido NÃO — não repropor" não volta.
2. Siga as [regras de visual](https://github.com/bltn-biz/bolten-kb/blob/main/projetos/bolten/friccao-de-ux-e-redesenho.md#regras-de-visual-que-valem-para-telas-da-bolten): parta da tela real da plataforma, ícones só Lucide, os dois temas (claro e escuro), nada de "hidden features" no CRM do cliente.

Como trabalhar:

- Um arquivo HTML por mockup. Mockup novo entra como card no índice: o array `PROTOTIPOS` no script do `index.html`.
- Só dado inventado: nada de nome, telefone ou mensagem de cliente real, nem em print.
- Branch `<pessoa>/<assunto>` e pull request. O dono do projeto é o Renan: PR de outra pessoa espera a aprovação dele. O merge na `main` publica no Pages em cerca de 40 segundos.
- Ao terminar: na base do time, a nota da feature ganha a versão nova do mockup e uma linha datada no histórico, no mesmo trabalho.
