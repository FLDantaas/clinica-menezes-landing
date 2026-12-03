# Clínica Odontológica Menezes — landing de contato (v1)

Página simples de apresentação e contato. Projeto pessoal, sem vínculo com agências.

## Como preencher os dados

Edite o objeto `CONFIG` no topo de `index.html` (logo após o comentário "DADOS PARA PREENCHER").

Campos:

- `whatsappNumero`: número com código do país, só dígitos (ex.: 5513999999999). Hoje: `5500000000000`
- `whatsappExibicao`: número visível (ex.: (13) 99999-9999). Hoje: `(00) 00000-0000`
- `telefoneExibicao`: telefone visível. Hoje: `(00) 00000-0000`
- `telefoneLink`: telefone no formato internacional para o link `tel:` (ex.: +5513999999999). Hoje: `+5500000000000`
- `endereco`: endereço completo. Hoje: `Endereço da clínica`
- `horario`: horários de atendimento. Hoje: `Horário de atendimento`
- `urlPublica`: URL definitiva da página (Open Graph / dados estruturados)

A página aplica o `CONFIG` ao carregar (textos, links, WhatsApp, SEO básico).

## Formulário

Não há backend. O envio monta uma mensagem e abre o WhatsApp (`wa.me`) com o texto preenchido.

## Link público (v1)

- Site no ar: https://clinica-menezes.deed.page/ (hospedagem estática gratuita, sem domínio pago)
- Código no GitHub (conta pessoal FLDantaas): https://github.com/FLDantaas/clinica-menezes-landing

O GitHub Pages ainda não foi ativado automaticamente (o GitHub exige que o Pages seja ligado uma vez em Settings > Pages > Source: GitHub Actions). Depois disso, a URL https://fldantaas.github.io/clinica-menezes-landing/ também pode ficar no ar, sem custo.
